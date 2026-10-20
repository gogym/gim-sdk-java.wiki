# Messaging: Recall, Read Receipt & Presence

Beyond basic send/receive, an IM also needs three kinds of "meta events": message recall, read receipts and presence changes. This document covers their protocols, processing chains and business integration in GIM.

## 1. Message Recall

### 1.1 Protocol

**Request** (client → server):

```proto
message MsgRecallRequest {
  string msgId          = 1;   // ID of the message to recall (the server-assigned one)
  string conversationId = 2;
  int32  chatType       = 3;   // 1-1:1 2-group
  string receiverId     = 4;   // required for 1:1; empty for groups (server broadcasts to all members)
}
```

**Notification** (server → client):

```proto
message MsgRecallNotify {
  string msgId          = 1;
  string conversationId = 2;
  string operatorId     = 3;   // who performed the recall
  int32  chatType       = 4;
}
```

Cmds:
- `MSG_RECALL_REQ = 15` upstream from clients
- `MSG_RECALL_NOTIFY = 16` downstream from the server

### 1.2 Processing Flow

```
MsgRecallHandler.handle(packet):
  1. parse MsgRecallRequest
  2. verify sender identity: packet.channel.userId == operator
  3. broadcast the recall notification:
     ├─ 1:1 → route and deliver to receiverId
     └─ group → broadcast over ImGroupMemberProvider.getGroupMemberUserIds(groupId)
  4. all devices of the recaller also receive MSG_RECALL_NOTIFY (multi-device sync)
  5. ImEventListener.onMessageRecalled(packet)   // business marks the DB row as recalled
```

### 1.3 Business-Side Rules

**The SDK does not decide "whether a recall is allowed"**: recall time limits (e.g. 2 minutes) and permissions (own messages only / group owner recalling others' messages) are decided by your DB. If the business deems the recall invalid it can ignore it in `onMessageRecalled`, but the notification has already gone out — so the more rigorous approach is **client-side interception plus a server-side pre-check API**.

## 2. Read Receipts

### 2.1 Protocol

```proto
message ReadReceipt {
  string conversationId = 1;
  string lastReadMsgId  = 2;   // ID of the last read message
  string receiverId     = 3;   // required for 1:1: whom this receipt should be forwarded to
                               // empty for groups: handled by the consumer via the onReadReceipt callback
}
```

Cmd: `READ_RECEIPT = 14`.

### 2.2 Different Handling: 1:1 vs Group

**1:1 chat**: `ReadReceiptHandler` takes the `receiverId` → forwards it directly to the original sender via `UserRouteService.route(receiverId)`. The sender's client shows the "read" mark upon `cmd=14`.

**Group chat**: `receiverId` is empty. The SDK **does not broadcast** (the semantics are unclear: should one read receipt notify the whole group?), and instead fires `ImEventListener.onReadReceipt(packet)` for your code. Common business approaches:
- write to an `im_conversation_read` table recording "user read up to msgId Y in group X"
- let business logic decide whether to notify the group owner / other members

### 2.3 Client Convention for Read Reporting

Clients should **report in batches**, not once per message:

```
User opens the app → pulls the unread list → renders one by one → on leaving the conversation / app switch
    → send one ReadReceipt{conversationId, lastReadMsgId}
```

The server only needs the "last read position"; at the DB layer, comparing `lastReadMsgId` with message timestamps determines everything read before it.

## 3. Presence Notification

### 3.1 Protocol

```proto
message OnlineStatusNotify {
  string userId  = 1;
  int32  status  = 2;   // 1-online 0-offline
  string device  = 3;   // mobile/desktop/web/pad
}
```

Cmd: `ONLINE_STATUS_NOTIFY = 20`.

### 3.2 Notification Triggers

**Online**: after successful authentication, `ConnectionAuthHandler` calls `FriendNotifyService.notifyOnline(userId, device)`:

```
1. get the friends to notify via ImFriendProvider.getOnlineNotifyFriendIds(userId)
2. iterate the friend list:
     if (UserRouteService.isOnline(friendId)):
         routeAndDeliver(friendId, OnlineStatusNotify{userId, status=1, device})
```

**Offline**: `channelInactive` → if all devices of the user are offline → `FriendNotifyService.notifyOffline(userId)`, a symmetric flow with `status=0`.

### 3.3 Notification Policy Options

- `getOnlineNotifyFriendIds` returns all friends by default; you can override it to "mutual friends only" or "follow list only".
- **Offline friends are skipped** (avoids writing to Redis only to expire immediately, saving resources).
- **Online-notification storms**: with very large friend counts you should throttle. The SDK does not batch-optimize this; aggregate inside your SPI implementation.

## 4. Friend Requests and Status

### 4.1 Protocol

```proto
message FriendRequestNotify {
  string senderId   = 1;   // applicant
  string receiverId = 2;   // target (used for cluster routing)
  string nickname   = 3;
  string avatar     = 4;
  string message    = 5;   // verification message
  string requestId  = 6;   // request ID (server-generated, persisted locally by the client)
  string logId      = 7;   // message log ID (im_friend_request_log, client-side dedup)
}

message FriendStatusNotify {
  string userId     = 1;   // user whose status changed
  string receiverId = 2;   // notification recipient (cluster routing)
  int32  status     = 3;   // 1-accepted 2-rejected
}
```

Cmds: `FRIEND_REQUEST_NOTIFY=30`, `FRIEND_STATUS_NOTIFY=31`.

### 4.2 The SDK's Role

`FriendNotifyService` is a **server-pushed** channel: your DB creates the request record → call `facade.sendToUser(receiverId, packet)` → the SDK delivers via the standard route (local / cluster).

**The request/accept business logic is not in the SDK**, which only guarantees reliable delivery.

## 5. Group Event Notifications

### 5.1 Group Member Changes (GROUP_MEMBER_NOTIFY=40)

```proto
message GroupMemberNotify {
  string groupId    = 1;
  int32  action     = 2;   // 1-joined 2-left 3-kicked 4-invited
  string userId     = 3;
  string operatorId = 4;
}
```

After changing your DB, call `facade.sendToGroup(groupId, packet)` and the SDK iterates the members and delivers one by one.

### 5.2 Group Info / Events (GROUP_NOTIFY=41)

Covers group name, announcement, mute and role-change scenarios. `content` is JSON:

```json
{ "name": "New group name", "announcement": "..." }
```

`action` enum:

| Value | Meaning |
|-------|---------|
| 1 | info changed |
| 2 | announcement updated |
| 3 | group-wide mute |
| 4 | member muted |
| 5 | role changed |
| 6 | ownership transferred |

### 5.3 Group Join Request Notify (GROUP_JOIN_REQUEST_NOTIFY=42)

Similar to friend requests: the server only pushes, the business decides.

## 6. Server-Side Push API

All notification messages above are triggered by your code through the same API:

```java
@Autowired IMServerFacade facade;

// unicast
ImProto.Packet p = PacketCodec.buildFriendRequestNotifyPacket(...);
facade.sendToUser(receiverId, p);

// group broadcast
ImProto.Packet p = PacketCodec.buildGroupMemberNotifyPacket(...);
facade.sendToGroup(groupId, p);
```

**The internal path is identical**: `UserRouteService` → local / cluster → `MessageAckTracker` (when the target is online and an ACK is required).

## 7. Relationship with Message Delivery

| Event type | SERVER_ACK? | DELIVERY_ACK? | Notes |
|------------|:-:|:-:|-------|
| 1:1 `SINGLE_CHAT_MSG` | ✅ | ✅ | full three-level ACK |
| group `GROUP_CHAT_MSG` | ✅ | ❌ | too many members for per-message delivery receipts |
| recall `MSG_RECALL_NOTIFY` | ❌ | ❌ | notification class, no ACK required |
| read receipt `READ_RECEIPT` | ❌ | ❌ | the receipt itself needs no ACK |
| presence `ONLINE_STATUS_NOTIFY` | ❌ | ❌ | best effort |
| friend/group notifications | ❌ | ❌ | best effort |
| RTC signaling `RTC_SIGNAL` / `RTC_GROUP` | ❌ | ❌ | the call state machine provides the fallback |

## 8. Troubleshooting Cheat Sheet

| Symptom | Common causes |
|---------|---------------|
| Peer unresponsive after recall | client doesn't handle `MSG_RECALL_NOTIFY(cmd=16)`; or failed to match the local message by `conversationId` |
| Group "read" UI not updating | the SDK doesn't route read receipts for groups; you must implement `onReadReceipt` |
| Friend coming online notifies nobody | `ImFriendProvider.getOnlineNotifyFriendIds` returns empty |
| 1:1 `READ_RECEIPT` not forwarded | the client didn't fill in `receiverId` |

## Next Steps

- [Messaging: 1:1 & Group Chat](Messaging-Single-and-Group-Chat.md)
- [Core Concept: SPI Extensions](Core-Concept-SPI-Extensions.md) — `ImEventListener` covers these callbacks
- [WebRTC: 1:1 Call](WebRTC-One-to-One-Call.md) — call flows reuse the same ACK transport stack

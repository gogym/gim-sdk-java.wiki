# Messaging: 1:1 & Group Chat

This document covers the two most central message forms in GIM: 1:1 chat and group chat, including handler flows, routing strategies, optional checks and common extension points.

## 1. Message Flow Overview

```
ClientSender
   │ Packet{cmd=10/11, body=ChatMessage}
   ▼
ChatServerHandler
   ▼
DefaultMessageDispatcher
   │
   ├── cmd=10 → SingleChatHandler
   └── cmd=11 → GroupChatHandler
                     │
                     ▼
               UserRouteService.route(targetUserId)
                     │
                     ├── local hit → Channel.write(SERVER_ACK/DELIVERY_ACK/…Packet)
                     └── cross-node in cluster → ClusterMessageRouter.publish(im:cluster:broadcast)
```

## 2. 1:1 Chat (SINGLE_CHAT_MSG=10)

### 2.1 Processing Flow

Main steps of `SingleChatHandler.handle()`:

```
1. parse ChatMessage (senderId / receiverId / content / conversationId / ext)
2. check: senderId matches the userId bound to the current Channel (anti-spoofing)
3. optional: ImFriendProvider.isFriend(senderId, receiverId)
     └ false → reject via SERVER_ACK(code≠0)
4. assign msgId: ImIdGenerator.generateMsgId()
5. reply SERVER_ACK{clientRequestId, serverMsgId, code=0, serverTime} to the sender immediately
6. via UserRouteService.route(receiverId):
     a. local → iterate all online devices of receiverId → write packet(cmd=10) to each
     b. other cluster nodes → ClusterMessageRouter.publish
     c. all offline → fire ImEventListener.onOfflineMessage(packet, receiverId, "OFFLINE")
7. register with MessageAckTracker waiting for DELIVERY_ACK
8. fire ImEventListener.onReceivedMessage(packet)   // for business persistence
```

### 2.2 ChatMessage Payload Example

```json
{
  "msgId": "",                       // may be empty from the client, filled in by the server
  "chatType": 1,                     // 1 = 1:1 chat
  "senderId": "10086",
  "receiverId": "10010",
  "contentType": 1,                  // 1 = text
  "content": "hello",
  "conversationId": "c_10010_10086",
  "ext": {"from": "web"}
}
```

### 2.3 Friend Check Switch

- config: `gim.check-friend` (default false)
- off: the SDK performs no friend decision, `ImFriendProvider.isFriend` is never called
- on: an `ImFriendProvider` must be provided; messages between non-friends are rejected with `SERVER_ACK(code=403)`

### 2.4 Delivery Acknowledgement (DELIVERY_ACK)

After receiving a message, the client must reply:

```json
{ "msgId": "server-assigned-msg-id", "senderId": "receiver-userId" }
```

When `DeliveryAckHandler` receives it:
1. remove the matching entry from `MessageAckTracker`
2. forward `DELIVERY_ACK` back to the original sender via `UserRouteService.route(original senderId)` (cmd=13)

**Purpose**: the "delivered" tick in client UIs.

## 3. Group Chat (GROUP_CHAT_MSG=11)

### 3.1 Processing Flow

```
GroupChatHandler.handle(packet):
  1. parse ChatMessage (receiverId = groupId)
  2. check sender against the channel's userId
  3. ImGroupMemberProvider.checkCanSendMessage(groupId, senderId)
       └ non-null → SERVER_ACK(code=403, message=mute reason)
  4. ImIdGenerator.generateMsgId()
  5. reply SERVER_ACK to the sender
  6. members = ImGroupMemberProvider.getGroupMemberUserIds(groupId)
  7. for (m : members) if (!m.equals(senderId)):
        routeAndDeliver(m, packet)   // same as 1:1, via UserRouteService
  8. ImEventListener.onReceivedMessage(packet)
```

### 3.2 Group Member List Caching

`ImGroupMemberProvider` is called on every send; **add a Caffeine / Redis cache layer in your implementation** with a ~30s TTL to balance freshness and DB load. The SDK does **not** cache group members itself.

### 3.3 Mute Support

Return-value conventions of `checkCanSendMessage(groupId, userId)`:

| Return | Meaning |
|--------|---------|
| `null` | allowed to speak |
| `"Muted for everyone"` | group-wide mute enabled |
| `"You are muted"` | individual user muted |

The SDK passes any non-null return straight through as the `SERVER_ACK.message` to the sender; the client just shows it in a dialog.

### 3.4 Read Receipts in Group Chat

`READ_RECEIPT` in the group scenario is **not routed by the server** (the recipients are indeterminate):

- 1:1 chat: the SDK routes it to the sender automatically
- group chat: `ImEventListener.onReadReceipt(packet)` notifies your code, which decides whether to persist/display

## 4. Message Recall (MSG_RECALL_REQ=15)

```proto
message MsgRecallRequest {
  string msgId          = 1;
  string conversationId = 2;
  int32  chatType       = 3;   // 1-1:1 2-group
  string receiverId     = 4;   // required for 1:1; empty for groups, the server broadcasts to members
}
```

`MsgRecallHandler` processing:

```
1. validate the recall request (msgId exists, sender = recaller; decided by your code or simplified by the SDK)
2. build MsgRecallNotify{msgId, conversationId, operatorId, chatType}
3. route:
   - 1:1 → deliver to receiverId
   - group → broadcast over ImGroupMemberProvider.getGroupMemberUserIds(groupId)
4. fire ImEventListener.onMessageRecalled(packet) so the business marks the DB
```

**Note**: the SDK does not persist messages; whether a msgId exists and the recall time limit (e.g. within 2 minutes) are decided by your own code inside `onMessageRecalled`.

## 5. Presence Notification (ONLINE_STATUS_NOTIFY=20)

When a user comes online, `FriendNotifyService.notifyOnline(userId)`:

```
1. get the friend list via ImFriendProvider.getOnlineNotifyFriendIds(userId)
2. for (friendId):
     if (UserRouteService.isOnline(friendId)) {
        routeAndDeliver(friendId, OnlineStatusNotify{userId, status=1, device})
     }
3. same for going offline, with status=0
```

**Cross-node notification**: via `ClusterMessageRouter.publish`; other nodes deliver locally after receiving from Pub/Sub.

## 6. Delivery Failure and Offline Hooks

When `ImEventListener.onOfflineMessage(packet, receiverId, reason)` fires:

| reason | Scenario |
|--------|----------|
| `OFFLINE` | none of the target user's devices are online |
| `ROUTE_NOT_FOUND` | the Redis route key doesn't exist in cluster mode |
| `ACK_TIMEOUT` | target online but DELIVERY_ACK timed out after max resends |

Typical business handling:
- `OFFLINE` → send via APNs / FCM / Huawei Push
- others → dead-letter queue + alerting

## 7. Server-Side Send API (Active Push)

You often need "server → client" proactive messages (e.g. system notices):

```java
@Autowired
IMServerFacade facade;

public void pushSystemNotice(String userId, String text) {
    ImProto.ChatMessage body = ImProto.ChatMessage.newBuilder()
            .setChatType(1)
            .setSenderId("system")
            .setReceiverId(userId)
            .setContentType(1)
            .setContent(text)
            .setMsgId(idGenerator.generateMsgId())
            .build();

    ImProto.Packet packet = PacketCodec.create(Cmd.SINGLE_CHAT_MSG, 0L, body);
    facade.sendToUser(userId, packet);   // goes through the same routing & cluster logic inside the SDK
}
```

`facade.sendToUser` and `facade.sendToGroup` cover all downstream delivery scenarios: 1:1, group, notifications and signaling.

## 8. Recommended Integration with Your Business DB

**The SDK only transports; it never stores**:

```
Sender ─▶ SERVER_ACK (carrying serverMsgId)
        │
        ▼
   onReceivedMessage(packet)  →  your code writes to DB / publishes to MQ
        │
        ▼
Receiver ─▶ receives Packet ─▶ upstream DELIVERY_ACK ─▶ SDK forwards to the sender
```

**Suggested persistence fields**: `(msgId, senderId, receiverId/groupId, contentType, content, conversationId, sendTime)`; keep recall state in a separate boolean column `recalled`.

## 9. Troubleshooting Cheat Sheet

| Symptom | Common causes |
|---------|---------------|
| Sender stuck at "sending" | SERVER_ACK never received → check that `MessageDispatcher` registered `SingleChatHandler` correctly |
| Receiver gets nothing | `ImEventListener.onOfflineMessage` fired → receiver truly offline; or rejected by `ImFriendProvider.isFriend=false` |
| Some group members missed | incomplete `ImGroupMemberProvider.getGroupMemberUserIds` result → cache staleness |
| Recall does nothing on the peer side | recall notify is delivered per `receiverId`; the client didn't handle `MSG_RECALL_NOTIFY` |

## Next Steps

- [Messaging: Heartbeat & Reliable Delivery](Messaging-Heartbeat-and-Reliable-Delivery.md) — SERVER_ACK / DELIVERY_ACK / auto-resend details
- [Messaging: Recall, Read Receipt & Presence](Messaging-Recall-Read-Receipt-Online-Status.md) — advanced capabilities
- [Core Concept: SPI Extensions](Core-Concept-SPI-Extensions.md) — friend/group member provider integration

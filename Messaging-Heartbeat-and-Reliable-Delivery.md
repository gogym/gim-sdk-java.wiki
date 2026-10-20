# Messaging: Heartbeat & Reliable Delivery

The two scariest things for an IM long connection are zombie connections and lost messages. GIM solves the former with **heartbeat keep-alive** and the latter with **three-level ACK + auto resend**.

## 1. Heartbeat

### 1.1 Protocol

```proto
message Heartbeat {
  int64 clientTime = 1;   // client timestamp (ms)
}
message HeartbeatResponse {
  int64 serverTime = 1;   // server timestamp (ms)
}
```

- client → server: `cmd=3 HEARTBEAT_REQ`
- server → client: `cmd=4 HEARTBEAT_RESP` (carries serverTime, the client can use it to sync its clock)

### 1.2 Configuration

```yaml
gim:
  enable-heart-beat: true
  heart-beat-interval: 30   # seconds
```

- `heart-beat-interval` is both the **server-side readerIdleTime basis** and the **recommended client send interval**.
- The Netty `IdleStateHandler` sits in the pipeline with `readerIdle = heart-beat-interval * 2`: no data read for more than two heartbeat cycles means the connection is a zombie, and the SDK closes it proactively.

### 1.3 Heartbeat Side Effects

When `HeartbeatHandler` processes `HEARTBEAT_REQ`:

1. replies `HEARTBEAT_RESP` immediately
2. updates `ConnectionInfo.lastActiveTime`
3. in cluster mode, `UserRouteService` renews the TTL of Redis key `im:route:{userId}`

**Key point**: heartbeat renewal is the mechanism that prevents "user online but route key expired" in clusters. The TTL should be at least `heart-beat-interval * 2`.

### 1.4 Client Recommendations

- **Interval**: same as `heart-beat-interval`
- **Jitter**: randomize ±20% to avoid heartbeat storms hitting the server in the same second
- **Failure retry**: two consecutive missing `HEARTBEAT_RESP` = treat as disconnected and reconnect

## 2. Three-Level ACK

GIM has three ACK-related commands with completely different roles:

| cmd | Name | Sent by | To whom | Purpose |
|-----|------|---------|---------|---------|
| 12 | `SERVER_ACK` | server | sender | "server received it", includes `serverMsgId` |
| 13 | `DELIVERY_ACK` | receiver client | server → forwarded to sender | "receiver got it" |
| 14 | `READ_RECEIPT` | receiver client | server → forwarded to sender (1:1) | "receiver read it" |

**From the sender's perspective**:
```
Message sent        ← TCP layer
Reached the server  ← SERVER_ACK received
Reached the peer    ← DELIVERY_ACK received
Seen by the peer    ← READ_RECEIPT received
```

## 3. MessageAckTracker Bookkeeping

`MessageAckTracker` is the core of reliable delivery:

```
key: {senderChannelId, clientRequestId}
value: AckInfo{
    packet,               // the original Packet
    retries,              // times already resent
    nextResendAt,         // next resend timestamp
    registeredAt
}
```

Lifecycle:

```
SingleChatHandler receives a message
    ├─ SERVER_ACK replied to the sender immediately (regardless of later delivery outcome)
    ├─ tracker.register(packet) → put into the in-flight map
    └─ route & deliver to the receiver

Case A: receiver online and healthy
    receiver → processes → replies DELIVERY_ACK
    DeliveryAckHandler → tracker.remove → forwards DELIVERY_ACK to the original sender via UserRouteService

Case B: no DELIVERY_ACK for a long time
    scheduled scan of the tracker → nextResendAt reached and autoRewrite=true → resendCallback re-delivers
    retries >= max-retries → tracker.remove → fire onMessageDeliveryFailed
```

## 4. Auto Resend

```yaml
gim:
  auto-rewrite: true         # enable auto resend
  re-write-num: 3            # max resend attempts
  re-write-delay: 1000       # resend interval (ms)
  msg:
    ack-timeout-seconds: 10  # per-attempt timeout waiting for DELIVERY_ACK
    max-retries: 3
```

**Semantic clarifications**:
- with `auto-rewrite=false`, the SDK never resends and only fires `onMessageDeliveryFailed` after the timeout.
- when enabled, messages are resent every `re-write-delay`, up to `re-write-num` times.

## 5. ResendCallback

`ResendCallback` is a pluggable **resend hook**:

```java
public interface ResendCallback {
    void onResend(ImProto.Packet packet, int attempt);
}
```

The SDK's default implementation lives in `MessageAckTracker`: it re-invokes `UserRouteService.route()` to re-deliver. You can override it via `IMServerFacade.setResendCallback(...)` for metrics, rate limiting, circuit breaking, etc.

## 6. Message Idempotency

`requestId` in `Packet` is a client-generated UUID; the same logical message should keep the same requestId across reconnects:

- SDK side: **the current implementation does not deduplicate** (the `MessageAckTracker` key simply overwrites the old entry)
- Business side: **you must deduplicate when persisting, keyed by `requestId` or `msgId`** (unique index)

## 7. Kick-out and Delivery Failure

When multi-device login triggers a `KICK_NOTIFY` and the kicked Channel closes:

- all outstanding `MessageAckTracker` entries of that Channel are **cleaned up immediately**
- the related messages are treated as **delivery failed**, firing `onMessageDeliveryFailed(reason=KICKED)`
- your code may choose to re-deliver to another online device

## 8. Offline Messages and Push

When none of the `receiver`'s devices are online:

```
UserRouteService.route(receiverId) → not found
    ├─ ImEventListener.onOfflineMessage(packet, receiverId, "OFFLINE")
    ├─ SERVER_ACK is still replied to the sender (code=0, with serverMsgId)
    │   └─ semantics: "my server got it, but I don't know when the peer will see it"
    └─ registered with the tracker? → no (there is no receiver channel to track)
```

Typical handling inside your `onOfflineMessage`:
- write to a DB table `im_offline_message`, pulled when the receiver comes back online
- or push via APNs / FCM
- or publish to MQ for async processing by other consumers

## 9. End-to-End Sequence Diagram

```
Sender          Server                Receiver
  │ cmd=10        │                       │
  │──────────────▶│                       │
  │               │ validate / assign msgId
  │               │                       │
  │◀── cmd=12 SERVER_ACK ──│              │   (1) server received
  │               │                       │
  │               │───────── cmd=10 ─────────▶│  (2) forwarded to receiver
  │               │                       │
  │               │◀─── cmd=13 DELIVERY_ACK ──│  (3) receiver confirms
  │◀── cmd=13 DELIVERY_ACK ─│              │      forwarded to sender
  │               │                       │
  │               │  ...user opens msg...  │
  │               │◀─── cmd=14 READ_RECEIPT ──│
  │◀── cmd=14 READ_RECEIPT ─│              │      (4) read receipt
```

## 10. Troubleshooting Cheat Sheet

| Symptom | Common causes |
|---------|---------------|
| Client stuck at "sending" | SERVER_ACK not received; `ChatServerHandler` didn't recognize cmd=10; `MessageDispatcher` has no `SingleChatHandler` registered |
| Message lost but SERVER_ACK was sent | `auto-rewrite` off and receiver didn't DELIVERY_ACK in time; or the receiver client never implemented the ACK reply |
| Messages stuck in-flight after a kick-out | check whether `ChannelManager` notifies the tracker to clean up on unbind |
| DELIVERY_ACK not forwarded in cluster | `ImRedisSubscriber` not subscribed to `im:cluster:broadcast`; or `serverId` never filled in |

## Next Steps

- [Messaging: 1:1 & Group Chat](Messaging-Single-and-Group-Chat.md) — concrete handler processing
- [Messaging: Recall, Read Receipt & Presence](Messaging-Recall-Read-Receipt-Online-Status.md) — READ_RECEIPT semantics in groups
- [Cluster Deployment & Redis Integration](Cluster-Deployment-and-Redis.md) — cross-node ACK forwarding

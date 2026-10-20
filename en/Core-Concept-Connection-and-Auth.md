# Core Concept: Connection & Authentication

The long-connection lifecycle of GIM is carried by the **Netty pipeline**; after establishing a TCP connection, clients must pass first-packet authentication before entering the business channel. This document covers the authentication flow, connection state, multi-device kick-out and graceful shutdown.

## 1. Connection Lifecycle

```
TCP three-way handshake
   ↓
Client sends the first Packet: cmd=BIND_REQ, body=BindRequest{userId, token, device, deviceId}
   ↓
ConnectionAuthHandler.verifyAndExtractUserId(token)
   ├─ fail → reply BIND_RESP(code≠0) → Channel.close()
   └─ success
        ├─ create/reuse ConnectionInfo (userId + device + serverId + channel)
        ├─ ChannelManager.bind(...)   // same DeviceType kicks the old session (old channel gets KICK_NOTIFY then closes)
        ├─ UserRouteService.register(userId, serverId)   // writes to Redis in cluster mode
        ├─ reply BIND_RESP(code=0, serverId)
        ├─ ImEventListener.onUserOnline(...)
        ├─ FriendNotifyService.notifyOnline(...)  // notify online friends (configurable)
        └─ ConnectionAuthHandler removes itself from the pipeline (no repeated checks in the business phase)

Normal traffic: Heartbeat / 1:1 chat / group chat / notifications ...

TCP close / heartbeat timeout
   ↓
ChatServerHandler.channelInactive
   ├─ clears this channel's outstanding entries in MessageAckTracker
   ├─ ChannelManager.unbind(userId, device, channel)
   ├─ if all devices of the user are now offline:
   │     ├─ UserRouteService.unregister(userId)
   │     ├─ ImEventListener.onUserOffline(userId)
   │     └─ ConnectionCloseListener.onConnectionClosed(userId)  // triggers RTC disconnect cleanup
   └─ if cluster is enabled and the route record points to this node, delete the Redis key
```

## 2. BindRequest Structure

```proto
message BindRequest {
  string userId   = 1;   // user ID
  string token    = 2;   // JWT / OAuth / custom token, verified by ImTokenVerifier
  string device   = 3;   // mobile / desktop / web / pad
  string deviceId = 4;   // client-persisted UUID, distinguishes same-device reconnect vs other-device login
}
```

**Why `deviceId`?** On a reconnect after network jitter, if userId + device and deviceId all match → it's treated as a same-device reconnect and no kick-out happens; otherwise it's a new device login and the old connection is kicked. This way frequent reconnects on weak networks won't mistakenly kick yourself.

## 3. The Authentication Handler (ConnectionAuthHandler)

- **Inbound**: only `cmd=BIND_REQ` is allowed through; any other cmd before authentication is rejected with `code=401` and the channel is closed.
- **Verification**: delegates to `ImTokenVerifier.verifyAndExtractUserId(token)`; a non-null result passes.
- **One-shot**: after success it calls `ctx.pipeline().remove(this)`, so subsequent messages skip the auth stage entirely — zero performance overhead.
- **Observable failures**: authentication failure counts and latency can be recorded via a custom `ImEventListener`.

## 4. ChannelManager Internals

```java
// Conceptual view
class ChannelManager {
    // userId -> (DeviceType -> ConnectionInfo)
    Map<String, Map<DeviceType, ConnectionInfo>> userChannels;
}

class ConnectionInfo {
    String userId;
    DeviceType device;
    String deviceId;
    String serverId;
    Channel channel;
    long bindTime;
    long lastActiveTime;   // updated by heartbeat
}
```

Key APIs:

| Method | Semantics |
|--------|-----------|
| `bind(userId, device, deviceId, channel)` | registers after successful auth; returns `BindResult` (incl. whether a kick-out happened) |
| `unbind(userId, device, channel)` | cleanup when the channel closes |
| `getChannels(userId)` | all online devices of the user (used for routing) |
| `getChannel(userId, device)` | get a specific device |
| `isOnline(userId)` | whether any device is online |

## 5. Multi-Device Kick-out Policy

```
Same DeviceType, different deviceId
  → close the old Channel, reply KICK_NOTIFY(code=409)
  → the new Channel takes over

Same DeviceType, same deviceId (reconnect)
  → close the old Channel (no KICK_NOTIFY, silent replacement)
  → the new Channel takes over

Different DeviceType
  → coexist, both kept in userChannels
```

**Outstanding entries after a kick-out**: `MessageAckTracker` immediately treats them as "delivery failed" and fires `onMessageDeliveryFailed`.

## 6. UserRouteService (Cluster Routing)

In standalone mode `UserRouteService` only queries the local `ChannelManager`. With `gim.enable-cluster=true`:

```
Writes:
  bind success → setex im:route:{userId} {serverId} EX=heart-beat-interval*2
  unbind with no other online devices → del im:route:{userId}

Lookups:
  route(userId) → local ChannelManager is checked first
                    → on miss, get im:route:{userId} to obtain serverId
                    → if serverId == self → routing inconsistency, re-check locally (self-healing)
                    → otherwise forward via ClusterMessageRouter

Renewal:
  the heartbeat handler refreshes the TTL on every HEARTBEAT_REQ,
  so an online user's key never expires
```

**Redis key conventions**:

| Key prefix | Meaning |
|------------|---------|
| `im:route:{userId}` | the node's serverId where the userId resides |
| `im:rtc:busy:{userId}` | 1:1 busy-line occupation (value=callId) |
| `im:rtc:call:{callId}` | serialized metadata of the 1:1 session |
| `im:cluster:broadcast` | Redis Pub/Sub channel for cross-node message forwarding |

## 7. Heartbeat and Idle Detection

An `IdleStateHandler` is attached to the server pipeline (`gim.heart-beat-interval` seconds):

- **readerIdleTime**: no data read for more than 2 heartbeat cycles → `userEventTriggered` fires → the SDK proactively calls `channel.close()`.
- **Client side**: send `HEARTBEAT_REQ(cmd=3, body=Heartbeat{clientTime})` every `heart-beat-interval` seconds; the server immediately replies `HEARTBEAT_RESP(cmd=4, body=HeartbeatResponse{serverTime})`.

## 8. Graceful Shutdown

`GimLifecycle` (`SmartLifecycle`):

```
Spring context close
   ↓
GimLifecycle.stop()
   ├─ NettyServer.shutdownGracefully()
   │     ├─ BossGroup stops accepting
   │     ├─ WorkerGroup drains already-queued Packets
   │     └─ all Channels close → channelInactive fires → routes cleaned up normally
   ├─ ClusterMessageRouter.unsubscribe()
   ├─ MessageAckTracker scheduler pool shutdown
   ├─ SingleCallSessionManager / GroupCallSessionManager stop their schedulers
   └─ GimThreads global daemon pool shutdown
```

**Phase choice**: `SmartLifecycle.DEFAULT_PHASE - 1000`, ensuring the IM server starts after the web container is ready and stops before it.

## 9. Troubleshooting Cheat Sheet

| Symptom | Common causes |
|---------|---------------|
| Client connects but is closed immediately | token verification failed / deviceId missing / first packet is not BIND_REQ |
| Occasional A→B message loss in cluster | Redis route key expired while ChannelManager state is out of sync → check heartbeat interval vs TTL |
| Old device gets no KICK_NOTIFY after being kicked | old Channel already closed before the write was flushed → check whether the PacketCodec outbound handler was removed |
| Heartbeats fine but user shows offline | `channelInactive` never fired → usually TCP keepalive disabled, OS didn't detect the break |

## Next Steps

- [Messaging: Heartbeat & Reliable Delivery](Messaging-Heartbeat-and-Reliable-Delivery.md) — Heartbeat handler and MessageAckTracker details
- [Core Concept: SPI Extensions](Core-Concept-SPI-Extensions.md) — how to inject a custom TokenVerifier
- [Cluster Deployment & Redis Integration](Cluster-Deployment-and-Redis.md) — the full picture of Redis keys and Pub/Sub channels

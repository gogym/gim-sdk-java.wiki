# Cluster Deployment & Redis Integration

The GIM SDK supports multi-node cluster deployment out of the box: cross-node message routing, 1:1 call sessions and busy-line state are all synchronized through Redis. This document explains how the cluster works, deployment topologies and tuning advice.

## 1. Standalone vs Cluster

| Capability | Standalone (`enable-cluster=false`) | Cluster (`enable-cluster=true`) |
|------------|-----------------------------------|---------------------------------|
| Message routing | local `ChannelManager` | local → Redis → other nodes via Pub/Sub |
| 1:1 session state | in-memory `SingleCallSessionManager` | Redis Hash `im:rtc:call:{callId}` |
| Busy-line exclusion | local map | Redis `im:rtc:busy:{userId}` + atomic `setnx` occupation |
| Group-call rooms | local map | each node holds its own room objects, `serverId` decides ownership |
| Required SPIs | Token / IdGen | plus `ImRedisAdapter` + `ImRedisSubscriber` |

**Key decision**: standalone mode allows omitting `ImRedisAdapter` — components degrade to local state; cluster mode **mandates** the Redis SPIs, missing ones fail fast with `IllegalArgumentException`.

## 2. Redis Key Overview

| Key / Channel | Type | TTL | Description |
|---------------|------|-----|-------------|
| `im:route:{userId}` | String (value=serverId) | `heart-beat-interval * 2` | the node the user is currently on, renewed by heartbeat |
| `im:rtc:busy:{userId}` | String (value=callId) | `session-ttl-seconds` | 1:1 busy-line occupation, deleted on call end or disconnect |
| `im:rtc:call:{callId}` | Hash | `session-ttl-seconds` | 1:1 session metadata (callerId/calleeId/status/connectTime) |
| `im:cluster:broadcast` | Pub/Sub channel | — | cross-node message forwarding bus |
| `im:cluster:rtc` | Pub/Sub channel | — | cross-node RTC signaling forwarding |

**Key naming convention**: all SDK keys start with the `im:` prefix; give your own keys a different prefix to avoid collisions.

## 3. Cluster Message Flow

Examples: "A on Node1 sends a message to B on Node2":

```
1. ClientA → TCP → Node1.ChatServerHandler
2. Node1.DefaultMessageDispatcher → SingleChatHandler
3. Node1 local ChannelManager lookup for B → miss
4. Node1.UserRouteService.get("im:route:B") → "node-02"
5. Node1.ClusterMessageRouter.publish(im:cluster:broadcast, {targetServerId=node-02, packet=...})
6. Redis Pub/Sub → every node subscribed to the channel receives it
7. Node2.ImRedisSubscriber.callback → checks targetServerId == self
   ├─ yes → Node2.ChannelManager.get(B) → Channel.write(packet)
   └─ no  → ignore
```

**Note**: Redis Pub/Sub is **fire-and-forget**, no persistence. Messages not yet consumed are lost when a node dies — your business side needs an offline message table plus catch-up on reconnect.

## 4. Deployment Topologies

### 4.1 Minimal two nodes

```
ClientA ──┐
          ├──▶ LB1 ──▶ Node1 (im:server-id=node-01) ──┐
ClientB ──┤                                            ├──▶ Redis
          └──▶ LB2 ──▶ Node2 (im:server-id=node-02) ──┘
```

**Key points**:
- each node's `server-id` **must be unique** (if unset a UUID is generated and changes on restart — not recommended)
- all nodes connect to the same Redis instance
- prefer L4 (TCP) load balancing to preserve long-connection affinity

### 4.2 Production reference architecture

```
                    ┌─────────────┐
                    │  Nginx/HAProxy (L4 LB)  │
                    └──────┬──────┘
                           │
        ┌──────────────────┼──────────────────┐
        ▼                  ▼                  ▼
    Node1 (:3333)      Node2 (:3333)      Node3 (:3333)
        │                  │                  │
        └──────────────────┼──────────────────┘
                           ▼
                    ┌─────────────┐
                    │  Redis Sentinel / Cluster │
                    │  - im:route:*              │
                    │  - im:rtc:*                │
                    │  - im:cluster:broadcast    │
                    └─────────────┘
```

**Sizing guidance**:
- a single node handles 50k ~ 100k long connections (depending on hardware and message rate)
- use **master-replica + Sentinel** for Redis; single-instance Pub/Sub bottlenecks around 100k messages/sec
- beyond 20 nodes, consider sharding by `userId % N` or moving to Redis Cluster

## 5. Configuration Example

```yaml
gim:
  server-id: node-01              # unique in the cluster, used for route back-fill
  enable-cluster: true
  enable-heart-beat: true
  heart-beat-interval: 30         # affects the im:route:* TTL

spring:
  data:
    redis:
      host: redis.example.com
      port: 6379
      password: ******
      timeout: 3000
      lettuce:
        pool:
          max-active: 32
          max-idle: 16
          min-idle: 4

  # 1:1 call session management
  rtc-call:
    enabled: true
    ring-timeout-seconds: 60
    session-ttl-seconds: 7200
```

## 6. Session Renewal for Long Calls

`SingleCallSessionManager` rolls over the TTL of **TALKING** sessions every `session-ttl-seconds / 4`:

```
scheduler scans every 30 minutes
    for (session : talkingSessions) {
        redisAdapter.setex(im:rtc:call:{callId}, sessionTtl, snapshot);
        redisAdapter.setex(im:rtc:busy:{callerId}, sessionTtl, callId);
        redisAdapter.setex(im:rtc:busy:{calleeId}, sessionTtl, callId);
    }
```

**Why**: calls longer than 2 hours won't be cleaned up by TTL expiry, while a crashed node's Redis data still expires naturally.

## 7. Disconnect Cleanup (Cross-Node)

```
Node1 detects all devices of user U offline
    ├─ local ChannelManager cleanup
    ├─ delete im:route:U
    ├─ ImEventListener.onUserOffline(U)
    ├─ ConnectionCloseListener.onConnectionClosed(U)
    │     └─ SingleCallSessionManager.onDisconnect(U):
    │           ├─ if U was in a call on this node: hangup notification to the peer
    │           └─ if the call lives on another node: publish to im:cluster:rtc, that node performs the hangup
    └─ GroupCallSessionManager.onDisconnect(U):
          ├─ remove U from the room
          └─ broadcast participantNotify(leave, reason=disconnect)
```

## 8. FAQ

### Q1: Startup fails with "redisSubscriber (required in cluster mode)"

`enable-cluster=true` without an `ImRedisSubscriber` bean. See `example/spi/RedisSubscriberImpl.java`, implemented with Spring Data Redis's `RedisMessageListenerContainer`.

### Q2: Message sent but the receiver's node never got it

Troubleshoot in order:
1. `redis-cli`: does `im:route:{receiverId}` exist and hold the expected `server-id`?
2. `redis-cli PUBLISH im:cluster:broadcast '{"targetServerId":"node-XX", ...}'` to verify subscribers receive it
3. target node logs: confirm `ClusterMessageRouter` has subscribed

### Q3: Inaccurate 1:1 busy-line decisions in cluster

Check whether your `ImRedisAdapter` implements `setnx`. The SDK default returns `false`, degrading to `GET + SETEX`; concurrent requests between the two calls may overwrite each other.

### Q4: Redis single-point risk

Losing `im:route:*` → users are judged offline and recover right after reconnecting; losing `im:rtc:*` → ongoing calls lose server-side tracking and clients self-disconnect on timeout. Use Sentinel for HA in production.

### Q5: Scaling out

new nodes just join: connect to the same Redis and configure a unique `server-id`. Routing is always a dynamic per-`userId` lookup — no rebalancing needed.

## 9. Performance Tuning Advice

| Dimension | Advice |
|-----------|--------|
| **Redis** | master-replica + Sentinel; dedicate a Pub/Sub instance so it doesn't compete with business KV |
| **Netty workers** | `worker-threads=0` auto-detects CPU cores; with >100k connections set 2 * CPU manually |
| **JVM** | G1GC, heap from 8G, `MaxGCPauseMillis=100` |
| **Message persistence** | push `onReceivedMessage` through MQ to a separate async writer, never block IO threads |
| **Offline push** | run `onOfflineMessage` on its own thread pool + MQ |

## 10. Choosing Cluster vs Standalone

- **Standalone**: <1M daily messages, <10k users, no multi-region needs; simpler configuration
- **Cluster**: multi-AZ, 100k+ concurrency, automatic takeover on single-node failure

**Mixed mode**: use different profiles per environment (dev/staging/prod) to toggle `enable-cluster` — zero code changes.

## Next Steps

- [Configuration Reference: GimProperties](Configuration-Reference-GimProperties.md) — every configuration key
- [WebRTC: 1:1 Call](WebRTC-One-to-One-Call.md) — session management details under cluster
- [Health Check & Operations](Health-Check-and-Ops.md) — Actuator and monitoring

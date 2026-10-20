# Architecture Overview

This document describes the overall architecture, module breakdown, core components and data flows of the GIM IM SDK.

## Layered Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                  Consumer business code                       │
│  ImEventListener / ImSingleCallListener / ImGroupCallListener│
│  Business REST API / MQ consumers / DB persistence           │
├──────────────────────────────────────────────────────────────┤
│                  SPI extension layer                         │
│   ImTokenVerifier │ ImIdGenerator │ ImRedisAdapter           │
│   ImRedisSubscriber │ ImFriendProvider │ ImGroupMemberProvider│
│   SfuAdapter                                                     │
├──────────────────────────────────────────────────────────────┤
│                  Business capability layer                   │
│   SingleChatHandler / GroupChatHandler                        │
│   MsgRecallHandler / ReadReceiptHandler / DeliveryAckHandler  │
│   HeartbeatHandler / FriendNotifyService / GroupNotifyService │
│   SingleCallService / GroupCallService                        │
├──────────────────────────────────────────────────────────────┤
│                  Dispatch & routing layer                    │
│   DefaultMessageDispatcher dispatches to BaseHandlers by cmd  │
│   UserRouteService (local ChannelManager + Redis routing)     │
│   ClusterMessageRouter (cross-node via Redis Pub/Sub)         │
├──────────────────────────────────────────────────────────────┤
│                  Connection & protocol layer                 │
│   ConnectionAuthHandler (first-packet BIND_REQ auth)          │
│   ChatServerHandler (Packet dispatch)                         │
│   PacketCodec (Protobuf codec + LengthFieldBasedFrame)        │
│   Netty 4 NioEventLoopGroup                                   │
├──────────────────────────────────────────────────────────────┤
│                  Assembly & lifecycle layer                  │
│   GimBootstrap (non-Spring) / GimAutoConfiguration (Spring)   │
│   GimLifecycle (SmartLifecycle, ordered start/stop with the   │
│   container)                                                  │
│   StartContext (facade / nettyServer / clusterRouter)         │
└──────────────────────────────────────────────────────────────┘
```

## Core Components

### 1. GimBootstrap / IMServerFacade

`GimBootstrap` is the SDK's manual assembly entry point, composing all components through a Builder; `IMServerFacade` is the outward-facing facade, exposing handler registration, message sending and connection queries.

In a Spring environment `GimAutoConfiguration` performs every Builder step for you and exposes the `IMServerFacade` as a bean for the business layer.

```java
IMServerFacade facade = GimBootstrap.builder()
        .config(props)
        .tokenVerifier(...)
        .idGenerator(...)
        .build();       // or buildWithServer() to get a StartContext
```

### 2. Netty Pipeline

```
ByteBuf in
    ↓
LengthFieldBasedFrameDecoder      // 4-byte length prefix
    ↓
PacketCodec (ByteToMessageCodec)  // Protobuf deserialization into a Packet
    ↓
ConnectionAuthHandler             // rejects any first packet other than BIND_REQ; removes itself after success
    ↓
ChatServerHandler                 // hands the Packet to the MessageDispatcher
    ↓
DefaultMessageDispatcher          // routes to concrete BaseHandlers by cmd
```

Key classes:

| Class | Responsibility |
|-------|---------------|
| `NettyServer` | BossGroup / WorkerGroup bootstrap, port listening |
| `GimServerInitializer` | Assembles the pipeline above |
| `ChatServerHandler` | Inbound Packet consumer for each Channel |
| `ConnectionAuthHandler` | First-packet BIND_REQ validation, removes itself from the pipeline on success |
| `PacketCodec` | Protobuf encoding/decoding, length field read/write |

### 3. ChannelManager (local connection table)

Maintains a two-level map `userId → (DeviceType → ConnectionInfo)`; `ConnectionInfo` holds the `Channel` reference and the `serverId`.

- **Registration**: `ConnectionAuthHandler` calls `channelManager.bind(...)` after successful authentication
- **Multi-device coexistence**: same DeviceType kicks out the old session (old Channel closed with a `KICK_NOTIFY` response), different DeviceTypes coexist
- **Deregistration**: triggered by `channelInactive` → if it was the user's last online device, `ImEventListener.onUserOffline` is invoked

### 4. MessageDispatcher and the Handler family

`DefaultMessageDispatcher` keeps a `Map<cmd, List<BaseHandler>>` internally; by default the SDK registers:

| Handler | Handles cmd |
|---------|-------------|
| `SingleChatHandler` | `SINGLE_CHAT_MSG` (10) |
| `GroupChatHandler` | `GROUP_CHAT_MSG` (11) |
| `DeliveryAckHandler` | `DELIVERY_ACK` (13) |
| `ReadReceiptHandler` | `READ_RECEIPT` (14) |
| `MsgRecallHandler` | `MSG_RECALL_REQ` (15) |
| `HeartbeatHandler` | `HEARTBEAT_REQ` (3) |
| `RtcSignalHandler` (webrtc) | `RTC_SIGNAL` (50) |
| `RtcGroupHandler` (webrtc) | `RTC_GROUP` (51) |

To add a business handler, simply implement `BaseHandler` and register it via `IMServerFacade.registerHandler(...)`, or attach a `postBuildHook` during `GimBootstrap` assembly.

### 5. UserRouteService (cross-node lookup)

Route lookup priority:

```
local ChannelManager → Redis im:route:{userId} → not found (treated as offline, offline hook fires)
```

On the write side, when `ConnectionAuthHandler` authenticates successfully it executes `setex im:route:{userId} = {serverId}` with a TTL aligned to the heartbeat interval; on `channelInactive` the key is `del`eted.

### 6. ClusterMessageRouter (cross-node forwarding)

- **Local route hit** → deliver directly to the Channel
- **Not local and cluster enabled** → broadcast via `ImRedisAdapter.publish(im:cluster:broadcast, packet)`
- **Subscriber side** → `ImRedisSubscriber.subscribe(im:cluster:broadcast, ...)` receives messages and only delivers locally when `targetServerId == self`

### 7. Reliable delivery: MessageAckTracker

`MessageAckTracker` maintains `clientRequestId → AckInfo{packet, retries, nextResendAt}` together with a scheduled dispatcher:

- **Sender**: `SingleChatHandler` / `GroupChatHandler` receives a message → replies `SERVER_ACK` immediately and registers with the tracker (when `enableAck=true`)
- **Receiver**: the client sends back `DELIVERY_ACK` after processing → removed from the tracker
- **Timeout**: no ACK within `ack-timeout-seconds` → if `auto-rewrite=true`, resend per `re-write-num / re-write-delay`; otherwise fire `ImEventListener.onMessageDeliveryFailed`

### 8. WebRTC module

`gim-im-webrtc` is packaged by communication mode:

```
io.getbit.gim.webrtc
├── dto / enums / util                     Shared components (signaling DTOs, state enums, SDP utils)
├── sfu                                     SFU abstraction and LiveKit reference implementation
├── singlecall
│   ├── SingleCallService                  Signaling entry point
│   ├── SingleCallSessionManager           Session state machine (Redis / local dual mode)
│   ├── handler / model / listener
└── groupcall
    ├── GroupCallService                    Group signaling entry point
    ├── GroupCallSessionManager              Room and member management
    ├── handler / model / listener / config
```

## Data Flows

### 1:1 chat message (sender's perspective)

```
ClientA  ──Packet{cmd=10}──▶  Node1.ChatServerHandler
                                    │
                                    ▼
                              DefaultMessageDispatcher
                                    │
                                    ▼
                              SingleChatHandler.handle()
                                    │
                                    ├─▶ friendProvider.isFriend(...)   // optional check
                                    ├─▶ idGenerator.generateMsgId()
                                    ├─▶ SERVER_ACK replied to A immediately
                                    ├─▶ ackTracker.register(...)
                                    │
                                    └─▶ userRouteService.route(B)
                                            ├─ local node → Channel.write
                                            └─ other node → clusterRouter.publish
```

### 1:1 call setup (callee not answering yet)

```
ClientCaller ──cmd=50, signalType=4 callRequest──▶ Server
Server:
  ├─ busyCheck(caller) → busy? reject
  ├─ if payload.callId is empty → idGenerator.generateMsgId() fills it in
  ├─ busyCheck(callee) → if busy, send callReject(busy) to the caller
  ├─ create SingleCallSession (RINGING)
  ├─ CALL_ACK(9) back to the caller (carrying callId)
  └─ forward callRequest(4) to the callee
```

### Joining a group call

```
ClientMember ──cmd=51, signalType=22 groupCallJoin──▶ Server
Server (GroupCallService):
  ├─ room = sessionManager.getRoom(roomId)
  ├─ member = sessionManager.joinRoom(room, userId, channel)
  ├─ if mode=SFU → sfuAdapter.issueToken(roomId, userId)
  ├─ unicast roomState(27) to the new member: member list + sfuToken/turnInfo
  └─ broadcast participantNotify(26, join) to the other members
```

## Assembly and Start/Stop

### Spring environment

```
Application.run()
  ├─ GimAutoConfiguration wires ChannelManager / Dispatcher / Handlers / AuthHandler
  ├─ WebRtcAutoConfiguration wires RTC components per rtc-call.enabled / rtc-group-call.enabled
  ├─ GimLifecycle (SmartLifecycle phase=MAX-1000)
  │     ├─ start() → NettyServer.start() + ClusterRouter.subscribe()
  │     └─ stop()  → NettyServer.shutdownGracefully() + ClusterRouter.unsubscribe()
```

`SmartLifecycle` guarantees the IM port is only listened to after the web container is ready, so clients never hit a half-started state.

### Non-Spring environment

The `StartContext` returned by `GimBootstrap.buildWithServer()` provides:

- `start()` / `stop()` for manual lifecycle control
- `facade()` to obtain the `IMServerFacade` and register custom handlers

## Next Steps

- [Core Concept: Packet & Protocol Codec](Core-Concept-Packet-and-Codec.md) — cmd ranges and Protobuf structure in depth
- [Core Concept: Connection & Authentication](Core-Concept-Connection-and-Auth.md) — first-packet auth and device kick-out details
- [Core Concept: SPI Extensions](Core-Concept-SPI-Extensions.md) — all 7 SPIs explained one by one
- [Cluster Deployment & Redis Integration](Cluster-Deployment-and-Redis.md) — production topology and key conventions

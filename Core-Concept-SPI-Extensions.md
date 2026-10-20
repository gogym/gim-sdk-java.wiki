# Core Concept: SPI Extensions

The GIM SDK decouples from specific middleware through **SPIs (Service Provider Interfaces)**. Implement the interfaces below as needed: in a Spring environment `@Component` is all it takes; in non-Spring environments pass them via `GimBootstrap.Builder`.

## SPI Overview

| SPI | Required | Purpose | Features affected |
|-----|----------|---------|-------------------|
| `ImTokenVerifier` | **Required** | verify token and extract userId | all connection authentication |
| `ImIdGenerator` | **Required** | generate message ID / callId / roomId | message delivery, 1:1 call, group call |
| `ImRedisAdapter` | **Required** for cluster / session mgmt | setex / get / setnx / del / publish / set | routing, Pub/Sub, session sharing |
| `ImRedisSubscriber` | **Required** for cluster | Pub/Sub subscription | cross-node message forwarding |
| `ImFriendProvider` | **Required** for friend check / presence notify | friend decisions, friend lists | 1:1 chat validation, online notification |
| `ImGroupMemberProvider` | **Required** for group chat | member lists, mute check, membership | group delivery, group-call invites |
| `ImEventListener` | Optional | event callbacks | message persistence / push / logging |
| `ImSingleCallListener` | Optional | 1:1 call business events | call records, duration billing |
| `ImGroupCallListener` | Optional | group-call business events | room events, members joining/leaving |
| `SfuAdapter` | Needed for group video SFU | interacts with an external SFU | room creation / token issuing |
| `ConnectionCloseListener` | SDK internal | module-level cleanup on disconnect | WebRTC group-call disconnect removal |

## 1. ImTokenVerifier

```java
public interface ImTokenVerifier {
    String verifyAndExtractUserId(String token);
}
```

**Semantics**: receives the client's `BindRequest.token`; a non-null return means authentication passed and the returned value is the `userId`; returning `null` / throwing means failure.

**Typical implementations**: JWT parsing, OAuth2 introspection, database session lookup.

```java
@Component
class JwtVerifier implements ImTokenVerifier {
    public String verifyAndExtractUserId(String token) {
        try {
            Claims c = Jwts.parser().setSigningKey(secret).parseClaimsJws(token).getBody();
            return c.getSubject();   // userId
        } catch (Exception e) {
            return null;
        }
    }
}
```

## 2. ImIdGenerator

```java
public interface ImIdGenerator {
    String generateMsgId();
}
```

**Semantics**: globally unique, roughly increasing string IDs. The same `ImIdGenerator` is also used for `callId` (1:1 and group calls) and `roomId` (group calls).

**Recommended**: snowflake algorithms (Hutool `IdUtil.getSnowflakeNextIdStr()`, Meituan Leaf, Twitter Snowflake).

## 3. ImRedisAdapter

```java
public interface ImRedisAdapter {
    void setex(String key, int seconds, String value);
    String get(String key);
    void set(String key, String value);
    void del(String key);
    void publish(String channel, String message);

    // defaults to false; the SDK then falls back to a non-atomic GET + SETEX occupation
    default boolean setnx(String key, String value, int seconds) { return false; }
}
```

**Advice**: **implement `setnx` if at all possible** — the 1:1 busy-line occupation relies on it for atomic decisions. Without it, there is a tiny race window when the SDK writes `busy:{userId}` (read-then-write is non-atomic).

**Compatible clients**: Jedis / Lettuce / Redisson / Spring Data Redis all work; the SDK binds to no specific client.

## 4. ImRedisSubscriber

```java
public interface ImRedisSubscriber {
    void subscribe(String channel, Consumer<String> callback);
    void unsubscribe();
    boolean isSubscribed();
}
```

**Semantics**: the SDK calls `subscribe(im:cluster:broadcast, msg -> ...)` at startup; you wire the callback into your own Redis client's subscription thread.

**Note**: `subscribe` usually must **run on a separate thread** (Jedis `JedisPubSub` blocks); the SDK does not block its startup flow; `unsubscribe` is used for graceful shutdown.

**Standalone mode**: with `enable-cluster=false` and no such bean, the SDK falls back to an internal `NoOpRedisSubscriber`.

## 5. ImFriendProvider

```java
public interface ImFriendProvider {
    boolean isFriend(String userId, String friendId);
    List<String> getFriendIds(String userId);

    default List<String> getOnlineNotifyFriendIds(String userId) {
        return getFriendIds(userId);
    }
}
```

**Uses**:
- **1:1 chat friend check**: with `gim.check-friend=true`, `SingleChatHandler` calls `isFriend(senderId, receiverId)` and rejects non-friends outright.
- **Online notification**: after successful authentication, `FriendNotifyService` uses `getOnlineNotifyFriendIds` to get the target friends and routes `ONLINE_STATUS_NOTIFY` to each.

**When not needed**, return `true` + an empty list — equivalent to "check disabled, no notifications".

## 6. ImGroupMemberProvider

```java
public interface ImGroupMemberProvider {
    List<String> getGroupMemberUserIds(String groupId);

    default String checkCanSendMessage(String groupId, String userId) { return null; }
    default boolean isGroupMember(String groupId, String userId)      { return true; }
}
```

**Uses**:
- **Group delivery**: `GroupChatHandler` fetches the member list, then routes to each member; the sender is excluded automatically.
- **Mute check**: a non-null return from `checkCanSendMessage` rejects the send, and the returned string is passed through to the sender as the rejection reason.
- **Group-call invites**: when `inviteeIds` is not specified, `GroupCallService` uses this interface to get everyone.

**When absent**: the SDK assembles a `NoOpGroupMemberProvider` and group chat becomes entirely non-functional (empty member lists).

## 7. ImEventListener

```java
public interface ImEventListener {
    default void onUserOnline(String userId, DeviceType device, String serverId) {}
    default void onUserOffline(String userId) {}
    default void onOfflineMessage(ImProto.Packet packet, String receiverId, String reason) {}
    default void onMessageDeliveryFailed(ImProto.Packet packet, String receiverId, String reason) {}
    default void onMessageRecalled(ImProto.Packet packet) {}
    default void onReadReceipt(ImProto.Packet packet) {}
    default void onReceivedMessage(ImProto.Packet packet) {}
}
```

**All methods are default no-ops**; override what you need.

| Event | When it fires | Typical use |
|-------|---------------|-------------|
| `onUserOnline` | after authentication succeeds | login logs, notify admin via WebSocket |
| `onUserOffline` | the user's last device goes offline | update presence, end calls (handled internally by the SDK) |
| `onOfflineMessage` | target user is offline | trigger APNs / FCM push, write to a pull-queue |
| `onMessageDeliveryFailed` | ACK timed out with no more resends | alerting, failure lists |
| `onMessageRecalled` | a recall completes | mark as recalled in the DB |
| `onReadReceipt` | group read receipt (when it can't be auto-routed) | update read position in the DB |
| `onReceivedMessage` | every normally delivered message | **message persistence / async MQ ingestion** |

**Multiple instances**: `GimBootstrap.Builder.addEventListener(l)` can be called repeatedly; in Spring, all `ImEventListener` beans are collected automatically.

## 8. ImSingleCallListener

```java
public interface ImSingleCallListener {
    default void onCallStart(String callId, String callerId, String calleeId, String callType) {}
    default void onCallConnect(String callId, String callerId, String calleeId) {}
    default void onCallEnd(String callId, String callerId, String calleeId,
                           long durationSeconds, CallEndReason reason) {}
}
```

**Use**: 1:1 call detail records, duration billing. The `CallEndReason` enum covers: `hangup / reject / cancel / busy / timeout / disconnect`.

## 9. ImGroupCallListener

```java
public interface ImGroupCallListener {
    default void onCallStart(String callId, String groupId, String roomId,
                             String initiatorId, String callType, GroupCallMode mode) {}
    default void onCallEnd(String callId, String groupId, String roomId,
                           String initiatorId, String callType, GroupCallMode mode,
                           long durationSeconds, String endReason) {}
    default void onMemberJoin(String callId, String roomId, String userId) {}
    default void onMemberLeave(String callId, String roomId, String userId, String reason) {}
}
```

**`endReason`**:
- `ended` the initiator sent `groupCallEnd`
- `timeout` invite timeout, nobody joined
- `empty` empty room reclaimed after TTL

**`reason` (onMemberLeave)**: `leave` voluntary exit / `disconnect` cleanup after disconnect.

## 10. SfuAdapter

```java
public interface SfuAdapter {
    void createRoom(String roomId);
    void destroyRoom(String roomId);
    SfuToken issueToken(String roomId, String userId);
}

class SfuToken {
    String token;   // access JWT
    String url;     // client WebSocket URL
}
```

**Built-in implementation**: `LiveKitSfuAdapter` creates/destroys rooms via the LiveKit Server API and signs HS256 access tokens, depending only on Gson + the JDK HttpClient.

**How to replace it**:
- set `gim.rtc-group-call.sfu-provider=livekit` to use the built-in one
- or implement `SfuAdapter` and register it as a bean — via `@ConditionalOnMissingBean(SfuAdapter.class)` your implementation takes precedence
- with group-call `mode: auto`, if the member count exceeds `mesh-max-members` and an `SfuAdapter` bean exists → SFU is switched in automatically; without one it falls back to Mesh

## 11. ConnectionCloseListener (SDK internal)

**Not a business SPI** — for SDK-internal modules (currently the WebRTC group call) to register disconnect-cleanup logic:

```java
public interface ConnectionCloseListener {
    void onConnectionClosed(String userId);
}
```

`GroupCallSessionManager` registers itself during assembly: when all of a user's devices go offline it auto-leaves the room and broadcasts `participantNotify(leave, reason=disconnect)`.

## Assembly Order (Spring)

```
1. Spring scans your @Component SPI beans
2. GimAutoConfiguration collects them with @Autowired(required=false)
3. IMServerFacade singleton assembly: inject SPIs → build ChannelManager → build Dispatcher → register default Handlers
4. WebRtcAutoConfiguration assembles RTC per gim.rtc-call.enabled / rtc-group-call.enabled
5. SmartLifecycle starts Netty
```

**Key point**: `@ConditionalOnMissingBean` guards every SDK default implementation (`NoOpRedisSubscriber`, `NoOpGroupMemberProvider`, etc.) — your own bean simply overrides it.

## Assembly Order (non-Spring)

```java
StartContext ctx = GimBootstrap.builder()
    .config(props)                 // required
    .tokenVerifier(...)            // required
    .idGenerator(...)              // required
    .redisAdapter(...)             // required for cluster / session management
    .redisSubscriber(...)          // required for cluster
    .friendProvider(...)           // required for friend check / presence notification
    .groupMemberProvider(...)      // required for group chat
    .addEventListener(...)         // can be called multiple times
    .postBuildHook(facade -> ...)  // register custom Handlers
    .buildWithServer();
```

**Validation timing**: `assemble()` validates tiered by `enableCluster`: standalone mode allows `redisAdapter=null`; in cluster mode, missing either Redis SPI throws `IllegalArgumentException` to fail fast.

## Common Pitfalls

| Symptom | Cause |
|---------|-------|
| Startup error "redisAdapter (required in cluster mode...)" | `enable-cluster=true` but no `ImRedisAdapter` injected |
| Group messages get no response | `ImGroupMemberProvider` absent, the `NoOp` fallback returns empty lists |
| 1:1 busy-line occasionally ineffective | `ImRedisAdapter.setnx` left at the default `false`, falling back to GET+SETEX with a race window |
| 1:1 messages not persisted | `ImEventListener.onReceivedMessage` not implemented — the SDK only routes, it never persists |

## Next Steps

- [Messaging: 1:1 & Group Chat](Messaging-Single-and-Group-Chat.md) — concrete message flow inside the handlers
- [WebRTC: 1:1 Call](WebRTC-One-to-One-Call.md) — call events and callId generation
- [WebRTC: Group Video Call](WebRTC-Group-Video-Call.md) — SfuAdapter integration details

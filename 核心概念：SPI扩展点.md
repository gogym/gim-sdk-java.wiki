# 核心概念：SPI 扩展点

GIM SDK 通过 **SPI（Service Provider Interface）** 与具体中间件解耦。业务方按需实现下列接口，Spring 环境下 `@Component` 即可自动接入，非 Spring 环境通过 `GimBootstrap.Builder` 传入。

## SPI 总览

| SPI | 必需性 | 用途 | 影响功能 |
|-----|-------|------|---------|
| `ImTokenVerifier` | **必须** | 校验 token 并提取 userId | 所有连接认证 |
| `ImIdGenerator` | **必须** | 生成消息 ID / callId / roomId | 消息投递、1:1 通话、群通话 |
| `ImRedisAdapter` | 集群 / 会话管理 **必须** | setex / get / setnx / del / publish / set | 路由、Pub/Sub、会话共享 |
| `ImRedisSubscriber` | 集群 **必须** | Pub/Sub 订阅 | 跨节点消息转发 |
| `ImFriendProvider` | 好友校验 / 在线通知 **必须** | 判断好友、拿好友列表 | 单聊校验、上线通知 |
| `ImGroupMemberProvider` | 群聊 **必须** | 群成员列表、禁言、成员判定 | 群聊投递、群通话邀请 |
| `ImEventListener` | 可选 | 事件回调 | 消息持久化 / 推送 / 日志 |
| `ImSingleCallListener` | 可选 | 1:1 通话业务事件 | 话单、时长计费 |
| `ImGroupCallListener` | 可选 | 群通话业务事件 | 房间事件、成员进出 |
| `SfuAdapter` | 群视频 SFU 需要 | 与外部 SFU 交互 | 房间创建 / 凭证签发 |
| `ConnectionCloseListener` | SDK 内部 | 掉线时模块级清理 | WebRTC 群通话掉线出房 |

## 1. ImTokenVerifier

```java
public interface ImTokenVerifier {
    String verifyAndExtractUserId(String token);
}
```

**语义**：客户端 `BindRequest.token` 传入，返回非空即认证通过，`userId` 即为返回值；返回 `null` / 抛异常视为失败。

**典型实现**：JWT 解析、OAuth2 introspection、数据库 session 查询。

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

**语义**：全局唯一、趋势递增的字符串 ID。同一 `ImIdGenerator` 也用于生成 `callId`（1:1 与群通话）与 `roomId`（群通话）。

**推荐**：雪花算法（Huutool `IdUtil.getSnowflakeNextIdStr()`、美团 Leaf、Twitter Snowflake）。

## 3. ImRedisAdapter

```java
public interface ImRedisAdapter {
    void setex(String key, int seconds, String value);
    String get(String key);
    void set(String key, String value);
    void del(String key);
    void publish(String channel, String message);

    // 默认返回 false，SDK 会降级为 GET + SETEX 非原子占位
    default boolean setnx(String key, String value, int seconds) { return false; }
}
```

**建议**：**尽量实现 `setnx`**，1:1 通话忙线占位依赖它做原子判定。若未实现，SDK 在 `busy:{userId}` 写入时存在极小竞态窗口（读-写非原子）。

**适配客户端**：Jedis / Lettuce / Redisson / Spring Data Redis 都可以，SDK 不绑定具体客户端。

## 4. ImRedisSubscriber

```java
public interface ImRedisSubscriber {
    void subscribe(String channel, Consumer<String> callback);
    void unsubscribe();
    boolean isSubscribed();
}
```

**语义**：SDK 启动时调用 `subscribe(im:cluster:broadcast, msg -> ...)`，业务方将消息回调接到自己 Redis 客户端的订阅线程上。

**注意**：`subscribe` 通常需**在独立线程中执行**（Jedis `JedisPubSub` 阻塞），SDK 不阻塞启动流程；`unsubscribe` 用于优雅关闭。

**单机模式**：若 `enable-cluster=false` 且未提供此 Bean，SDK 内部会退化为 `NoOpRedisSubscriber`。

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

**用途**：
- **单聊好友校验**：`gim.check-friend=true` 时，`SingleChatHandler` 会调用 `isFriend(senderId, receiverId)`，非好友直接拒绝。
- **上线通知**：用户认证成功后 `FriendNotifyService` 通过 `getOnlineNotifyFriendIds` 拿到目标好友列表，逐个路由下发 `ONLINE_STATUS_NOTIFY`。

**不需要时可以返回 `true` + 空列表**，等价于"关闭校验、不通知"。

## 6. ImGroupMemberProvider

```java
public interface ImGroupMemberProvider {
    List<String> getGroupMemberUserIds(String groupId);

    default String checkCanSendMessage(String groupId, String userId) { return null; }
    default boolean isGroupMember(String groupId, String userId)      { return true; }
}
```

**用途**：
- **群聊投递**：`GroupChatHandler` 拿到成员列表后遍历路由，发送者自动排除。
- **禁言校验**：`checkCanSendMessage` 返回非空即拒绝发送，返回的字符串作为拒绝原因透传给发送方。
- **群通话邀请**：`GroupCallService` 未指定 `inviteeIds` 时用此接口取全员。

**未提供时**：SDK 会装配 `NoOpGroupMemberProvider`，群聊功能完全不可用（成员列表返回空）。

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

**所有方法 default 空实现**，业务按需覆盖。

| 事件 | 触发时机 | 典型用途 |
|------|---------|---------|
| `onUserOnline` | 认证通过后 | 登录日志、WebSocket 通知管理端 |
| `onUserOffline` | 用户最后一个设备离线 | 更新在线状态、结束通话（SDK 内部已处理） |
| `onOfflineMessage` | 目标用户不在线 | 触发 APNs / FCM 推送、写入待拉取队列 |
| `onMessageDeliveryFailed` | ACK 超时且不再重发 | 告警、失败列表 |
| `onMessageRecalled` | 撤回操作完成 | DB 标记为已撤回 |
| `onReadReceipt` | 群聊已读回执（无法自动路由时） | DB 更新已读位置 |
| `onReceivedMessage` | 所有正常投递的消息 | **消息持久化 / MQ 异步入库** |

**多实例**：`GimBootstrap.Builder.addEventListener(l)` 可多次调用；Spring 环境下所有 `ImEventListener` Bean 均会被自动收集。

## 8. ImSingleCallListener

```java
public interface ImSingleCallListener {
    default void onCallStart(String callId, String callerId, String calleeId, String callType) {}
    default void onCallConnect(String callId, String callerId, String calleeId) {}
    default void onCallEnd(String callId, String callerId, String calleeId,
                           long durationSeconds, CallEndReason reason) {}
}
```

**用途**：1:1 话单统计、时长计费。`reason` 枚举 `CallEndReason` 覆盖：`hangup / reject / cancel / busy / timeout / disconnect`。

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

**`endReason`**：
- `ended` 发起人 `groupCallEnd`
- `timeout` 邀请超时无人加入
- `empty` 空房间 TTL 到期回收

**`reason`（onMemberLeave）**：`leave` 主动退出 / `disconnect` 掉线清理。

## 10. SfuAdapter

```java
public interface SfuAdapter {
    void createRoom(String roomId);
    void destroyRoom(String roomId);
    SfuToken issueToken(String roomId, String userId);
}

class SfuToken {
    String token;   // 接入 JWT
    String url;     // 客户端 WebSocket 地址
}
```

**内置实现**：`LiveKitSfuAdapter` 通过 LiveKit Server API 创建/销毁房间、HS256 签发 access token，仅依赖 Gson + JDK HttpClient。

**替换方式**：
- 配置 `gim.rtc-group-call.sfu-provider=livekit` 使用内置
- 或实现 `SfuAdapter` 并注册为 Bean，SDK 会通过 `@ConditionalOnMissingBean(SfuAdapter.class)` 让你的实现优先
- 群通话 `mode: auto` 时若人数超过 `mesh-max-members` 且 `SfuAdapter` Bean 存在 → 自动切 SFU；无 SfuAdapter 则回退 Mesh

## 11. ConnectionCloseListener（SDK 内部）

**不属于业务 SPI**，供 SDK 内部模块（当前为 WebRTC 群通话）注册掉线清理逻辑：

```java
public interface ConnectionCloseListener {
    void onConnectionClosed(String userId);
}
```

`GroupCallSessionManager` 在装配时把自己注册进去，用户全设备离线即自动出房 + 广播 `participantNotify(leave, reason=disconnect)`。

## 装配顺序（Spring）

```
1. Spring 扫描用户 @Component SPI Bean
2. GimAutoConfiguration 用 @Autowired(required=false) 收集
3. IMServerFacade 单例装配：注入 SPI → 建 ChannelManager → 建 Dispatcher → 注册默认 Handler
4. WebRtcAutoConfiguration 按 gim.rtc-call.enabled / rtc-group-call.enabled 装配 RTC
5. SmartLifecycle 启动 Netty
```

**关键**：`@ConditionalOnMissingBean` 用于所有 SDK 默认实现（如 `NoOpRedisSubscriber`、`NoOpGroupMemberProvider`），用户提供自己的 Bean 即覆盖。

## 装配顺序（非 Spring）

```java
StartContext ctx = GimBootstrap.builder()
    .config(props)                 // 必需
    .tokenVerifier(...)            // 必需
    .idGenerator(...)              // 必需
    .redisAdapter(...)             // 集群 / 会话管理必需
    .redisSubscriber(...)          // 集群必需
    .friendProvider(...)           // 好友校验 / 在线通知必需
    .groupMemberProvider(...)      // 群聊必需
    .addEventListener(...)         // 可多次调用
    .postBuildHook(facade -> ...)  // 注册自定义 Handler
    .buildWithServer();
```

**校验时机**：`assemble()` 内部按 `enableCluster` 分级校验：单机模式允许 `redisAdapter=null`；集群模式两者缺一即 `IllegalArgumentException` 快速失败。

## 常见坑

| 症状 | 原因 |
|------|------|
| 启动报 "redisAdapter（集群模式...必须配置）" | `enable-cluster=true` 但没注入 `ImRedisAdapter` |
| 群聊消息发送无响应 | `ImGroupMemberProvider` 未提供，走了 `NoOp`（返回空列表） |
| 1:1 通话忙线偶发失效 | `ImRedisAdapter.setnx` 用默认实现返回 false，降级为 GET+SETEX，存在竞态 |
| 单聊消息不入库 | 未实现 `ImEventListener.onReceivedMessage`，SDK 只负责路由不做持久化 |

## 下一步

- [消息能力：单聊与群聊](消息能力：单聊与群聊) — 消息在 Handler 中的具体流转
- [WebRTC：1:1 通话](WebRTC：1对1通话) — 话单事件与 callId 生成
- [WebRTC：群视频通话](WebRTC：群视频通话) — SfuAdapter 接入细节

# 集群部署与 Redis 集成

GIM SDK 天然支持多节点集群部署，跨节点消息路由、1:1 通话会话与忙线状态全部通过 Redis 同步。本文说明集群工作原理、部署拓扑与调优建议。

## 1. 单机 vs 集群

| 能力 | 单机（`enable-cluster=false`） | 集群（`enable-cluster=true`） |
|------|-----|-----|
| 消息路由 | 本机 `ChannelManager` | 本机 → Redis → 其他节点 Pub/Sub |
| 1:1 会话状态 | 本地内存 `SingleCallSessionManager` | Redis Hash `im:rtc:call:{callId}` |
| 忙线互斥 | 本地 map | Redis `im:rtc:busy:{userId}` + `setnx` 原子占位 |
| 群通话房间 | 本地 map | 各节点独立持有房间对象，`serverId` 决定归属 |
| 必需 SPI | Token / IdGen | 追加 `ImRedisAdapter` + `ImRedisSubscriber` |

**关键决策**：单机模式允许不注入 `ImRedisAdapter`，SDK 各组件退化为本地态；集群模式**强制要求** Redis 相关 SPI，缺失即 `IllegalArgumentException` 快速失败。

## 2. Redis Key 全景

| Key / Channel | 类型 | TTL | 说明 |
|--------------|------|-----|------|
| `im:route:{userId}` | String (value=serverId) | `heart-beat-interval * 2` | 用户当前所在节点，心跳续期 |
| `im:rtc:busy:{userId}` | String (value=callId) | `session-ttl-seconds` | 1:1 忙线占位，通话结束或掉线时删除 |
| `im:rtc:call:{callId}` | Hash | `session-ttl-seconds` | 1:1 会话元数据（callerId/calleeId/status/connectTime） |
| `im:cluster:broadcast` | Pub/Sub Channel | — | 跨节点消息转发总线 |
| `im:cluster:rtc` | Pub/Sub Channel | — | RTC 信令跨节点转发 |

**Key 命名约定**：所有 key 都以 `im:` 前缀开头，业务方自定义 key 建议另起前缀避免冲突。

## 3. 集群消息流转

以"A 在 Node1 发消息给 B 在 Node2"为例：

```
1. ClientA → TCP → Node1.ChatServerHandler
2. Node1.DefaultMessageDispatcher → SingleChatHandler
3. Node1 本机 ChannelManager 查 B → 未命中
4. Node1.UserRouteService.get("im:route:B") → 得 "node-02"
5. Node1.ClusterMessageRouter.publish(im:cluster:broadcast, {targetServerId=node-02, packet=...})
6. Redis Pub/Sub → 所有订阅该频道的节点收到
7. Node2.ImRedisSubscriber.callback → 判 targetServerId == self
   ├─ 是 → Node2.ChannelManager.get(B) → Channel.write(packet)
   └─ 否 → 忽略
```

**注意**：Redis Pub/Sub 是 **fire-and-forget**，无持久化。节点宕机时未消费的消息会丢失，需要业务侧走离线消息表 + 重连补齐。

## 4. 部署拓扑

### 4.1 最简两节点

```
ClientA ──┐
          ├──▶ LB1 ──▶ Node1 (im:server-id=node-01) ──┐
ClientB ──┤                                            ├──▶ Redis
          └──▶ LB2 ──▶ Node2 (im:server-id=node-02) ──┘
```

**要点**：
- 每个节点的 `server-id` **必须唯一**（不配则自动生成 UUID，重启会变，不推荐）
- 所有节点连同一 Redis 实例
- 负载均衡建议 TCP 层（四层），保持长连接亲和性

### 4.2 生产参考架构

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

**规模建议**：
- 单节点承载 5w ~ 10w 长连接（视硬件与消息频率）
- Redis 建议 **主从 + Sentinel**，Pub/Sub 单实例瓶颈在十万级消息/秒
- 若节点超过 20 台，考虑按 `userId % N` 分片，或用 Redis Cluster

## 5. 配置示例

```yaml
gim:
  server-id: node-01              # 集群内唯一，用于路由回填
  enable-cluster: true
  enable-heart-beat: true
  heart-beat-interval: 30         # 影响 im:route:* TTL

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

  # 1:1 通话会话管理
  rtc-call:
    enabled: true
    ring-timeout-seconds: 60
    session-ttl-seconds: 7200
```

## 6. 会话续期与长通话

`SingleCallSessionManager` 对 **TALKING 状态** 会话按 `session-ttl-seconds / 4` 周期滚动续期：

```
调度器每 30 分钟扫描一次
    for (session : talkingSessions) {
        redisAdapter.setex(im:rtc:call:{callId}, sessionTtl, snapshot);
        redisAdapter.setex(im:rtc:busy:{callerId}, sessionTtl, callId);
        redisAdapter.setex(im:rtc:busy:{calleeId}, sessionTtl, callId);
    }
```

**意义**：即使通话超过 2 小时，也不会因 TTL 到期被清理；同时保证异常宕机后 Redis 数据自然过期回收。

## 7. 掉线清理（跨节点）

```
Node1 检测到用户 U 全部设备离线
    ├─ 本机 ChannelManager 清理
    ├─ 删除 im:route:U
    ├─ ImEventListener.onUserOffline(U)
    ├─ ConnectionCloseListener.onConnectionClosed(U)
    │     └─ SingleCallSessionManager.onDisconnect(U):
    │           ├─ 若 U 在通话中：本节点持有会话 → hangup 通知对端
    │           └─ 若通话在其他节点：publish 到 im:cluster:rtc，目标节点执行 hangup
    └─ GroupCallSessionManager.onDisconnect(U):
          ├─ 从房间移除 U
          └─ 广播 participantNotify(leave, reason=disconnect)
```

## 8. 常见问题

### Q1: 启动报 "redisSubscriber（集群模式必须配置）"

`enable-cluster=true` 但未提供 `ImRedisSubscriber` Bean。参考 `example/spi/RedisSubscriberImpl.java` 用 Spring Data Redis 的 `RedisMessageListenerContainer` 实现。

### Q2: 消息发出去但接收方所在节点没收到

排查步骤：
1. `redis-cli` 查 `im:route:{receiverId}` 是否存在，值是否为期望的 `server-id`
2. `redis-cli PUBLISH im:cluster:broadcast '{"targetServerId":"node-XX", ...}'` 手动验证订阅端能否收到
3. 目标节点日志：确认 `ClusterMessageRouter` 已 subscribe

### Q3: 集群下 1:1 通话忙线判定不准

检查你的 `ImRedisAdapter` 是否实现了 `setnx`。SDK 默认 `setnx` 返回 `false`，会降级为 `GET + SETEX`，两次操作之间若并发请求会互相覆盖。

### Q4: Redis 单点风险

`im:route:*` 丢失 → 用户会被判定离线，重连后立即恢复；`im:rtc:*` 丢失 → 正在进行的通话会失去服务端跟踪，端上超时后自行断开。生产建议 Sentinel 高可用。

### Q5: 集群扩容

新节点直接加入即可：连接同一 Redis，配置独立 `server-id`。路由完全按 `userId` 动态查询，无需 rebalance。

## 9. 性能调优建议

| 维度 | 建议 |
|------|------|
| **Redis** | 主从 + Sentinel；Pub/Sub 走独立实例避免与业务 KV 竞争 |
| **Netty worker** | `worker-threads=0` 自动 CPU 核数；连接数高（>10w）时手动设 2 * CPU |
| **JVM** | G1GC，堆 8G 起，`MaxGCPauseMillis=100` |
| **消息持久化** | `onReceivedMessage` 走 MQ 异步落库，避免阻塞 IO 线程 |
| **离线推送** | `onOfflineMessage` 走独立线程池 + MQ |

## 10. 集群 vs 单机的选择

- **单机**：日均消息量 < 100w，用户 < 1w，无跨区部署需求；配置更简单
- **集群**：多可用区、支持十万级并发、单节点故障要能自动接管

**混合模式**：不同环境（开发/预发/生产）用不同 profile 切换 `enable-cluster`，代码零改动。

## 下一步

- [配置参考：GimProperties](配置参考：GimProperties) — 完整配置项
- [WebRTC：1:1 通话](WebRTC：1对1通话) — 集群下会话管理细节
- [健康检查与运维](健康检查与运维) — Actuator 与监控

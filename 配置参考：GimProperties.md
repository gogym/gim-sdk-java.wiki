# 配置参考：GimProperties

`GimProperties` 是 SDK 的统一配置入口，Spring Boot 下通过 `gim.*` 前缀的 YAML / properties 注入，非 Spring 环境通过 `GimProperties.builder()` 手动装配。

## 顶层配置（`GimProperties`）

| 键 | 类型 | 默认值 | 说明 |
|----|------|--------|------|
| `gim.server-id` | String | 自动生成 UUID | 集群节点标识；建议显式指定，避免重启后变化导致路由脏数据 |
| `gim.enable-cluster` | boolean | false | 是否启用集群模式 |
| `gim.enable-heart-beat` | boolean | true | 是否启用 Netty `IdleStateHandler` 空闲检测 |
| `gim.heart-beat-interval` | int | 30 | 心跳间隔（秒），同时决定 `im:route:*` TTL |
| `gim.enable-offline` | boolean | false | 是否触发离线消息钩子（`onOfflineMessage`） |
| `gim.check-friend` | boolean | false | 单聊是否校验好友关系 |
| `gim.auto-rewrite` | boolean | false | 未 ACK 消息是否自动重发 |
| `gim.re-write-num` | int | 3 | 最大重发次数 |
| `gim.re-write-delay` | long | 1000 | 重发间隔（毫秒） |

## Netty 配置（`NettyProperties`）

以 `gim.netty.*` 为前缀：

| 键 | 类型 | 默认值 | 说明 |
|----|------|--------|------|
| `port` | int | 3333 | IM 长连接监听端口 |
| `host` | String | 0.0.0.0 | 绑定地址，多网卡环境可指定 |
| `boss-threads` | int | 1 | Boss 线程数（负责 accept） |
| `worker-threads` | int | 0 | Worker 线程数，0=自动 CPU 核数 * 2 |
| `backlog` | int | 512 | `ServerBootstrap.option(SO_BACKLOG)` |
| `so-keep-alive` | boolean | true | TCP keepalive |
| `tcp-no-delay` | boolean | true | 禁用 Nagle |
| `so-reuse-address` | boolean | true | 允许复用处于 TIME_WAIT 的地址 |
| `write-buffer-high-water-mark` | int | 65536 | Netty Channel 高水位（字节） |
| `write-buffer-low-water-mark` | int | 32768 | 低水位 |
| `max-frame-size` | int | 1048576 | 单帧最大字节数，超过即断开 |

## 消息配置（`MessageProperties`）

以 `gim.msg.*` 为前缀：

| 键 | 类型 | 默认值 | 说明 |
|----|------|--------|------|
| `store-topic` | String | `im-message-store` | 消息入库 MQ Topic（业务侧使用） |
| `offline-topic` | String | `im-message-offline` | 离线消息 MQ Topic |
| `ack-timeout-seconds` | int | 10 | SERVER_ACK 超时 |
| `max-retries` | int | 3 | DELIVERY_ACK 超时后最大重投次数 |
| `read-receipt-enabled` | boolean | true | 是否启用已读回执路由 |

## 缓存配置（`CacheProperties`）

以 `gim.cache.*` 为前缀，控制 SDK 内部 Caffeine 缓存：

| 键 | 类型 | 默认值 | 说明 |
|----|------|--------|------|
| `maximum-size` | long | 100000 | 最大条目数 |
| `expire-after-write-seconds` | long | 300 | 写入后过期（秒） |
| `expire-after-access-seconds` | long | 0 | 访问后过期，0=不启用 |

主要用于 `UserRouteService` 本地路由缓存，减少 Redis QPS。

## 1:1 通话配置（`RtcCallProperties`）

以 `gim.rtc-call.*` 为前缀：

| 键 | 类型 | 默认值 | 说明 |
|----|------|--------|------|
| `enabled` | boolean | true | 是否启用服务端 1:1 会话管理；false 时退化为纯信令转发 |
| `ring-timeout-seconds` | int | 60 | 振铃超时，服务端自动结束会话并向主叫下发 `callCancel(timeout)` |
| `session-ttl-seconds` | int | 7200 | Redis 会话 key TTL；TALKING 状态滚动续期 |

**会话管理开启后的能力**：
- **忙线互斥**：主叫/被叫任一方已在 1:1 或群通话中 → `callRequest` 拦截 → `callReject(busy)`
- **服务端 callId**：客户端未携带时 `ImIdGenerator` 生成并回传双方（`signalType=9 CALL_ACK`）
- **掉线清理**：全设备离线 → 会话结束 → 对端下发 `callHangup(disconnect)`
- **话单回调**：`ImSingleCallListener` 接收 onCallStart / onCallConnect / onCallEnd

## 群视频配置（`RtcGroupCallProperties`）

以 `gim.rtc-group-call.*` 为前缀：

| 键 | 类型 | 默认值 | 说明 |
|----|------|--------|------|
| `enabled` | boolean | true | 是否启用群视频通话 |
| `mode` | String | `auto` | `auto` 按人数切换 / `mesh` 强制 P2P / `sfu` 强制 SFU |
| `mesh-max-members` | int | 8 | Mesh 模式人数上限；超过切 SFU |
| `max-members` | int | 20 | 群通话最大人数（硬上限，超出拒绝） |
| `invite-timeout-seconds` | int | 60 | 邀请超时无人加入即结束 |
| `empty-room-ttl-seconds` | int | 30 | 空房间回收 TTL |
| `sfu-provider` | String | `none` | `none` / `livekit` |
| `sfu-host` | String | `http://127.0.0.1:7880` | LiveKit Server API 地址 |
| `sfu-api-key` | String | `devkey` | LiveKit API Key |
| `sfu-api-secret` | String | `secret` | LiveKit API Secret |
| `sfu-ws-url` | String | 自动推导 | 客户端连接的 WebSocket URL |
| `sfu-token-ttl-seconds` | int | 3600 | 接入凭证有效期 |

**模式选择规则**：
```
mode=mesh  → 强制 Mesh
mode=sfu   → 强制 SFU（sfu-provider=none 时启动即报错）
mode=auto  → 若成员数 ≤ mesh-max-members 用 Mesh，否则用 SFU；若 SFU 未配置则回退 Mesh
```

**群视频人数限制**（三层防护）：
1. 客户端 UI 层限制邀请数
2. SDK `max-members` 硬校验，超出返回 `participantNotify(ended)` 或拒建
3. 客户端加入前二次校验房间成员数

## 完整 YAML 示例

```yaml
gim:
  server-id: node-01
  enable-cluster: true
  enable-heart-beat: true
  heart-beat-interval: 30
  enable-offline: true
  check-friend: false
  auto-rewrite: true
  re-write-num: 3
  re-write-delay: 1000

  netty:
    port: 3333
    host: 0.0.0.0
    boss-threads: 1
    worker-threads: 0
    backlog: 512
    so-keep-alive: true
    tcp-no-delay: true
    max-frame-size: 1048576

  msg:
    store-topic: im-message-store
    offline-topic: im-message-offline
    ack-timeout-seconds: 10
    max-retries: 3
    read-receipt-enabled: true

  cache:
    maximum-size: 100000
    expire-after-write-seconds: 300

  rtc-call:
    enabled: true
    ring-timeout-seconds: 60
    session-ttl-seconds: 7200

  rtc-group-call:
    enabled: true
    mode: auto
    mesh-max-members: 8
    max-members: 20
    invite-timeout-seconds: 60
    empty-room-ttl-seconds: 30
    sfu-provider: livekit
    sfu-host: http://127.0.0.1:7880
    sfu-api-key: devkey
    sfu-api-secret: secret
    sfu-ws-url: wss://sfu.example.com:7880
    sfu-token-ttl-seconds: 3600
```

## 非 Spring 环境（Builder）

```java
GimProperties props = GimProperties.builder()
        .serverId("node-01")
        .enableCluster(true)
        .nettyPort(3333)
        .enableHeartBeat(true)
        .heartBeatInterval(30)
        .autoRewrite(true)
        .reWriteNum(3)
        .reWriteDelay(1000)
        .build();
```

内部仍会构造 `NettyProperties / MessageProperties` 等子对象。

## 环境变量与外部化配置

Spring Boot 天然支持通过环境变量覆盖，键用大写下划线：

```bash
export GIM_SERVER_ID=node-02
export GIM_NETTY_PORT=3334
export GIM_ENABLE_CLUSTER=true
export SPRING_DATA_REDIS_HOST=redis.internal
```

## 常见配置组合

### 开发单机

```yaml
gim:
  enable-cluster: false
  rtc-call:
    enabled: false          # 纯信令转发，方便客户端调试
  rtc-group-call:
    enabled: false
```

### 预发集群 + 完整 RTC

```yaml
gim:
  enable-cluster: true
  rtc-call:
    enabled: true
  rtc-group-call:
    enabled: true
    mode: auto
    sfu-provider: livekit
```

### 生产高并发

```yaml
gim:
  enable-cluster: true
  heart-beat-interval: 60        # 降低 Redis 写入频率
  netty:
    worker-threads: 16
    backlog: 2048
    max-frame-size: 524288
  cache:
    maximum-size: 500000
    expire-after-write-seconds: 600
  auto-rewrite: true
  re-write-num: 2                # 缩短挂账
  re-write-delay: 500
```

## 下一步

- [架构概览](架构概览) — 配置项对应哪个组件
- [集群部署与 Redis 集成](集群部署与Redis集成) — `enable-cluster` 全景
- [WebRTC：群视频通话](WebRTC：群视频通话) — `rtc-group-call` 深入

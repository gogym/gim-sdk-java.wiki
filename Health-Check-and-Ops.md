# Health Check & Operations

The GIM SDK ships a built-in Spring Boot Actuator health indicator providing observability into node status, Netty port, connection counts and Redis connectivity.

## 1. Actuator Metrics

### 1.1 Dependency

`gim-im-starter` already depends on `spring-boot-starter-actuator` (optional); add it explicitly in your pom:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

Expose the endpoints:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
  endpoint:
    health:
      show-details: always
```

### 1.2 The `imNode` Health Indicator

`ImNodeHealthIndicator` outputs:

```json
{
  "status": "UP",
  "components": {
    "imNode": {
      "status": "UP",
      "details": {
        "serverId": "node-01",
        "clusterEnabled": true,
        "port": 3333,
        "running": true,
        "activeChannels": 18432,
        "totalChannels": 18450,
        "ackTrackerPending": 256,
        "singleCallSessions": 12,
        "groupCallRooms": 3
      }
    }
  }
}
```

| Field | Description |
|-------|-------------|
| `serverId` | current node ID |
| `clusterEnabled` | whether the cluster is on |
| `port` | Netty listen port |
| `running` | Netty `isClosed() == false` |
| `activeChannels` | active Channel count (authenticated) |
| `totalChannels` | all Channels (including still authenticating) |
| `ackTrackerPending` | in-flight messages waiting for ACK |
| `singleCallSessions` | ongoing 1:1 call sessions |
| `groupCallRooms` | ongoing group-call rooms |

### 1.3 Status Decision

- **UP**: `running=true` and the port is listening
- **DOWN**: Netty not started / already stopped
- **OUT_OF_SERVICE**: set manually via `management.endpoint.health.group.imNode.status=OUT_OF_SERVICE`, used for graceful retirement

## 2. Micrometer Metrics (Optional)

The SDK logs via `@Slf4j` internally; for fine-grained metrics call Micrometer from your SPI / listeners:

```java
@Component
class MyEventListener implements ImEventListener {
    private final MeterRegistry registry;

    public void onReceivedMessage(ImProto.Packet p) {
        registry.counter("im.message.received", "cmd", String.valueOf(p.getCmd())).increment();
    }

    public void onMessageDeliveryFailed(ImProto.Packet p, String receiverId, String reason) {
        registry.counter("im.message.delivery.failed", "reason", reason).increment();
    }
}
```

**Metrics worth watching**:

| Metric | Type | Description |
|--------|------|-------------|
| `im.connection.active` | Gauge | active Channel count |
| `im.bind.success` / `im.bind.fail` | Counter | authentication success/failure counts |
| `im.message.sent` | Counter (tag: cmd) | upstream messages handled by the server |
| `im.message.delivered` | Counter | DELIVERY_ACK arrivals |
| `im.message.delivery.failed` | Counter (tag: reason) | delivery failures |
| `im.rtc.call.active` | Gauge | 1:1 session count |
| `im.rtc.group.active` | Gauge | group-call room count |

## 3. Logging Conventions

### 3.1 Lombok `@Slf4j` throughout

Every SDK class injects `log` via `@Slf4j` — no `System.out`, no manual `LoggerFactory.getLogger`. Keeping your code consistent is recommended.

### 3.2 Key Log Levels

| Level | Scenarios |
|-------|-----------|
| `INFO` | node start/stop, cluster subscriptions, Netty bind, call start/end |
| `DEBUG` | single-message routing, handler dispatch, Redis operations |
| `WARN` | auth failures, delivery failures, kick-outs, heartbeat timeouts |
| `ERROR` | Redis connection errors, uncaught exceptions from handlers |

### 3.3 Silencing SDK Log Noise

```yaml
logging:
  level:
    io.getbit.gim: INFO
    io.getbit.gim.core.message.ack: WARN   # hide voluminous in-flight logs
    io.netty: WARN
```

## 4. Graceful Start/Stop

### 4.1 Spring Context Shutdown Order

```
SIGTERM
    ↓
Spring Boot shutdown hook
    ↓
SmartLifecycle.stop() in reverse phase order
    ├─ WebRtcAutoConfiguration-related beans stop (schedulers, Redis subscriptions)
    └─ GimLifecycle.stop()
        ├─ NettyServer.shutdownGracefully()
        ├─ all Channels close → channelInactive triggers cleanup
        └─ GimThreads pool shutdown
    ↓
Spring bean destroy() in reverse order
```

### 4.2 Phased Retirement

For rolling upgrades you want "stop accepting new connections + drain existing ones":

```bash
# 1. make imNode report OUT_OF_SERVICE via the actuator serviceregistry endpoint
curl -X POST http://node:8080/actuator/serviceregistry -d 'status=OUT_OF_SERVICE'

# 2. the LB health check fails and removes the node (wait ~30s)

# 3. proactively close all Channels so clients reconnect to other nodes
#   (the SDK exposes no batch-close API; do it via process restart or your own endpoint)

# 4. SIGTERM graceful shutdown
```

### 4.3 Shutdown Timeout

Netty `shutdownGracefully(quietPeriod, timeout, unit)` is hardcoded to `(2, 15, SECONDS)` in `NettyServer`; with a large number of long connections needing a longer drain, call `nettyServer.shutdown()` yourself after `GimBootstrap` to override.

## 5. Common Operational Tasks

### 5.1 Check current connection count

- Actuator `/actuator/health` → `activeChannels`
- or Redis: `EVAL "return #PUBSUB_CHANNELS" 0` (indirect)
- or OS level: `ss -tn state established '( sport = :3333 )' | wc -l`

### 5.2 Kick a user offline

The SDK has no built-in admin API; compose it via `IMServerFacade`:

```java
@Autowired IMServerFacade facade;

public void kickUser(String userId, int code, String reason) {
    ImProto.Packet kick = PacketCodec.buildKickNotify(code, reason);
    facade.sendToUser(userId, kick);
    facade.closeUserChannels(userId);   // if the SDK doesn't provide it, grab the channels from ChannelManager and close them yourself
}
```

### 5.3 Broadcast a system notice

```java
ImProto.Packet p = PacketCodec.create(Cmd.SINGLE_CHAT_MSG, 0L,
        ImProto.ChatMessage.newBuilder()
                .setSenderId("system")
                .setContentType(1)
                .setContent("Maintenance notice...")
                .build());

onlineUserIds.forEach(uid -> facade.sendToUser(uid, p));
```

### 5.4 Redis connection failure

- **Standalone mode**: only affects 1:1 session sharing; features degrade but don't break
- **Cluster mode**: routing is unavailable and every cross-node message fails outright; `ClusterMessageRouter` logs ERROR and throws a runtime exception — the node should be pulled from the LB

## 6. Monitoring & Alerting Recommendations

| Metric | Threshold | Action |
|--------|-----------|--------|
| `activeChannels` > 80k per node | hardware ceiling warning | scale out early |
| `ackTrackerPending` spikes 10x | downstream receivers misbehaving | check network / receiver cluster |
| `im.bind.fail` rate > 100/min | token service outage or attack | check the `ImTokenVerifier` backend |
| `im.message.delivery.failed` > 5% | delivery pipeline issue | check Redis / network |
| `singleCallSessions` > 1000 per node | RTC session leak risk | check abnormal-disconnect cleanup |

## 7. Deployment Checklist

**Before going live**:

- [ ] `gim.server-id` set explicitly and unique
- [ ] Redis connection string points at production Sentinel / Cluster
- [ ] Actuator endpoints reachable only via intranet or authenticated access
- [ ] production-grade `ImTokenVerifier` (not the simplified example one)
- [ ] `ImIdGenerator` collision-free across distributed deployment (snowflake workerId sharding)
- [ ] Netty `worker-threads` matched to CPU
- [ ] `auto-rewrite` + `re-write-num` consistent with your business QoS
- [ ] group video `mesh-max-members` / `max-members` sized to your usage
- [ ] JVM flags: G1GC, heap size, `-XX:MaxDirectMemorySize` matched to Netty usage
- [ ] logs shipped to ELK / Loki, key metrics scraped by Prometheus

## Next Steps

- [Cluster Deployment & Redis Integration](Cluster-Deployment-and-Redis.md)
- [Architecture Overview](Architecture-Overview.md) — component start/stop order

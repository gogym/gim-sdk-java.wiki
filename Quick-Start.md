# Quick Start

This guide builds a runnable GIM IM service from scratch, covering three typical scenarios: Spring Boot integration, non-Spring manual assembly, and cluster mode.

## 0. Prerequisites

- JDK 11 or higher
- Maven 3.6+
- An available Redis instance (required for cluster mode / 1:1 call session management)
- The published SDK: `io.getbit:gim-im-starter` (for local development, run `mvn install` to publish to your local repository first)

## 1. Spring Boot Integration

### 1.1 Add the dependency

```xml
<dependency>
    <groupId>io.getbit</groupId>
    <artifactId>gim-im-starter</artifactId>
    <version>1.0.1-SNAPSHOT</version>
</dependency>

<!-- The starter already includes:
     - gim-im-protocol
     - gim-im-core
     - gim-im-webrtc
     - spring-boot-starter (provided/optional)
     - lombok
     - slf4j
-->
```

### 1.2 Configure `application.yml`

```yaml
server:
  port: 8080

gim:
  netty:
    port: 3333              # IM long-connection port
    boss-threads: 1
    worker-threads: 0       # 0 = auto
    backlog: 512
  enable-heart-beat: true
  heart-beat-interval: 30   # seconds
  enable-cluster: false     # standalone deployment
  auto-rewrite: true        # auto-resend un-ACKed messages
  re-write-num: 3
  re-write-delay: 1000
  msg:
    ack-timeout-seconds: 10
    max-retries: 3
  rtc-call:
    enabled: true           # 1:1 call session management
    ring-timeout-seconds: 60
    session-ttl-seconds: 7200
  rtc-group-call:
    enabled: true           # group video
    mode: auto              # auto / mesh / sfu
    mesh-max-members: 8
    invite-timeout-seconds: 60
    empty-room-ttl-seconds: 30
    sfu-provider: none

spring:
  data:
    redis:
      host: 127.0.0.1
      port: 6379
```

### 1.3 Implement the required SPI

Three beans are the minimum to boot: **token verification** + **ID generation** + **Redis adapter** (when cluster or 1:1 session management is enabled).

```java
@Component
class TokenVerifierImpl implements ImTokenVerifier {
    @Override
    public String verifyAndExtractUserId(String token) {
        // Extract userId from JWT / OAuth2; returning null means authentication failed
        return JwtParser.parse(token);
    }
}

@Component
class IdGeneratorImpl implements ImIdGenerator {
    @Override
    public String generateMsgId() {
        return Snowflake.nextIdStr();
    }
}

@Component
class RedisAdapterImpl implements ImRedisAdapter {
    private final StringRedisTemplate redis;
    RedisAdapterImpl(StringRedisTemplate redis) { this.redis = redis; }

    public void setex(String k, int sec, String v) { redis.opsForValue().set(k, v, sec, TimeUnit.SECONDS); }
    public String get(String k)                     { return redis.opsForValue().get(k); }
    public void set(String k, String v)             { redis.opsForValue().set(k, v); }
    public void del(String k)                       { redis.delete(k); }
    public void publish(String ch, String msg)      { redis.convertAndSend(ch, msg); }
    public boolean setnx(String k, String v, int s) {   // recommended, used for atomic 1:1 busy-line occupation
        Boolean ok = redis.opsForValue().setIfAbsent(k, v, s, TimeUnit.SECONDS);
        return Boolean.TRUE.equals(ok);
    }
}
```

### 1.4 Main class

```java
@SpringBootApplication
public class ImApplication {
    public static void main(String[] args) {
        SpringApplication.run(ImApplication.class, args);
    }
}
```

After startup the SDK will:
1. `GimAutoConfiguration` wires the core components (ChannelManager / AuthHandler / Dispatcher / Handlers)
2. `WebRtcAutoConfiguration` wires the RTC session and group-call managers (if enabled)
3. `GimLifecycle` (`SmartLifecycle`) starts the Netty server once the Spring context refresh completes
4. Actuator `/actuator/health` reports the `imNode` health status

## 2. Non-Spring Environments (`GimBootstrap`)

```java
public class NonSpringExample {
    public static void main(String[] args) {
        GimProperties config = GimProperties.builder()
                .nettyPort(3333)
                .enableCluster(false)
                .enableHeartBeat(true)
                .heartBeatInterval(30)
                .build();

        StartContext ctx = GimBootstrap.builder()
                .config(config)
                .tokenVerifier(myTokenVerifier)
                .idGenerator(myIdGenerator)
                .redisAdapter(myRedisAdapter)                  // required for cluster / session management
                .redisSubscriber(myRedisSubscriber)            // required for cluster
                .friendProvider(myFriendProvider)              // friend check / presence notification
                .groupMemberProvider(myGroupMemberProvider)    // required for group chat
                .addEventListener(myEventListener)
                .buildWithServer();

        ctx.start();

        Runtime.getRuntime().addShutdownHook(new Thread(ctx::stop));
    }
}
```

**Key differences**:
- `build()` returns only an `IMServerFacade`; you create/start the Netty server yourself.
- `buildWithServer()` returns a `StartContext` containing `facade / nettyServer / clusterRouter`, on which you can call `start()` / `stop()` directly.

## 3. Cluster Mode

With the cluster switch enabled, multiple nodes share the routing table and the message bus via Redis:

```yaml
gim:
  enable-cluster: true
  # server-id: node-01     # auto-generated UUID if unset
```

Required SPI: **`ImRedisAdapter` + `ImRedisSubscriber`** (the subscriber must actually register callbacks in `subscribe`; see `example/spi/RedisSubscriberImpl.java` for a sample).

Node startup flow:

```
Node1 starts
├─ UserRouteService subscribes Redis: im:route:*  ← used to look up which node a userId is on
├─ ClusterMessageRouter subscribes channel im:cluster:broadcast ← receives forwarding from other nodes
└─ Netty listens on the port, waiting for client BIND_REQ

ClientA connects to Node1 → Node1 writes userId→node-01 into im:route:{userId}
ClientB connects to Node2 → Node2 writes userId→node-02 into im:route:{userId}

ClientA sends a message to ClientB:
Node1 route lookup → node-02 ≠ local → publish to im:cluster:broadcast
Node2 receives via subscription → finds the Channel in local ChannelManager → delivers
```

## 4. Group Video Call (Mesh / SFU)

### 4.1 Mesh mode (default, ≤8 members)

All you need is `gim.rtc-group-call.enabled=true`; internally the SDK:
- Maintains room state on the server (`GroupCallSessionManager`)
- Clients send `signalType=1 offer` to a specific peer, and `RtcGroupHandler` fans out the forwarding
- Members joining/leaving are broadcast via `signalType=26 participantNotify`

### 4.2 SFU mode (>8 members or explicitly configured)

Integrating the built-in LiveKit reference implementation:

```yaml
gim:
  rtc-group-call:
    enabled: true
    mode: auto                # or force sfu
    mesh-max-members: 8
    sfu-provider: livekit
    sfu-host: http://127.0.0.1:7880
    sfu-api-key: devkey
    sfu-api-secret: secret
    sfu-ws-url: wss://sfu.example.com:7880
    sfu-token-ttl-seconds: 3600
```

Or integrate any SFU:

```java
@Component
class MySfuAdapter implements SfuAdapter {
    public void createRoom(String roomId)  { /* call the SFU API to create the room */ }
    public void destroyRoom(String roomId) { /* destroy it */ }
    public SfuToken issueToken(String roomId, String userId) {
        return new SfuToken(jwtToken, "wss://sfu.example.com");
    }
}
```

## 5. Verify the Run

### 5.1 Trigger the health check with curl

```bash
curl http://localhost:8080/actuator/health
# {"status":"UP","components":{"imNode":{"status":"UP","details":{"port":3333,"running":true,...}}}}
```

### 5.2 Bind manually with a TCP client

- Open a TCP connection → send `Packet{cmd=BIND_REQ, body=BindRequest}` → receive `BIND_RESP`
- For a complete example see the Packet construction code in `example/src/main/java/com/example/im/GroupCallExample.java`

## Next Steps

- Dive into the [Architecture Overview](Architecture-Overview.md)
- Learn the cmd allocation rules in [Packet & Protocol Codec](Core-Concept-Packet-and-Codec.md)
- Read [SPI Extensions](Core-Concept-SPI-Extensions.md) to pick your integration surface
- For production deployment see [Cluster Deployment & Redis Integration](Cluster-Deployment-and-Redis.md)

# GIM IM SDK Documentation

Welcome to **GIM IM SDK** — a Netty + Protobuf based, out-of-the-box, cluster-ready Java IM server-side SDK.

> This documentation set is also available in Chinese: [Chinese Wiki Home](Home).

## Introduction

GIM consolidates the common capabilities of an IM server into the SDK; you only implement 7 SPI interfaces to get:

- Long-connection management (authentication, heartbeat, same-device-type kick-out)
- Messaging (1:1 chat, group chat, recall, read receipt, delivery acknowledgement)
- Reliable delivery (SERVER_ACK / DELIVERY_ACK / auto resend)
- Cluster routing (cross-node forwarding via Redis Pub/Sub)
- WebRTC signaling (1:1 call + group video, Mesh / SFU hybrid architecture)

### Modules

| Module | Description |
|--------|-------------|
| **gim-im-protocol** | Protobuf protocol definition and codec utilities |
| **gim-im-core** | Core engine: Netty server, auth, routing, ACK/heartbeat, SPI |
| **gim-im-webrtc** | 1:1 call and group video call: session/room management, SFU adapters |
| **gim-im-starter** | Spring Boot auto-configuration (core + webrtc) and Actuator health indicator |
| **example** | Four complete examples: Spring Boot / non-Spring / cluster / group call |

## Documentation Index

- [Quick Start](Quick-Start.md)
- [Architecture Overview](Architecture-Overview.md)
- [Core Concept: Packet & Protocol Codec](Core-Concept-Packet-and-Codec.md)
- [Core Concept: Connection & Authentication](Core-Concept-Connection-and-Auth.md)
- [Core Concept: SPI Extensions](Core-Concept-SPI-Extensions.md)
- [Messaging: 1:1 & Group Chat](Messaging-Single-and-Group-Chat.md)
- [Messaging: Heartbeat & Reliable Delivery](Messaging-Heartbeat-and-Reliable-Delivery.md)
- [Messaging: Recall, Read Receipt & Presence](Messaging-Recall-Read-Receipt-Online-Status.md)
- [Cluster Deployment & Redis Integration](Cluster-Deployment-and-Redis.md)
- [Configuration Reference: GimProperties](Configuration-Reference-GimProperties.md)
- [Health Check & Operations](Health-Check-and-Ops.md)
- [WebRTC: 1:1 Call](WebRTC-One-to-One-Call.md)
- [WebRTC: Group Video Call (Mesh + SFU)](WebRTC-Group-Video-Call.md)

## Requirements

| Component | Version requirement |
|-----------|-------------------|
| **JDK** | SDK compiled with target 11; runtime 11 / 17 / 21 all supported |
| **Spring Boot** | 2.7.x (starter dependency); Boot 3 requires JDK 17+ |
| **Netty** | 4.1.117.Final |
| **Protobuf** | 4.36.0 |
| **Build tool** | Maven 3.6+ |

## Maven Dependency

```xml
<!-- One-click: core + webrtc + auto-configuration -->
<dependency>
    <groupId>io.getbit</groupId>
    <artifactId>gim-im-starter</artifactId>
    <version>1.0.1-SNAPSHOT</version>
</dependency>

<!-- Or pick individual modules -->
<dependency>
    <groupId>io.getbit</groupId>
    <artifactId>gim-im-core</artifactId>
    <version>1.0.1-SNAPSHOT</version>
</dependency>
<dependency>
    <groupId>io.getbit</groupId>
    <artifactId>gim-im-webrtc</artifactId>
    <version>1.0.1-SNAPSHOT</version>
</dependency>
<dependency>
    <groupId>io.getbit</groupId>
    <artifactId>gim-im-protocol</artifactId>
    <version>1.0.1-SNAPSHOT</version>
</dependency>
```

## Minimal Example (Spring Boot)

```java
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
        // SDK auto-configures the Netty server, listening on gim.netty.port (default 3333)
    }
}

@Component
class MyTokenVerifier implements ImTokenVerifier {
    public String verifyAndExtractUserId(String token) {
        return parseJwt(token);   // returning null rejects the connection
    }
}

@Component
class MyIdGenerator implements ImIdGenerator {
    public String generateMsgId() {
        return snowflake.nextIdStr();
    }
}
```

## Minimal Example (non-Spring)

```java
StartContext ctx = GimBootstrap.builder()
        .config(GimProperties.builder().nettyPort(3333).build())
        .tokenVerifier(myVerifier)
        .idGenerator(myIdGenerator)
        .buildWithServer();

ctx.start();   // start the Netty server
// ctx.stop(); // graceful shutdown
```

## License

Apache License 2.0, see the [LICENSE](https://github.com/gogym/gim-sdk-java/blob/master/LICENSE) file at the project root.

## Author

**gogym** · <https://github.com/gogym> · <189155278@qq.com>

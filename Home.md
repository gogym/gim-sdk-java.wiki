# GIM IM SDK 使用文档

[**中文**](Home) | [English](Home-EN)

欢迎使用 **GIM IM SDK** —— 基于 Netty + Protobuf 构建、开箱即用、集群就绪的 Java IM 服务端 SDK。

## 简介

GIM 把 IM 服务端的通用能力沉淀到 SDK 内部，业务方只需实现 7 个 SPI 接口，即可获得：

- 长连接管理（认证、心跳、多端互踢）
- 消息收发（单聊、群聊、撤回、已读、投递确认）
- 可靠投递（SERVER_ACK / DELIVERY_ACK / 自动重发）
- 集群路由（Redis Pub/Sub 跨节点转发）
- WebRTC 信令（1:1 通话 + 群视频，Mesh / SFU 混合架构）

### 模块说明

| 模块 | 说明 |
|------|------|
| **gim-im-protocol** | Protobuf 协议定义与编解码工具 |
| **gim-im-core** | 核心引擎：Netty 服务器、认证、路由、ACK/心跳、SPI |
| **gim-im-webrtc** | 1:1 通话与群视频通话：会话/房间管理、SFU 适配 |
| **gim-im-starter** | Spring Boot 自动装配（core + webrtc）与 Actuator 健康指标 |
| **example** | Spring Boot / 非 Spring / 集群 / 群通话四类完整示例 |

## 文档目录

- [快速开始](快速开始)
- [架构概览](架构概览)
- [核心概念：Packet 与协议编解码](核心概念：Packet与协议编解码)
- [核心概念：连接与认证](核心概念：连接与认证)
- [核心概念：SPI 扩展点](核心概念：SPI扩展点)
- [消息能力：单聊与群聊](消息能力：单聊与群聊)
- [消息能力：心跳与可靠投递](消息能力：心跳与可靠投递)
- [消息能力：撤回、已读与在线状态](消息能力：撤回、已读与在线状态)
- [集群部署与 Redis 集成](集群部署与Redis集成)
- [配置参考：GimProperties](配置参考：GimProperties)
- [健康检查与运维](健康检查与运维)
- [WebRTC：1:1 通话](WebRTC：1%3A1通话)
- [WebRTC：群视频通话（Mesh + SFU）](WebRTC：群视频通话)

英文文档见 [en/Home](Home-EN)。

## 环境要求

| 组件 | 版本要求 |
|------|---------|
| **JDK** | SDK 编译目标 11；运行环境 11 / 17 / 21 均可 |
| **Spring Boot** | 2.7.x（starter 依赖）；Boot 3 需 JDK 17+ |
| **Netty** | 4.1.117.Final |
| **Protobuf** | 4.36.0 |
| **构建工具** | Maven 3.6+ |

## Maven 引入

```xml
<!-- 一键引入：core + webrtc + 自动装配 -->
<dependency>
    <groupId>io.getbit</groupId>
    <artifactId>gim-im-starter</artifactId>
    <version>1.0.1-SNAPSHOT</version>
</dependency>

<!-- 或按需引入 -->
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

## 最简示例（Spring Boot）

```java
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
        // SDK 自动装配 Netty 服务器，监听 gim.netty.port，默认 3333
    }
}

@Component
class MyTokenVerifier implements ImTokenVerifier {
    public String verifyAndExtractUserId(String token) {
        return parseJwt(token);   // 返回 null 即拒绝连接
    }
}

@Component
class MyIdGenerator implements ImIdGenerator {
    public String generateMsgId() {
        return snowflake.nextIdStr();
    }
}
```

## 最简示例（非 Spring）

```java
StartContext ctx = GimBootstrap.builder()
        .config(GimProperties.builder().nettyPort(3333).build())
        .tokenVerifier(myVerifier)
        .idGenerator(myIdGenerator)
        .buildWithServer();

ctx.start();   // 启动 Netty 服务器
// ctx.stop(); // 优雅关闭
```

## 许可证

Apache License 2.0，详见项目根目录 [LICENSE](https://github.com/gogym/gim-sdk-java/blob/master/LICENSE)。

## 作者

**gogym** · <https://github.com/gogym> · <189155278@qq.com>

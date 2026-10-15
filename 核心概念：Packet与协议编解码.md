# 核心概念：Packet 与协议编解码

GIM 使用 **Protobuf 二进制协议**，所有消息通过统一的 `Packet` 信封传输，业务语义放在 `Packet.body` 里，由 `cmd` 决定反序列化到哪个 message。

## 1. Packet 信封

```proto
message Packet {
  int32  cmd        = 1;   // 命令类型（见 Cmd）
  int64  sequence   = 2;   // 客户端消息序号（去重 + ACK 关联）
  string requestId  = 3;   // 客户端生成的 UUID，幂等
  int64  timestamp  = 4;   // 毫秒时间戳
  bytes  body       = 5;   // 业务消息体（Protobuf 序列化的具体 message）
}
```

**为什么用统一信封？**

- 路由与协议层只关心 `cmd`，无需理解 body
- 新增业务消息只需增一个 cmd + message，SDK 内核零改动
- `sequence` 与 `requestId` 提供幂等基础，`timestamp` 供服务端计算耗时

## 2. Cmd 号段分配

Cmd 是 SDK 与客户端约定的**消息大类编号**，定义在 `io.getbit.gim.protocol.codec.Cmd`：

| 号段 | 用途 | 已用 cmd |
|------|------|---------|
| 1 ~ 9 | 连接管理 | `BIND_REQ=1`, `BIND_RESP=2`, `HEARTBEAT_REQ=3`, `HEARTBEAT_RESP=4`, `KICK_NOTIFY=5` |
| 10 ~ 19 | 聊天消息 | `SINGLE_CHAT_MSG=10`, `GROUP_CHAT_MSG=11`, `SERVER_ACK=12`, `DELIVERY_ACK=13`, `READ_RECEIPT=14`, `MSG_RECALL_REQ=15`, `MSG_RECALL_NOTIFY=16` |
| 20 ~ 29 | 在线状态 | `ONLINE_STATUS_NOTIFY=20` |
| 30 ~ 39 | 好友通知 | `FRIEND_REQUEST_NOTIFY=30`, `FRIEND_STATUS_NOTIFY=31` |
| 40 ~ 49 | 群组通知 | `GROUP_MEMBER_NOTIFY=40`, `GROUP_NOTIFY=41`, `GROUP_JOIN_REQUEST_NOTIFY=42` |
| 50 ~ 59 | WebRTC 信令 | `RTC_SIGNAL=50`, `RTC_GROUP=51` |

新增 cmd 请遵循号段隔离，避免破坏客户端版本兼容。

## 3. WebRTC signalType 编号约定

RTC 有两级分类：**cmd=50/51** 决定"1:1 还是群"，**signalType** 决定"具体是哪一步"。

| signalType | 名称 | 场景 | 方向 |
|-----------|------|------|------|
| 1 | offer | 通用 | 双向转发 |
| 2 | answer | 通用 | 双向转发 |
| 3 | iceCandidate | 通用 | 双向转发 |
| 4 | callRequest | 1:1 | 客户端 → 服务端 → 被叫 |
| 5 | callAccept | 1:1 | 被叫 → 服务端 → 主叫 |
| 6 | callReject | 1:1 | 被叫 / 服务端 |
| 7 | callCancel | 1:1 | 主叫 / 服务端（振铃超时） |
| 8 | callHangup | 1:1 | 双方 / 服务端（掉线清理） |
| **9** | **callAck** | 1:1 | **服务端 → 主叫**，回填服务端生成的 callId |
| 20 | groupCallRequest | 群 | 客户端 → 服务端 |
| 21 | groupCallInvite | 群 | 服务端 → 成员 |
| 22 | groupCallJoin | 群 | 客户端 → 服务端 |
| 23 | groupCallReject | 群 | 客户端 → 服务端 |
| 24 | groupCallLeave | 群 | 客户端 → 服务端 |
| 25 | groupCallEnd | 群 | 客户端 → 服务端 |
| 26 | participantNotify | 群 | 服务端 → 成员 |
| 27 | roomState | 群 | 服务端 → 成员 |
| **100** | **mediaState** | 1:1 与群共用 | 客户端 → 服务端（1:1 转发；群聚合广播） |

**设计要点**：
- 1:1 与群**共用同一 signalType 数值空间**，1~9 独占 1:1 与通用媒体信令；20~27 独占群；100 独立跨场景。
- `callAck=9` 低位紧贴呼叫流程；`mediaState=100` 高位与生命周期号段隔离，避免未来 1:1 与群扩展冲突。

## 4. 主要 message 结构

### ChatMessage（cmd=10 单聊 / 11 群聊）

```proto
message ChatMessage {
  string msgId          = 1;   // 服务端分配的消息ID
  int32  chatType       = 2;   // 1-单聊 2-群聊
  string senderId       = 3;
  string receiverId     = 4;   // 单聊=对端 userId，群聊=groupId
  int32  contentType    = 5;   // 见 ContentType
  string content        = 6;   // 文本 或 JSON（文件/位置等）
  string conversationId = 7;
  map<string, string> ext = 8;
}
```

### ServerAck / DeliveryAck

```proto
message ServerAck {
  string clientRequestId = 1;  // 关联原始请求
  string serverMsgId     = 2;
  int32  code            = 3;
  int64  serverTime      = 4;
}

message DeliveryAck {
  string msgId     = 1;
  string senderId  = 2;   // 送达确认方 userId（原接收方）
}
```

### RtcSignal（cmd=50）/ RtcGroup（cmd=51）

```proto
message RtcSignal {
  int32  signalType = 1;
  string senderId   = 2;
  string receiverId = 3;
  string payload    = 4;   // JSON：SDP / ICE / 通话类型
  string callId     = 5;   // 空则服务端生成
}

message RtcGroup {
  int32  signalType = 1;
  string senderId   = 2;
  string groupId    = 3;
  string payload    = 4;
  string callId     = 5;
  string roomId     = 6;   // 服务端建房间时生成
  int32  mode       = 7;   // 0-Mesh 1-SFU（服务端按房间实际模式回填）
}
```

## 5. ContentType 与 DeviceType

### ContentType（`ChatMessage.contentType`）

| 枚举 | 值 | 说明 | 推送文案 |
|------|---|------|---------|
| TEXT | 1 | 文字 | content 非空则透传 |
| IMAGE | 2 | 图片 | `[图片]` |
| AUDIO | 3 | 语音 | `[语音]` |
| VIDEO | 4 | 视频 | `[视频]` |
| FILE | 5 | 文件 | `[文件]` |
| LOCATION | 6 | 位置 | `[位置]` |
| CUSTOM | 7 | 自定义 | `[自定义消息]` |
| CALL_RECORD | 8 | 通话记录 | `[通话记录]` |

### DeviceType（多端互踢粒度）

- `mobile` 手机
- `desktop` 桌面
- `web` 网页
- `pad` 平板

**同 DeviceType 互踢，不同 DeviceType 并存**。示例：用户 A 已在 iPhone 登录，再登录 iPad → `pad` 与 `mobile` 并存；再登录另一部手机 → 旧 mobile 被踢并收到 `KICK_NOTIFY(code=409)`。

## 6. PacketCodec 工具类

`io.getbit.gim.protocol.codec.PacketCodec` 提供创建与解析双向工具：

```java
// 创建
ImProto.Packet pkt = PacketCodec.create(
        Cmd.SINGLE_CHAT_MSG,
        1001L,
        "req-uuid-001",
        chatMessage);

// 解析
ImProto.ChatMessage body = PacketCodec.parseChatMessage(pkt);

// 快捷构造响应
ImProto.Packet ack = PacketCodec.buildServerAck("req-uuid-001", "msg-8888", 1001L);
```

**约定**：所有从服务端下发给客户端的 Packet 都通过 `PacketCodec.buildXxx` 系列构造，避免手工拼字段。

## 7. 帧格式与编解码器

Netty Pipeline：

```
ByteBuf (from socket)
   ↓
LengthFieldBasedFrameDecoder  // 4 字节大端长度前缀 + body
   ↓
PacketCodec (ByteToMessageCodec<ImProto.Packet>)
   ↓ 解码：Packet.parseFrom(byte[])
   ↓ 编码：packet.toByteArray() → 前置 4 字节长度
   ↓
业务 Handler
```

**单帧最大长度**默认 1 MB（可配），超过直接断开连接，防止大包攻击。

## 8. 扩展新的 cmd

Step-by-step：

1. 在 `ImProto.proto` 增加 message：

   ```proto
   // cmd = 60: 自定义业务通知
   message MyBizNotify {
     string bizId = 1;
     string data  = 2;
   }
   ```

2. 重新运行 `mvn -pl gim-im-protocol install`，protoc 会更新 `ImProto.java`。

3. 在 `Cmd.java` 添加常量：

   ```java
   int MY_BIZ_NOTIFY = 60;   // 新号段
   ```

4. 在 `PacketCodec.java` 添加解析方法：

   ```java
   public static ImProto.MyBizNotify parseMyBizNotify(ImProto.Packet p) throws InvalidProtocolBufferException {
       return ImProto.MyBizNotify.parseFrom(p.getBody());
   }
   ```

5. 实现 `BaseHandler`：

   ```java
   public class MyBizHandler extends BaseHandler {
       public MyBizHandler(IMServerFacade facade) { super(facade); }

       @Override
       public int cmd() { return Cmd.MY_BIZ_NOTIFY; }

       @Override
       public void handle(ChannelHandlerContext ctx, ImProto.Packet packet) {
           // 业务处理
       }
   }
   ```

6. 注册到 Dispatcher：

   ```java
   // Spring 环境下 IMServerFacade 已作为 Bean 暴露
   facade.registerHandler(new MyBizHandler(facade));
   ```

## 下一步

- [核心概念：连接与认证](核心概念：连接与认证) — BIND_REQ 首包细节
- [消息能力：单聊与群聊](消息能力：单聊与群聊) — 消息如何在 Pipeline 中流转
- [WebRTC：1:1 通话](WebRTC：1对1通话) — signalType 完整流程
- [WebRTC：群视频通话](WebRTC：群视频通话) — 群信令与 mode 切换

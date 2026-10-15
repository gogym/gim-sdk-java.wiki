# WebRTC：1:1 通话

GIM 内置完整的 1:1 通话信令处理与服务端会话管理，业务方只需实现 `ImSingleCallListener` 即可拿到话单事件。本文说明协议、状态机、超时清理与集群下的忙线判定。

## 1. 模式选择

| 场景 | 建议配置 | 服务端角色 |
|------|---------|-----------|
| 纯 P2P 转发（客户端自行处理超时） | `gim.rtc-call.enabled=false` | 无状态转发 offer/answer/ice/callRequest 等 |
| 服务端会话管理 | `gim.rtc-call.enabled=true`（默认） | 忙线互斥、callId 生成、振铃超时、掉线清理、话单回调 |

**推荐**：生产环境开启会话管理，避免脏通话与端上忙线竞态。

## 2. 协议

**Cmd**：`RTC_SIGNAL = 50`

**Payload**：`RtcSignal{signalType, senderId, receiverId, callId, payload}`，`payload` 为 JSON。

**signalType**（1:1 使用）：

| 值 | 名称 | 方向 | 说明 |
|----|------|------|------|
| 1 | offer | A ↔ B | SDP offer |
| 2 | answer | A ↔ B | SDP answer |
| 3 | iceCandidate | A ↔ B | ICE 候选 |
| 4 | callRequest | caller → callee（经服务端） | 发起呼叫，携带 callType |
| 5 | callAccept | callee → caller | 接听 |
| 6 | callReject | callee → caller | 拒绝 |
| 7 | callCancel | caller → callee 或 服务端 → caller | 主叫取消 / 超时 |
| 8 | callHangup | 任一端 或 服务端 | 挂断 |
| **9** | **callAck** | **服务端 → caller** | **呼叫确认，回填 callId** |
| 100 | mediaState | 客户端 → 服务端 → 对端 | 摄像头/麦克风开关 |

## 3. 状态机

`SingleCallSession` 生命周期：

```
        callRequest (signalType=4)
              │
              ▼
        ┌───────────┐   callReject (6)     ┌────────┐
        │  CALLING  │──────────────────────▶│ ENDED  │
        │  (振铃中) │   callCancel (7)      │        │
        └─────┬─────┘                        └────────┘
              │   callAccept (5)                ▲
              ▼                                 │
        ┌───────────┐                            │
        │ CONNECTING│                             │
        │  建流中   │                             │
        └─────┬─────┘                             │
              │   offer/answer/ice 完成          │
              ▼                                 │
        ┌───────────┐   hangup/cancel/disconnect│
        │  TALKING  │───────────────────────────┘
        └───────────┘
              ▲
              │ 续期任务：TTL 滚动刷新
              │
```

`SingleCallSessionStatus` 枚举 `CALLING / CONNECTING / TALKING / ENDED`，`CallEndReason` 承载结束原因。

## 4. 完整呼叫时序（正常接听）

```
Caller                 Server                    Callee
  │                      │                          │
  │─callRequest(4)───────▶│                          │
  │  callId=""/空         │                          │
  │                      │─ busyCheck(caller)        │
  │                      │─ busyCheck(callee)        │
  │                      │─ idGenerator.gen()        │
  │                      │  callId = "call-001"      │
  │                      │─ 创建 Session(CALLING)     │
  │                      │─ setnx im:rtc:busy:caller │
  │                      │─ setnx im:rtc:busy:callee │
  │                      │─ setex im:rtc:call:callId │
  │◀──callAck(9)──────────│                          │
  │  callId="call-001"    │                          │
  │                      │──callRequest(4)──────────▶│
  │                      │  callId="call-001"        │
  │                      │                          │
  │                      │◀──callAccept(5)──────────│
  │                      │─ Session: CALLING→CONNECTING
  │◀──callAccept(5)──────│                          │
  │                      │                          │
  │──offer(1)───────────▶│──offer(1)───────────────▶│
  │                      │                          │
  │                      │◀──answer(2)──────────────│
  │◀──answer(2)──────────│                          │
  │                      │─ Session: CONNECTING→TALKING
  │                      │─ ImSingleCallListener.onCallConnect()
  │                      │                          │
  │──ice(3)─────────────▶│──ice(3)────────────────▶│
  │                      │                          │
  │  ... 通话中 ...        │                          │
  │                      │                          │
  │                      │◀──callHangup(8)──────────│
  │◀──callHangup(8)──────│                          │
  │                      │─ 清理 busy / call key     │
  │                      │─ ImSingleCallListener.onCallEnd(reason=hangup)
```

## 5. 忙线互斥

`SingleCallSessionManager.isBusy(userId)`：

```
1. 单机 → 查本地 busy map
2. 集群 → redisAdapter.get(im:rtc:busy:{userId})
```

**占位**：`setnx im:rtc:busy:{userId} {callId} EX={session-ttl-seconds}`。若 `setnx` 未实现（返回 false），SDK 降级为 `get + setex`，存在极小竞态窗口，但仍能保证最终一致。

**互斥范围**：
- **1:1 内部**：同一用户只能有一个活跃 1:1 会话
- **与群通话互斥**：`GroupCallSessionManager` 创建房间时会检查 `isUserBusy`；反之 `SingleCallSessionManager` 也检查用户是否已在群通话中

## 6. 呼叫被拦截的分支

| 场景 | 服务端动作 |
|------|-----------|
| caller 已在通话中 | 拒绝 `callRequest`；对 caller 回 `callReject(reason=busy)` |
| callee 已在 1:1 通话中 | 转发给 caller `callReject(reason=busy)`，不打扰 callee |
| callee 已在群通话中 | 同上，`callReject(reason=busy)` |
| callee 完全离线 | `callReject(reason=offline)` |

## 7. 振铃超时

```
callRequest 后启动 ringTimeout 定时任务（duration = ring-timeout-seconds）
   │
   ├─ 期内 callAccept → 取消任务
   ├─ 期内 callReject/cancel → 取消任务
   └─ 到期未接：
       ├─ 清理会话
       ├─ 通知 caller：callCancel(reason=timeout)
       ├─ 通知 callee：callCancel(reason=timeout)
       └─ ImSingleCallListener.onCallEnd(reason=timeout, duration=0)
```

## 8. 掉线清理

用户全部设备离线时，`ConnectionCloseListener.onConnectionClosed(userId)` 触发 `SingleCallSessionManager.onDisconnect(userId)`：

```
if (userId is caller of session) → 向 callee 下发 callHangup(reason=disconnect)
if (userId is callee of session) → 向 caller 下发 callHangup(reason=disconnect)
清理 busy 与 call key
```

**集群下**：若 caller 在 Node1、callee 在 Node2、callee 掉线在 Node2 触发：
1. Node2 判断本节点持有会话（或从 Redis 读取）
2. 通过 `im:cluster:rtc` Pub/Sub 通知 Node1
3. Node1 转发 `callHangup` 给 caller

## 9. callId 由服务端生成

**协议约定**：`callRequest.signalType=4` 时，客户端 `callId` 可为空字符串。SDK 内部：

```
1. ImIdGenerator.generateMsgId() 生成 callId
2. 将 callId 写入 Session 与 Redis
3. 通过 signalType=9 CALL_ACK 单独回传给 caller
4. 转发 callRequest 给 callee 时 payload 已回填 callId
```

**为什么这样做？**
- 保证全局唯一（客户端本地时钟/随机数可能撞车）
- 服务端持有 callId 才能做话单与会话索引
- caller 通过 CALL_ACK 拿到 callId 后，后续所有信令必须携带

## 10. 话单回调（`ImSingleCallListener`）

```java
@Component
class MyCallListener implements ImSingleCallListener {

    public void onCallStart(String callId, String callerId, String calleeId, String callType) {
        // 会话已创建，振铃开始
        log.info("call start: {}", callId);
    }

    public void onCallConnect(String callId, String callerId, String calleeId) {
        // 被叫接听，通话进入 CONNECTING / TALKING
    }

    public void onCallEnd(String callId, String callerId, String calleeId,
                          long durationSeconds, CallEndReason reason) {
        // durationSeconds 从 CONNECT 起算，未接通为 0
        // reason: hangup / reject / cancel / busy / timeout / disconnect
        billing.record(callId, durationSeconds, reason);
    }
}
```

**特点**：SDK 内部对每个 listener 用 try-catch 隔离，业务抛异常不影响信令。

## 11. mediaState（媒体开关）

客户端切换摄像头/麦克风时上报：

```json
{ "signalType": 100, "callId": "call-001", "payload": "{\"camera\":false,\"mic\":true}" }
```

服务端收到后：
- 纯转发模式下：直接透传给对端
- 会话管理开启时：更新 `Session.mediaState`，转发给对端；`onCallEnd` 时可回放

## 12. 集群模式注意事项

- **TTL 续期**：TALKING 状态会话按 `session-ttl-seconds / 4` 周期滚动 `setex` 刷新 `im:rtc:call:{callId}` 与 `im:rtc:busy:{callerId/calleeId}`；通话再长也不会被误清
- **宕机兜底**：节点异常宕机 → Redis key 到 TTL 自动过期 → 忙线自动释放
- **Redis 未配置**：会话退化为本地内存态；节点重启数据丢失（可接受）
- **推荐**：`ImRedisAdapter.setnx` 必须实现（否则忙线判定有微小竞态）

## 13. TURN 凭证（可选）

P2P 打洞失败时客户端需通过 TURN 中转。SDK 提供 `TurnCredentialService`：

```yaml
gim:
  rtc-call:
    enabled: true
    turn:
      enabled: true
      host: turn.example.com
      port: 3478
      secret: your-shared-secret
      ttl: 86400
```

服务端在 `callRequest` 转发时附带 `turnInfo`（HMAC 短期凭证），客户端直接配置到 `RTCPeerConnection.iceServers`。

## 14. 客户端建议

- **主叫方**：未收到 `CALL_ACK(9)` 前不要开始渲染"振铃中"UI
- **被叫方**：`callRequest` 里若 `callId` 已由服务端填，直接用；不要自己生成
- **双方**：所有信令（除 CALL_ACK）都必须携带 `callId`
- **挂断**：无论正常/异常路径都必须发 `callHangup(8)` 或 `callCancel(7)`

## 15. 排障速查

| 现象 | 常见原因 |
|------|---------|
| 呼叫没有振铃就失败 | busy 判定误伤 → 检查上一次通话是否残留 `im:rtc:busy` key（TTL 未到期） |
| 通话正常结束但 onCallEnd 未回调 | 会话在其他节点结束；跨节点 hangup 未通过 Pub/Sub 广播 |
| 长时间通话被误清 | `session-ttl-seconds` 太小或续期任务未运行；检查调度器线程池 |
| Caller 端一直转圈 | 未收到 CALL_ACK → 客户端未处理 signalType=9 |

## 下一步

- [WebRTC：群视频通话](WebRTC：群视频通话) — 群信令与 Mesh/SFU 混合
- [集群部署与 Redis 集成](集群部署与Redis集成) — Redis key 与跨节点转发
- [配置参考：GimProperties](配置参考：GimProperties) — rtc-call 配置项

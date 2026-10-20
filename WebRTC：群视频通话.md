# WebRTC：群视频通话

GIM 内置完整的群通话信令处理、房间生命周期管理与 SFU 接入能力，采用 **Mesh + SFU 混合架构**：小房间走 P2P 直连，大房间自动切 SFU 分发。业务方只需实现 `ImGroupCallListener` 即可拿到群话单事件。本文承接 [WebRTC：1:1 通话](WebRTC：1对1通话)，说明群通话协议、房间/成员状态机、模式选择、超时回收与集群注意事项。

## 1. 模式选择

| 场景 | 建议配置 | 服务端角色 |
|------|---------|-----------|
| 关闭群通话 | `gim.rtc-group-call.enabled=false` | 群媒体信令（1~8）仍由 `RtcGroupHandler` 扇出转发，无房间管理 |
| 小房间 P2P（Mesh） | `mode=mesh` 或 `auto` 且人数 ≤ `mesh-max-members` | 房间/成员状态机、邀请分发、成员变更广播、掉线清理 |
| 大房间 SFU | `mode=sfu` 或 `auto` 且人数 > `mesh-max-members` | 在 Mesh 能力之上，通过 `SfuAdapter` 创建媒体房间、签发接入 token |

**推荐**：`mode=auto` + `sfu-provider=livekit`，SDK 按实际人数自动切换，兼顾低延迟与可扩展性。

## 2. 架构总览

```
                      客户端（每个成员）
        Mesh：成员两两 P2P 直连（offer/answer/ICE 走服务端扇出）
        SFU ：成员统一连 LiveKit，服务端仅负责信令与 token
                            │
              cmd=51 RTC_GROUP（ImProto.RtcGroup）
                            │
        ┌───────────────────▼───────────────────┐
        │ RtcGroupHandler（cmd=51 入口）          │
        │  signalType∈{20~27,100} → GroupCallService
        │  signalType∈{1~8}(媒体) → 扇出转发群成员 │
        └───────────────────┬───────────────────┘
                            │
        ┌───────────────────▼───────────────────┐
        │ GroupCallService（生命周期信令处理）     │
        │  创建/加入/拒绝/离开/结束/媒体开关        │
        └───────────────────┬───────────────────┘
                            │
        ┌───────────────────▼───────────────────┐
        │ GroupCallSessionManager（房间状态机）    │
        │  rooms: roomId→GroupCallRoom           │
        │  userRoomMap: userId→roomId（占用/互斥）│
        │  邀请超时 / 空房回收 / 掉线清理          │
        └──────┬─────────────────────┬──────────┘
               │                     │
        SfuAdapter SPI        ImGroupCallListener SPI
        （LiveKit 参考实现）    （群话单/统计）
```

**关键分工**：
- `RtcGroupHandler` 是 cmd=51 的唯一注册 Handler，用 `GroupSignalType.fromCode()` 判断信令归属：生命周期信令委派 `GroupCallService`，媒体信令（offer/answer/ICE）走扇出转发。
- `GroupCallService` 负责协议解析与信令编排，是 `GroupCallListener` 的实现，把房间内部事件转化为对客户端的成员变更广播。
- `GroupCallSessionManager` 是纯状态机，线程安全，管理房间与成员状态、超时任务、占用互斥。

## 3. 协议

**Cmd**：`RTC_GROUP = 51`

**Payload**：`ImProto.RtcGroup{signalType, senderId, groupId, payload, callId, roomId, mode}`，`payload` 为 JSON。

| 字段 | 说明 |
|------|------|
| `signalType` | 信令类型，见下表 |
| `groupId` | 目标群组 ID（发起时必填） |
| `callId` | 通话唯一 ID（客户端可空，服务端生成） |
| `roomId` | 房间唯一 ID（服务端建房时生成并回填，成员后续信令据此定位房间） |
| `mode` | 房间实际媒体模式：`0=Mesh` / `1=SFU`，服务端在 `roomState` 下发时回填 |

**signalType**（群通话使用 `GroupSignalType`，20~27 + mediaState=100）：

| 值 | 名称 | 方向 | 说明 |
|----|------|------|------|
| 20 | groupCallRequest | 成员 → 服务端 | 发起群通话，`payload` 携带 `callType`、受邀成员 |
| **21** | **groupCallInvite** | **服务端 → 受邀成员** | **下发邀请（振铃）** |
| 22 | groupCallJoin | 成员 → 服务端 | 接受邀请并加入房间 |
| 23 | groupCallReject | 成员 → 服务端 | 拒绝邀请 |
| 24 | groupCallLeave | 成员 → 服务端 | 主动退出通话 |
| 25 | groupCallEnd | 发起人 → 服务端 | 结束全员通话 |
| **26** | **participantNotify** | **服务端 → 成员** | **成员变更/通话状态广播（join/reject/leave/ended/full/busy/media）** |
| **27** | **roomState** | **服务端 → 发起人/加入者** | **房间快照（含成员列表、mode、SFU token 或 TURN 凭证）** |
| 100 | mediaState | 成员 → 服务端 → 其他成员 | 摄像头/麦克风开关，聚合后广播 |

> 媒体信令（offer=1 / answer=2 / iceCandidate=3）在 Mesh 模式下复用同一 `RtcGroup`，由 `RtcGroupHandler` 扇出转发给群内其他成员；SFU 模式下媒体走 SFU 通道，不经此信令。

## 4. 房间状态机

`GroupCallRoomStatus`：

```
   groupCallRequest(20) 创建
            │
            ▼
      ┌──────────┐   首位非发起人 join(22)   ┌──────────┐
      │  RINGING │──────────────────────────▶│ TALKING  │
      │  (振铃中) │                            │ (通话中) │
      └────┬─────┘                            └────┬─────┘
           │ invite-timeout 到期 / 全员拒绝          │ 发起人 end(25) / 仅剩一人 / 空房回收
           ▼                                        ▼
      ┌─────────────────────────────────────────────────┐
      │                      ENDED                       │
      └─────────────────────────────────────────────────┘
```

- **CREATED → RINGING**：`createRoom` 内部立即置为 `RINGING`，发起人以 `JOINED` 状态入房，受邀成员以 `INVITED` 登记，并排定邀请超时任务。
- **RINGING → TALKING**：第一名非发起人 `joinRoom` 时触发，记录 `talkTime`（话单时长起点）。
- **→ ENDED**：发起人 `endRoom`、邀请超时、全员拒绝、仅剩一人、空房回收等路径最终都会 `endRoom`，定格 `endTime` 与时长。

## 5. 成员状态机

`GroupCallMemberStatus`：

```
  INVITED ──join(22)──▶ JOINED ──leave(24)/掉线──▶ LEFT
     │
     └──reject(23)──▶ REJECTED
```

- 发起人创建房间时直接为 `JOINED`。
- `joinRoom` 幂等：重复加入仅刷新 `channel`，不重复触发业务 `onMemberJoin`。
- `REJECTED` / `LEFT` 状态的成员再 `join` 会被拒绝（返回 null）。

## 6. 完整呼叫时序（正常多人加入）

```
Initiator              Server                    Callee-B
   │                      │                          │
   │─groupCallRequest(20)─▶│                          │
   │  {callType,invitees}  │                          │
   │                       │─ isUserBusy(initiator)    │
   │                       │─ selectMode(count)        │
   │                       │─ createRoom → RINGING     │
   │                       │  roomId=uuid,callId=uuid  │
   │                       │─ [SFU] createRoom         │
   │                       │─ ImGroupCallListener.onCallStart()
   │◀──roomState(27)───────│  成员快照 + mode + 凭证    │
   │                       │──groupCallInvite(21)─────▶│
   │                       │                          │
   │                       │◀──groupCallJoin(22)──────│
   │                       │─ joinRoom: INVITED→JOINED │
   │                       │─ RINGING→TALKING         │
   │                       │─ [SFU] issueToken(B)     │
   │◀──participantNotify(26)│  action=join             │
   │                       │──roomState(27)──────────▶│  B 的房间快照+凭证
   │                       │◀─participantNotify(26)───│  (广播给其他成员)
   │  ImGroupCallListener.onMemberJoin(B)             │
   │                      │                          │
   │  ... 通话中，媒体信令(1~8 走 Mesh / SFU 通道) ...   │
   │                      │                          │
   │─groupCallEnd(25)─────▶│  仅发起人可结束            │
   │                       │─ endRoom → ENDED         │
   │                       │─ [SFU] destroyRoom       │
   │                       │─ ImGroupCallListener.onCallEnd(reason=ended)
   │                       │──participantNotify(26,action=ended)──▶ 全员
```

## 7. roomId 与 callId 生成

**协议约定**：`groupCallRequest` 时客户端 `callId`、`roomId` 均可空。SDK 内部：

```
1. roomId = UUID.randomUUID()          // 房间定位主键
2. callId = 客户端非空则沿用，否则 UUID  // 话单/统计索引
3. createRoom 时建立 userId→roomId 映射  // 占用判定 + 掉线定位
4. roomState(27) 回传发起人 roomId / callId / mode / 成员快照
```

**房间定位兜底**：`resolveRoom(signal, userId)` 优先按 `roomId` 查房间；`roomId` 为空时回退按 `userRoomMap` 查用户当前占用房间。这覆盖了"发起人在 `roomState` 到达前即取消/退出"的竞态，避免占用残留导致后续被误判忙线。

## 8. 人数上限（三重防护）

`max-members`（默认 20）为硬上限，SDK 在三处校验：

1. **创建时截断**：`inviteeIds.size() + 1 > maxMembers` 时，仅邀请前 `maxMembers - 1` 人，超出部分忽略并告警。
2. **加入时拒绝**：`GroupCallService.handleJoin` 在 `joinedMemberIds.size() >= maxMembers` 时拒绝，回 `participantNotify(action=full)`。
3. **管理器二次校验**：`joinRoom` 在锁内再次校验已加入人数，防并发超限。

## 9. 忙线互斥

`GroupCallSessionManager.isUserBusy(userId)`：

```
1. userRoomMap.containsKey(userId)                 // 已在某群通话中
2. singleCallSessions.isInCall(userId)             // 已在 1:1 通话中
```

**互斥范围**：
- **一个用户同时只能在一个通话中**（1:1 或群，二者互斥）。
- **不同群房间可并存**：用户 A 在群 1 通话、用户 B 在群 2 通话互不影响。
- **同群单实例**：`getRoomByGroup(groupId)` 保证同一群组同时只有一个进行中的通话房间，重复发起返回 `participantNotify(busy, "group call in progress")`。

发起人对自身忙线、群已有通话、无可邀请成员这三类拦截，都会以 `participantNotify(action=busy)` 告知，不产生空房间。

## 10. 模式选择规则

`selectMode(memberCount)`（`memberCount = 受邀数 + 1`）：

```
mode=sfu   → sfuAdapter != null ? SFU : (告警并回退 MESH)
mode=mesh  → MESH
mode=auto  → memberCount > mesh-max-members ?
                 (sfuAdapter != null ? SFU : (告警仍用 MESH))
                 : MESH
```

- `mode=auto` 是默认值，按邀请后总人数动态决定。
- 未配置 `SfuAdapter`（`sfu-provider=none`）时，即使 `mode=sfu` 也回退 Mesh，保证通话可用。

## 11. 超时与回收

| 机制 | 触发条件 | 行为 |
|------|---------|------|
| **邀请超时** | `RINGING` 房间超过 `invite-timeout-seconds`（默认 60）仍无人加入 | `endRoom` → `onInviteTimeout` → 广播 `ended`，`ImGroupCallListener.onCallEnd(reason=timeout, duration=0)` |
| **全员拒绝** | `RINGING` 房间所有受邀成员均已明确拒绝（无人加入） | 自动 `endRoom` 并广播 `ended`，无需等待邀请超时 |
| **仅剩一人** | `TALKING` 房间成员退出/掉线后仅剩一人 | 自动 `endRoom` 并广播 `ended`，避免最后一人停留在通话页 |
| **空房回收** | 全员离开后延迟 `empty-room-ttl-seconds`（默认 30）仍无 `JOINED` 成员 | 移除房间 → `onRoomRecycled`，`reason=empty` |

**幂等重连**：空房 TTL 期间成员重新 `join` 会取消回收任务（`scheduleEmptyRoomCleanup` 前置 `cancelEmptyRoomCleanup`），房间得以复用。

## 12. 掉线清理

用户全部设备离线时，`ConnectionCloseListener.onConnectionClosed(userId)` 触发 `GroupCallSessionManager.onDisconnect(userId)`：

```
1. userRoomMap.remove(userId) → 定位 roomId
2. 房间中该成员 JOINED → 置 LEFT，清 channel
3. scheduleEmptyRoomCleanup(room)   // 若走空则延迟回收
4. 锁外触发 GroupCallListener.onMemberDisconnected(room, member)
   → GroupCallService 广播 participantNotify(action=leave)
```

掉线清理等价于"被动 leave"，其余在通话成员会收到该成员的离开通知。

## 13. 话单回调（`ImGroupCallListener`）

```java
@Component
class MyGroupCallListener implements ImGroupCallListener {

    public void onCallStart(String callId, String groupId, String roomId,
                            String initiatorId, String callType, GroupCallMode mode) {
        // 房间已创建，振铃开始
    }

    public void onMemberJoin(String callId, String roomId, String userId) {
        // 成员加入（幂等重连不重复触发）
    }

    public void onMemberLeave(String callId, String roomId, String userId, String reason) {
        // 成员离开：reason = leave / disconnect
    }

    public void onCallEnd(String callId, String groupId, String roomId, String initiatorId,
                          String callType, GroupCallMode mode,
                          long durationSeconds, String endReason) {
        // durationSeconds 从首位成员加入起算，无人加入为 0
        // endReason: ended=发起人结束 / timeout=邀请超时 / empty=空房回收
        groupBilling.record(callId, durationSeconds, endReason);
    }
}
```

**特点**：全部为 `default` 空实现，按需覆盖；SDK 对每个 listener 用 try-catch 隔离，业务抛异常不影响信令。

## 14. mediaState（摄像头 / 麦克风开关）

成员切换摄像头/麦克风时上报：

```json
{ "signalType": 100, "roomId": "...", "payload": "{\"camera\":false,\"mic\":true}" }
```

服务端 `handleMediaState`：
1. 定位房间，校验成员在房
2. 更新该成员的媒体状态
3. 复用 `participantNotify(26, action=media)` 广播给其他 `JOINED` 成员

与 1:1（`mediaState` 纯转发给对端）不同，群场景由服务端**聚合后广播**，客户端据此渲染每个成员的摄像头/麦克风图标。

## 15. SfuAdapter SPI 与 LiveKit 参考实现

SDK 通过 `SfuAdapter` 与外部 SFU 交互，内置 `LiveKitSfuAdapter` 参考实现（仅依赖 Gson + JDK HttpClient，无额外第三方库）：

```java
public interface SfuAdapter {
    void createRoom(String roomId);          // 建房（幂等）
    void destroyRoom(String roomId);         // 销毁房间
    SfuToken issueToken(String roomId, String userId); // 签发接入凭证
}
```

`LiveKitSfuAdapter`：
- **房间管理**：调用 LiveKit Server API（Twirp `/twirp/livekit.RoomService/CreateRoom`、`/DeleteRoom`），服务端 token 携带 `roomCreate/roomDelete/roomList` 权限。
- **接入凭证**：签发 LiveKit JWT access token（HS256），含 `roomJoin/canPublish/canSubscribe`，返回 `SfuToken{token, wsUrl}`。

**接入流程**：SFU 模式下，`groupCallRequest` 建房后调 `createRoom`（失败不阻断信令，LiveKit 首次入会也会自动建房）；成员 `joinRoom` 时 `roomState(27)` 携带 `issueToken` 结果，客户端用 `token + wsUrl` 直连 LiveKit。对接其他 SFU（Jitsi / mediasoup）只需实现 `SfuAdapter`。

## 16. Mesh 模式媒体转发

Mesh 模式下成员两两 P2P，offer/answer/ICE（signalType 1~3）通过 `RtcGroup` 上行：
1. `RtcGroupHandler` 判断 `signalType` 不属于 `GroupSignalType`（即媒体信令）
2. 通过 `groupMemberProvider.getGroupMemberUserIds(groupId)` 拿成员列表
3. 将 `RtcGroup` 转为 `RtcSignal`（设置 receiverId），逐一 `routeToUser` 扇出
4. **离线丢弃**：媒体信令强时效，离线成员不触发离线回调，避免过期 offer/ICE 污染客户端状态

## 17. 配置项

```yaml
gim:
  rtc-group-call:
    enabled: true
    mode: auto                # auto / mesh / sfu
    mesh-max-members: 8       # 超过切 SFU
    max-members: 20           # 硬上限
    invite-timeout-seconds: 60
    empty-room-ttl-seconds: 30
    sfu-provider: livekit     # none / livekit
    sfu-host: http://127.0.0.1:7880
    sfu-api-key: devkey
    sfu-api-secret: secret
    sfu-ws-url: wss://sfu.example.com:7880
    sfu-token-ttl-seconds: 3600
```

完整字段说明见 [配置参考：GimProperties](配置参考：GimProperties)。

## 18. 集群注意事项

- **房间状态内存态**：`GroupCallSessionManager` 的房间与成员状态保存在节点本地 `ConcurrentHashMap`；跨节点路由依赖 [集群部署与 Redis 集成](集群部署与Redis集成) 的 `im:route` 与 Pub/Sub。
- **成员跨节点**：邀请/成员变更广播通过 `IMServerFacade` 路由，`routeToUser` 会经 Redis 定位目标节点并跨节点投递。
- **节点宕机**：该节点上的房间状态丢失（客户端重连后可重新发起）；1:1 与群通话的忙线判定依赖内存 map，属可接受的最终一致。
- **SFU 无状态**：LiveKit 房间独立于 IM 节点，IM 节点重启不影响已在 SFU 上进行的媒体流。

## 19. 客户端建议

- **发起人**：收到 `roomState(27)` 后再渲染会议 UI，从中读取 `roomId`、`mode`、成员快照、SFU `token`/TURN 凭证。
- **被邀请者**：收到 `groupCallInvite(21)` 振铃；接听发 `groupCallJoin(22)`（带 `roomId`），拒绝发 `groupCallReject(23)`。
- **所有成员**：后续信令（join/leave/end/mediaState）都应携带 `roomId`；Mesh 模式的 offer/answer/ICE 以 `RtcGroup`（`groupId`）扇出。
- **结束**：仅发起人可发 `groupCallEnd(25)`；普通成员退出用 `groupCallLeave(24)`。
- **成员变更**：以 `participantNotify(26)` 的 `action` 字段驱动 UI（join/reject/leave/ended/full/busy/media）。

参考完整装配与信令构造：[example/GroupCallExample.java](https://github.com/gogym/gim-sdk-java/blob/master/example/src/main/java/com/example/im/GroupCallExample.java)。

## 20. 排障速查

| 现象 | 常见原因 |
|------|---------|
| 发起群通话立即收到 busy | 发起人已在 1:1 或他群通话中；或该群已有进行中的房间 |
| 受邀者收不到邀请 | 受邀者离线（走离线回调，业务需自行推送）；或受邀名单被 `max-members` 截断 |
| 加入后无媒体（SFU） | `sfu-provider=none` 或 LiveKit 地址不通；检查 `createRoom`/`issueToken` 日志 |
| 房间迟迟不结束 | `RINGING` 房间等邀请超时（默认 60s）；`TALKING` 需发起人 `end` 或触发仅剩一人/空房回收 |
| 成员退出后 UI 不更新 | 未处理 `participantNotify(action=leave)`；确认客户端订阅了 26 号广播 |
| 摄像头/麦克风图标不同步 | 未上报 `mediaState(100)` 或未处理 `action=media` 广播 |

## 下一步

- [WebRTC：1:1 通话](WebRTC：1对1通话) — 单人通话信令与状态机
- [核心概念：SPI扩展点](核心概念：SPI扩展点) — `ImGroupMemberProvider` / `ImGroupCallListener`
- [集群部署与 Redis 集成](集群部署与Redis集成) — 跨节点信令投递
- [配置参考：GimProperties](配置参考：GimProperties) — `rtc-group-call.*` 全量字段

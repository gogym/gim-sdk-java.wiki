# WebRTC: 1:1 Call

GIM ships complete 1:1 call signaling and server-side session management; implementing `ImSingleCallListener` is all it takes to receive call-record events. This document covers the protocol, state machine, timeout cleanup and busy-line decisions under cluster mode.

## 1. Mode Selection

| Scenario | Suggested config | Server role |
|----------|------------------|-------------|
| Pure P2P relay (clients handle timeouts) | `gim.rtc-call.enabled=false` | stateless forwarding of offer/answer/ice/callRequest etc. |
| Server session management | `gim.rtc-call.enabled=true` (default) | busy-line exclusion, callId generation, ringing timeout, disconnect cleanup, call-record callbacks |

**Recommended**: enable session management in production to avoid zombie calls and client-side busy-line races.

## 2. Protocol

**Cmd**: `RTC_SIGNAL = 50`

**Payload**: `RtcSignal{signalType, senderId, receiverId, callId, payload}`, where `payload` is JSON.

**signalType** (used by 1:1):

| Value | Name | Direction | Description |
|-------|------|-----------|-------------|
| 1 | offer | A ↔ B | SDP offer |
| 2 | answer | A ↔ B | SDP answer |
| 3 | iceCandidate | A ↔ B | ICE candidate |
| 4 | callRequest | caller → callee (via server) | start a call, carries callType |
| 5 | callAccept | callee → caller | answer |
| 6 | callReject | callee → caller | reject |
| 7 | callCancel | caller → callee or server → caller | caller cancels / timeout |
| 8 | callHangup | either side or server | hang up |
| **9** | **callAck** | **server → caller** | **call acknowledgement, fills in callId** |
| 100 | mediaState | client → server → peer | camera/microphone toggle |

## 3. State Machine

`SingleCallSession` lifecycle:

```
        callRequest (signalType=4)
              │
              ▼
        ┌───────────┐   callReject (6)     ┌────────┐
        │  CALLING  │──────────────────────▶│ ENDED  │
        │ (ringing) │   callCancel (7)      │        │
        └─────┬─────┘                        └────────┘
              │   callAccept (5)                ▲
              ▼                                 │
        ┌───────────┐                            │
        │ CONNECTING│                             │
        │negotiating│                             │
        └─────┬─────┘                             │
              │   offer/answer/ice done           │
              ▼                                 │
        ┌───────────┐   hangup/cancel/disconnect│
        │  TALKING  │───────────────────────────┘
        └───────────┘
              ▲
              │ renewal task: rolling TTL refresh
              │
```

The `SingleCallSessionStatus` enum has `CALLING / CONNECTING / TALKING / ENDED`; `CallEndReason` carries the end cause.

## 4. Full Call Sequence (normal answer)

```
Caller                 Server                    Callee
  │                      │                          │
  │─callRequest(4)───────▶│                          │
  │  callId=""/empty      │                          │
  │                      │─ busyCheck(caller)        │
  │                      │─ busyCheck(callee)        │
  │                      │─ idGenerator.gen()        │
  │                      │  callId = "call-001"      │
  │                      │─ create Session(CALLING)  │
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
  │  ... in call ...      │                          │
  │                      │                          │
  │                      │◀──callHangup(8)──────────│
  │◀──callHangup(8)──────│                          │
  │                      │─ clean busy / call keys   │
  │                      │─ ImSingleCallListener.onCallEnd(reason=hangup)
```

## 5. Busy-Line Exclusion

`SingleCallSessionManager.isBusy(userId)`:

```
1. standalone → check the local busy map
2. cluster → redisAdapter.get(im:rtc:busy:{userId})
```

**Occupation**: `setnx im:rtc:busy:{userId} {callId} EX={session-ttl-seconds}`. If `setnx` isn't implemented (returns false), the SDK degrades to `get + setex` — a tiny race window remains, but eventual consistency still holds.

**Exclusion scope**:
- **Within 1:1**: a user can have only one active 1:1 session
- **Mutual exclusion with group calls**: `GroupCallSessionManager` checks `isUserBusy` when creating a room; symmetrically, `SingleCallSessionManager` also checks whether the user is already in a group call

## 6. Intercepted Call Branches

| Scenario | Server action |
|----------|---------------|
| caller already in a call | reject `callRequest`; reply `callReject(reason=busy)` to the caller |
| callee already in a 1:1 call | forward `callReject(reason=busy)` to the caller, leave the callee undisturbed |
| callee already in a group call | same, `callReject(reason=busy)` |
| callee fully offline | `callReject(reason=offline)` |

## 7. Ringing Timeout

```
After callRequest a ringTimeout scheduled task starts (duration = ring-timeout-seconds)
   │
   ├─ callAccept within the window → cancel the task
   ├─ callReject/cancel within the window → cancel the task
   └─ expired unanswered:
       ├─ clean up the session
       ├─ notify caller: callCancel(reason=timeout)
       ├─ notify callee: callCancel(reason=timeout)
       └─ ImSingleCallListener.onCallEnd(reason=timeout, duration=0)
```

## 8. Disconnect Cleanup

When all devices of a user go offline, `ConnectionCloseListener.onConnectionClosed(userId)` triggers `SingleCallSessionManager.onDisconnect(userId)`:

```
if (userId is caller of session) → send callHangup(reason=disconnect) to the callee
if (userId is callee of session) → send callHangup(reason=disconnect) to the caller
clean up the busy and call keys
```

**Under cluster**: if the caller is on Node1, the callee on Node2, and the callee's disconnect fires on Node2:
1. Node2 checks whether this node holds the session (or reads it from Redis)
2. notifies Node1 via the `im:cluster:rtc` Pub/Sub channel
3. Node1 forwards `callHangup` to the caller

## 9. Server-Generated callId

**Protocol convention**: with `callRequest.signalType=4`, the client's `callId` may be an empty string. Internally the SDK:

```
1. ImIdGenerator.generateMsgId() generates the callId
2. writes the callId into the Session and Redis
3. returns it to the caller separately via signalType=9 CALL_ACK
4. the payload forwarded to the callee already carries the filled-in callId
```

**Why?**
- guarantees global uniqueness (client clocks/random numbers can collide)
- the server must own the callId to index sessions and call records
- once the caller receives the callId via CALL_ACK, all subsequent signaling must carry it

## 10. Call Records (`ImSingleCallListener`)

```java
@Component
class MyCallListener implements ImSingleCallListener {

    public void onCallStart(String callId, String callerId, String calleeId, String callType) {
        // session created, ringing started
        log.info("call start: {}", callId);
    }

    public void onCallConnect(String callId, String callerId, String calleeId) {
        // callee answered, the call enters CONNECTING / TALKING
    }

    public void onCallEnd(String callId, String callerId, String calleeId,
                          long durationSeconds, CallEndReason reason) {
        // durationSeconds counts from CONNECT, 0 if never connected
        // reason: hangup / reject / cancel / busy / timeout / disconnect
        billing.record(callId, durationSeconds, reason);
    }
}
```

**Note**: the SDK wraps each listener call in try-catch — business exceptions never break signaling.

## 11. mediaState (Media Toggles)

Clients report when toggling camera/microphone:

```json
{ "signalType": 100, "callId": "call-001", "payload": "{\"camera\":false,\"mic\":true}" }
```

On receipt the server:
- pure relay mode: passes it straight through to the peer
- with session management: updates `Session.mediaState` and forwards to the peer; replayable at `onCallEnd`

## 12. Cluster Mode Notes

- **TTL renewal**: TALKING sessions roll `setex` every `session-ttl-seconds / 4`, refreshing `im:rtc:call:{callId}` and `im:rtc:busy:{callerId/calleeId}`; no call is ever reclaimed early however long it runs
- **Crash fallback**: node dies abnormally → Redis keys expire at TTL → busy lines release automatically
- **Redis not configured**: sessions degrade to local memory state; a node restart loses data (acceptable)
- **Recommended**: `ImRedisAdapter.setnx` must be implemented (otherwise busy-line decisions carry a tiny race)

## 13. TURN Credentials (Optional)

When P2P hole punching fails, clients relay through TURN. The SDK provides `TurnCredentialService`:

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

The server attaches `turnInfo` (short-lived HMAC credentials) when forwarding `callRequest`; clients feed it directly into `RTCPeerConnection.iceServers`.

## 14. Client Recommendations

- **Caller**: don't render the "ringing" UI before receiving `CALL_ACK(9)`
- **Callee**: if `callRequest` already carries a server-filled `callId`, use it; never generate your own
- **Both sides**: every signaling message (except CALL_ACK) must carry `callId`
- **Hang-up**: always send `callHangup(8)` or `callCancel(7)` on both normal and abnormal paths

## 15. Troubleshooting Cheat Sheet

| Symptom | Common causes |
|---------|---------------|
| Call fails before ringing | busy check false positive → a leftover `im:rtc:busy` key from the previous call (TTL not expired yet) |
| Call ended normally but no onCallEnd | the session ended on another node; the cross-node hangup wasn't broadcast via Pub/Sub |
| Long calls reclaimed by mistake | `session-ttl-seconds` too small or the renewal task not running; check the scheduler pool |
| Caller spinner never stops | CALL_ACK missing → the client doesn't handle signalType=9 |

## Next Steps

- [WebRTC: Group Video Call](WebRTC-Group-Video-Call.md) — group signaling and the Mesh/SFU hybrid
- [Cluster Deployment & Redis Integration](Cluster-Deployment-and-Redis.md) — Redis keys and cross-node forwarding
- [Configuration Reference: GimProperties](Configuration-Reference-GimProperties.md) — rtc-call settings

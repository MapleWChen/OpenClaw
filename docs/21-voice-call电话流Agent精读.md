---
title: voice-call 电话流 Agent 精读
summary: Voice Call 扩展模块精读：CallManager 状态机、Twilio/Telnyx/Plivo 三层 Provider 抽象、TwiML 策略决策、Webhook 安全、Tunnel/Tailscale 暴露
status: 有效
type: 报告
updated: 2026-08-29
---

# voice-call 电话流 Agent 精读

## 概览

`extensions/voice-call/` 是 OpenClaw 的电话语音交互扩展，支持通过传统电话网络（PSTN）与 Agent 对话。核心文件约 80+、1.2 万行 TypeScript，实现了一套完整的 inbound/outbound 电话流管理。

### 文件规模

| 目录/文件 | 行数 | 职责 |
|-----------|------|------|
| `src/providers/` | ~3,500 | Provider 抽象层 + Twilio/Telnyx/Plivo 实现 |
| `src/manager/` | ~2,000 | CallManager 状态机与生命周期 |
| `src/types.ts` | ~800 | 核心类型定义（CallRecord、EndReason、WebhookContext） |
| `src/config.ts` | ~400 | 配置解析（outbound、TTS、STT、maxConcurrentCalls） |
| `src/webhook-security.ts` | ~300 | Webhook HMAC/Signature 验证 |
| `src/twiml-policy.ts` | ~100 | TwiML 响应决策策略 |

## CallManager 状态机

### 核心数据结构

`CallManagerContext` 是 CallManager 的运行时状态容器，分为三层：

```typescript
// 1. 运行时状态（跨调用持久化）
type CallManagerRuntimeState = {
  activeCalls: Map<CallId, CallRecord>;      // 当前活跃通话
  providerCallIdMap: Map<string, CallId>;    // providerCallId → callId 映射
  processedEventIds: Set<string>;            // 已处理事件去重
  rejectedProviderCallIds: Map<string, symbol>; // 拒绝的 hangup 去重
};

// 2. 运行时依赖（启动时注入）
type CallManagerRuntimeDeps = {
  provider: VoiceCallProvider | null;
  config: VoiceCallConfig;
  coreSession?: VoiceCallCoreSessionConfig;
  storePath: string;
  webhookUrl: string | null;
};

// 3. 瞬态状态（单次通话生命周期）
type CallManagerTransientState = {
  activeTurnCalls: Set<CallId>;
  endCallOperations: Map<CallId, Promise<CallEndResult>>;
  transcriptWaiters: Map<CallId, TranscriptWaiter>;
  maxDurationTimers: Map<CallId, NodeJS.Timeout>;
  initialMessageInFlight: Set<CallId>;
};
```

### 通话生命周期五阶段

基于 `src/manager/outbound.ts` 和 `src/manager/lifecycle.ts`：

```
initiateCall()
  ├─ 验证（fromNumber、webhookUrl、maxConcurrentCalls）
  ├─ 创建 CallRecord（state: "initiated"）
  ├─ provider.initiateCall() → 发起外呼
  ├─ 等待 webhook 回调（answer/ringing）
  ├─ transitionState("connected") → 通话接通
  ├─ 可选：发送初始 TTS 消息（playTts）
  ├─ 进入 conversation loop
  │   ├─ 接收 DTMF/语音输入
  │   ├─ 转文本（STT）
  │   ├─ Agent 推理
  │   ├─ 转语音（TTS）
  │   └─ playTts() 播放
  ├─ endCall() / hangupCall()
  └─ finalizeCall()
      ├─ transitionState(endReason)
      ├─ persistCallRecord()
      ├─ clearMaxDurationTimer()
      └─ ctx.activeCalls.delete()
```

### 关键设计

**providerCallId 映射**：`providerCallIdMap` 维护 provider 返回的 call ID（如 Twilio CallSid）与内部 callId 的双向映射。`finalizeCall()` 中 `removeProviderCallMapping()` 只在映射仍指向当前 call 时才删除，避免并发场景下的误删。

**Transcript Waiter**：`transcriptWaiters` 用于异步等待通话转写完成。通话结束时 `rejectTranscriptWaiter()` 统一拒绝所有等待者。

## TwiML 策略决策器

`src/providers/twilio/twiml-policy.ts` 实现了 Twilio webhook 的 TwiML 决策逻辑。

### 决策输入

```typescript
type TwimlPolicyInput = {
  callStatus: string | null;
  direction: string | null;      // inbound / outbound-api / outbound-...
  isStatusCallback: boolean;
  callSid?: string;
  callIdFromQuery?: string;
  hasStoredTwiml: boolean;
  isNotifyCall: boolean;
  hasActiveStreams: boolean;
  canStream: boolean;
};
```

### 决策输出

```typescript
type TwimlDecision =
  | { kind: "empty" | "pause" | "queue"; consumeStoredTwimlCallId?: string; activateStreamCallSid?: string }
  | { kind: "stored"; consumeStoredTwimlCallId: string; activateStreamCallSid?: string }
  | { kind: "stream"; consumeStoredTwimlCallId?: string; activateStreamCallSid?: string };
```

### 决策逻辑（精读）

```typescript
export function decideTwimlResponse(input: TwimlPolicyInput): TwimlDecision {
  // 1. 非 status callback + 有 callIdFromQuery
  if (input.callIdFromQuery && !input.isStatusCallback) {
    if (input.hasStoredTwiml) return { kind: "stored", consumeStoredTwimlCallId: input.callIdFromQuery };
    if (input.isNotifyCall) return { kind: "empty" };
    
    // outbound 方向
    if (isOutboundDirection(input.direction)) {
      return input.canStream ? { kind: "stream" } : { kind: "pause" };
    }
  }

  // 2. status callback 直接返回空
  if (input.isStatusCallback) return { kind: "empty" };

  // 3. inbound 方向
  if (input.direction === "inbound") {
    if (input.hasActiveStreams) return { kind: "queue" };  // 已有活跃流则排队
    if (input.canStream && input.callSid) return { kind: "stream", activateStreamCallSid: input.callSid };
    return { kind: "pause" };
  }

  // 4. 其他状态（非 in-progress）返回空
  if (input.callStatus !== "in-progress") return { kind: "empty" };

  // 5. 默认：可流则流，否则暂停
  return input.canStream ? { kind: "stream" } : { kind: "pause" };
}
```

**关键语义**：
- `kind: "stored"`：消费预存的 TwiML（一次性指令，如初始问候）
- `kind: "stream"`：启用媒体流（实时双向音频）
- `kind: "queue"`：已有活跃流时排队等待
- `kind: "pause"`：暂停流，返回 `<Pause>` TwiML
- `kind: "empty"`：返回空响应（用于 status callback）

## Provider 抽象层

### 接口定义

`src/providers/base.ts` 定义了 `VoiceCallProvider` 接口：

```typescript
export interface VoiceCallProvider {
  readonly name: ProviderName;
  setPublicUrl?(url: string): void;
  verifyWebhook(ctx: WebhookContext): WebhookVerificationResult;
  parseWebhookEvent(ctx: WebhookContext, options?: WebhookParseOptions): ProviderWebhookParseResult;
  consumeInitialTwiML?(ctx: WebhookContext): string | null;
  initiateCall(input: InitiateCallInput): Promise<InitiateCallResult>;
  answerCall?(input: AnswerCallInput): Promise<void>;
  hangupCall(input: HangupCallInput): Promise<void>;
  playTts(input: PlayTtsInput): Promise<void>;
  sendDtmf(input: SendDtmfInput): Promise<void>;
  startListening(input: StartListeningInput): Promise<void>;
  stopListening(input: StopListeningInput): Promise<void>;
  getCallStatus(input: GetCallStatusInput): Promise<GetCallStatusResult>;
}
```

### 三层实现

| Provider | 文件 | 状态 |
|----------|------|------|
| Twilio | `providers/twilio.ts` (882 行) | 完整实现，含 TwiML policy、webhook security、media stream |
| Telnyx | `providers/telnyx.ts` (~400 行) | 实现，基于 Telnyx API |
| Plivo | `providers/plivo.ts` (~300 行) | 实现，基于 Plivo API |
| Mock | `providers/mock.ts` (~200 行) | 测试用，模拟完整生命周期 |

## TwilioProvider 实现精读

### 核心字段

```typescript
export class TwilioProvider implements VoiceCallProvider {
  readonly name = "twilio" as const;
  
  private readonly accountSid: string;
  private readonly authToken: string;
  private readonly baseUrl: string;
  private readonly callWebhookUrls = new Map<string, string>();
  private readonly options: TwilioProviderOptions;
  
  private currentPublicUrl: string | null = null;  // Tunnel 暴露的 URL
  private ttsProvider: TelephonyTtsProvider | null = null;
  private mediaStreamHandler: MediaStreamHandler | null = null;
  private playbackMarkSequence = 0;
  private callStreamMap = new Map<string, string>();  // callSid → streamSid
}
```

### Webhook 去重

```typescript
function createTwilioRequestDedupeKey(ctx: WebhookContext, verifiedRequestKey?: string): string {
  if (verifiedRequestKey) return verifiedRequestKey;
  
  const signature = getHeader(ctx.headers, "x-twilio-signature") ?? "";
  const params = new URLSearchParams(ctx.rawBody);
  const callSid = params.get("CallSid") ?? "";
  const callStatus = params.get("CallStatus") ?? "";
  const direction = params.get("Direction") ?? "";
  const callId = normalizeOptionalString(ctx.query?.callId) ?? "";
  const flow = normalizeOptionalString(ctx.query?.flow) ?? "";
  const turnToken = normalizeOptionalString(ctx.query?.turnToken) ?? "";
  
  return `twilio:fallback:${crypto.createHash("sha256")
    .update(`${signature}\n${callSid}\n${callStatus}\n${direction}\n${callId}\n${flow}\n${turnToken}\n${ctx.rawBody}`)
    .digest("hex")}`;
}
```

**设计要点**：
- 优先使用 `verifiedRequestKey`（已通过 HMAC 验证）
- Fallback 使用 SHA256 哈希所有关键字段 + rawBody，避免重放攻击

### 错误重试

```typescript
const TWILIO_CALL_NOT_IN_PROGRESS_CODE = 21220;
const TWILIO_CALL_UPDATE_RETRY_DELAYS_MS = [250, 750] as const;

function isTwilioCallNotInProgressError(err: unknown): boolean {
  return err instanceof TwilioApiError && err.twilioCode === TWILIO_CALL_NOT_IN_PROGRESS_CODE;
}
```

Twilio 21220 错误（call not in progress）会触发重试， delays 为 250ms + 750ms。

## Webhook 安全

`src/providers/twilio/webhook.ts` 实现 Twilio 特定的 webhook 验证：

```typescript
export function verifyTwilioProviderWebhook(params: {
  ctx: WebhookContext;
  authToken: string;
  currentPublicUrl?: string | null;
  options: TwilioProviderOptions;
}): WebhookVerificationResult {
  const result = verifyTwilioWebhook(params.ctx, params.authToken, {
    publicUrl: params.currentPublicUrl || undefined,
    allowNgrokFreeTierLoopbackBypass: params.options.allowNgrokFreeTierLoopbackBypass ?? false,
    skipVerification: params.options.skipVerification,
    allowedHosts: params.options.webhookSecurity?.allowedHosts,
    trustForwardingHeaders: params.options.webhookSecurity?.trustForwardingHeaders,
    trustedProxyIPs: params.options.webhookSecurity?.trustedProxyIPs,
    remoteIP: params.ctx.remoteAddress,
  });
  // ...
}
```

**关键配置**：
- `allowNgrokFreeTierLoopbackBypass`：允许 ngrok 免费层的 loopback bypass
- `trustedProxyIPs`：信任的代理 IP 列表
- `skipVerification`：测试环境跳过验证

## Tunnel 暴露（Tailscale）

OpenClaw 支持通过 Tunnel（如 ngrok 或自建）暴露本地 webhook 给 PSTN 提供商。TwilioProvider 通过 `currentPublicUrl` 跟踪当前公共 URL：

```typescript
/** Current public webhook URL (set when tunnel starts or from config) */
private currentPublicUrl: string | null = null;
```

当 Tunnel 启动或配置变更时，`setPublicUrl()` 更新此值，webhook 验证和请求构建都会使用它。

## 可二次开发性

**中高**。Voice Call 模块设计清晰：

### 扩展点
1. **新增 Provider**：实现 `VoiceCallProvider` 接口，注册到 CallManager
2. **自定义 TwiML**：修改 `twiml-policy.ts` 的决策逻辑
3. **TTS 引擎替换**：实现 `TelephonyTtsProvider` 接口
4. **STT 引擎替换**：接入新的语音识别服务
5. **通话流 Hook**：`CallManagerHooks` 中的 `onCallAnswered`、`streamSessionIssuer`

### 限制
- 通话状态机（`CallRecord.state`）是封闭的，新增状态需修改 `TerminalStates` 和 `transitionState()`
- Webhook 安全策略（HMAC 验证）是硬编码的，不同提供商需适配
- 媒体流（media stream）依赖 provider 支持，非所有 provider 都支持

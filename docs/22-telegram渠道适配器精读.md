---
title: telegram 渠道适配器精读
summary: Telegram 扩展模块精读：accounts 多账号管理、inbound pipeline 四层处理、dispatch-turn 生命周期、draft-stream 单行节流、api-fetch 网络抽象
status: 有效
type: 报告
updated: 2026-08-29
---

# telegram 渠道适配器精读

## 概览

`extensions/telegram/` 是 OpenClaw 的 Telegram 渠道适配器，约 150+ 文件、4 万行 TypeScript。它实现了 Telegram Bot API 的 inbound/outbound 消息流转、多账号管理、group/dm 策略、approval 回调、rich message 渲染等。

### 文件规模

| 目录 | 行数 | 职责 |
|------|------|------|
| `src/bot/` | ~15,000 | 核心 bot 逻辑（inbound pipeline、dispatch、helpers） |
| `src/miniapp/` | ~8,000 | Telegram Mini App（Web App）支持 |
| `src/accounts.ts` | 203 | 账号管理 |
| `src/api-fetch.ts` | ~200 | API 网络层 |
| `src/action-runtime.ts` | ~150 | Agent action 运行时 |

## accounts 多账号管理

### 核心类型

```typescript
export type ResolvedTelegramAccount = {
  accountId: string;
  enabled: boolean;
  name?: string;
  token: string;
  tokenSource: "env" | "tokenFile" | "config" | "none";
  tokenStatus: "available" | "configured_unavailable" | "missing";
  credentialDiagnostics?: CredentialUnavailableDiagnostic[];
  config: TelegramAccountConfig;
};
```

### 默认账号选择

```typescript
export function resolveDefaultTelegramAccountId(cfg: OpenClawConfig): string {
  const selection = resolveDefaultTelegramAccountSelection(cfg);
  if (selection.shouldWarnMissingDefault && !emittedMissingDefaultWarn) {
    emittedMissingDefaultWarn = true;
    getLog().warn(
      `channels.telegram: accounts.default is missing; falling back to "${selection.accountId}". ` +
        `${formatSetExplicitDefaultInstruction("telegram")} to avoid routing surprises in multi-account setups.`,
    );
  }
  return selection.accountId;
}
```

**设计要点**：
- 多账号场景下，若未配置 `accounts.default`，自动 fallback 到第一个可用账号
- 只警告一次（`emittedMissingDefaultWarn`），避免日志刷屏
- `formatSetExplicitDefaultInstruction()` 提供修复指引

## api-fetch 网络层

### 响应大小限制

```typescript
const TELEGRAM_BOT_API_MAX_RESPONSE_BYTES = 4 * 1024 * 1024;  // 4MB
```

Telegram Bot API 响应限制为 4MB，通过 `readResponseWithLimit()` 硬限制读取。

### Chat ID 查找

```typescript
export async function lookupTelegramChatId(params: {
  token: string;
  chatId: string;
  signal?: AbortSignal;
  apiRoot?: string;
  proxyUrl?: string;
  network?: TelegramNetworkConfig;
  timeoutSeconds?: unknown;
}): Promise<string | null> {
  const proxyUrl = params.proxyUrl?.trim();
  const proxyFetch = proxyUrl ? makeProxyFetch(proxyUrl) : undefined;
  const transport = resolveTelegramTransport(proxyFetch, { network: params.network });
  try {
    return await fetchTelegramChatId({ token, chatId, signal, apiRoot, timeoutSeconds, fetchImpl: transport.fetch });
  } finally {
    await transport.close();  // 确保连接关闭
  }
}
```

**设计要点**：
- 支持代理（`proxyUrl`）和自定义网络配置
- `finally` 块确保 transport 关闭，避免连接泄漏
- 超时通过 `buildTimeoutAbortSignal()` 实现

## Inbound Pipeline 四层处理

### 入口：bot-handlers.inbound-pipeline.ts

`createTelegramInboundHandlers()` 创建四个处理器：

```typescript
interface TelegramInboundHandlers {
  handleMessage: (ctx: Context) => Promise<TelegramInboundDisposition>;
  handleEditedMessage: (ctx: Context) => Promise<TelegramInboundDisposition>;
  handleChannelPost: (ctx: Context) => Promise<TelegramInboundDisposition>;
  handleEditedChannelPost: (ctx: Context) => Promise<TelegramInboundDisposition>;
}
```

### 处理流程

```
handleMessage(ctx)
  ├─ 1. 授权检查：authorizeInboundMessage()
  ├─ 2. 消息规范化：buildSyntheticContext()、normalizePromptContextMinTimestampMs()
  ├─ 3. 去重：claimMessageDispatchDedupe()
  ├─ 4. 投递：processInboundMessage()
  │   ├─ 访问控制（allowFrom、group policy）
  │   ├─ 媒体下载（resumeMedia）
  │   ├─ 消息增强（message-enrichment）
  │   └─ 创建 ChannelIngressContextBinding
  └─ 5. 记录处理结果：recordTelegramMessageProcessingResult()
```

### 关键设计：dispatch dedupe

```typescript
const {
  releaseDispatchDedupeClaims,
  claimMessageDispatchDedupe,
  buildSyntheticContext,
  // ...
} = messageRuntime;
```

**dispatch dedupe** 防止同一消息被多次投递。在 pipeline 开始时 `claimMessageDispatchDedupe()` 获取去重锁，处理完成后 `releaseDispatchDedupeClaims()` 释放。

## Dispatch Turn 生命周期

`runTelegramDispatchTurn()` 是单条消息的完整处理生命周期。

### 输入：Turn 对象

```typescript
type TelegramDispatchTurn = {
  context: TelegramMessageContext;
  cfg: OpenClawConfig;
  telegramCfg: TelegramConfig;
  route: { agentId: string; sessionKey: string; accountId: string };
  streamMode: "off" | "progress" | "full";
  // ... 数十个运行时字段
};
```

### 输出投递配置

```typescript
const { onModelSelected, ...replyPipeline } = turn.telegramDeps.createChannelMessageReplyPipeline?.(...) 
  ?? createChannelMessageReplyPipeline({...});
```

### 核心回调配置

| 回调 | 职责 |
|------|------|
| `onPartialReply` | 流式回复分片 → `ingestDraftLaneSegments()` |
| `onBlockReplyQueued` | Block 回复排队 → `prepareQueuedAnswerBlock()` |
| `onReasoningStream` | reasoning 流 → `ingestDraftLaneSegments()` |
| `onReasoningProgress` | reasoning token 进度 → `pushThinkingTokenProgress()` |
| `onToolResult` | 工具调用结果 → `pushToolProgress()` |
| `onCommandOutput` | 命令输出 → `handleCommandOutput()` |
| `onPatchSummary` | 补丁摘要 → `handlePatchSummary()` |
| `onApprovalEvent` | 审批事件 → `handleApprovalEvent()` |

### Draft Stream 单行节流

```typescript
const queued = enqueueDraftEvent(turn, async () => {
  await ingestDraftLaneSegments(turn, payload);
});
return queued.then(async () => {
  const answerStream = turn.answerLane.stream;
  await answerStream?.waitForInFlight();
  const providerMessageId = answerStream?.messageId();
  return typeof providerMessageId === "number" && Number.isFinite(providerMessageId);
});
```

**设计要点**：
- `enqueueDraftEvent()` 将 draft 更新排队到 single-flight
- `waitForInFlight()` 确保当前 in-flight 消息完成后再发送下一条
- 返回 `providerMessageId` 用于 delivery correlation

## Bot Message Dispatch Draft

`bot-message-dispatch-draft.ts`（577 行）管理 Telegram 的 draft streaming。

### Draft 状态切片

```typescript
export function createDraftState(params: TurnConfig): TelegramDraftStateSlice {
  const isRoomEvent = params.context.ctxPayload.InboundEventKind === "room_event";
  const forceBlockStreamingForReasoning =
    params.resolvedReasoningLevel === "on" && params.streamMode !== "progress";
  const streamDeliveryEnabled = !isRoomEvent && params.streamMode !== "off";
  // ...
}
```

### 流式分片

```typescript
function resolveDraftPartialText(previous: string, update: TelegramDraftPartialTextUpdate): string | undefined {
  const nextText = update.replace || update.isReasoningSnapshot || update.delta === undefined
    ? update.text
    : `${previous}${update.delta}`;
  return nextText === previous ? undefined : nextText;
}
```

**设计要点**：
- `update.replace`：完全替换（如 reasoning 快照）
- `update.delta`：增量追加（流式文本）
- 返回 `undefined` 表示无变化，避免不必要的 draft 更新

## 可二次开发性

**高**。Telegram 扩展模块架构清晰，分层明确：

### 扩展点
1. **新增 inbound handler**：在 `bot-handlers.inbound-pipeline.ts` 添加新的事件处理器
2. **自定义 message dispatch**：修改 `bot-message-dispatch-turn.ts` 的回调配置
3. **Rich message 格式**：`buildTelegramRichMarkdown()` 支持自定义渲染
4. **Approval 流程**：`approval-handler.runtime.ts` 可自定义审批 UI
5. **Draft streaming**：`draft-stream.ts` 可修改流式行为

### 限制
- 依赖 grammy 框架，事件处理遵循其约定
- Telegram Bot API 限制（消息长度、媒体类型）是硬约束
- Multi-account 路由逻辑在 `accounts.ts`，改动需考虑所有调用点

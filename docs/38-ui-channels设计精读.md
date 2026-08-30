---
title: ui-channels 设计精读
summary: UI Channels 设计文档精读： Message Presentation 语义化消息渲染、ReplyPayload.presentation 字段、Channel Presentation Capabilities 能力声明、Delivery Metadata 投递元数据、各渠道渲染器映射（Discord/Slack/Telegram/Teams/Feishu/LINE）
status: 有效
type: 报告
updated: 2026-08-29
---

# ui-channels 设计精读

## 概览

`docs/plan/ui-channels.md`（285 行）是 OpenClaw 的 Channel Presentation 重构设计文档，记录了如何将语义化消息渲染从渠道原生 UI 解耦。核心是引入 `MessagePresentation` 类型和 `ReplyPayload.presentation` 字段，让 Core 决定最佳语义呈现，Extensions 负责渲染为原生 transport payload。

## 问题定义

### 当前问题

1. **Core 感知原生 UI 形状**： Discord 的 `buildCrossContextComponents` 让 core 了解 Carbon UI
2. **Plugin runtime laziness 被削弱**： Discord channel 插件导入 `DiscordUiContainer`， pulling runtime UI dependencies
3. **Agent/CLI 有太多 provider-specific ways**： `components`（Discord）、`blocks`（Slack）、`buttons`（Telegram/Mattermost）、`card`（Teams/Feishu）
4. **`interactive` 模型太窄**： 无法表达 richer layouts

## 目标模型

### MessagePresentation 类型

```typescript
type MessagePresentationTone = "neutral" | "info" | "success" | "warning" | "danger";

type MessagePresentation = {
  tone?: MessagePresentationTone;
  title?: string;
  blocks: MessagePresentationBlock[];
};

type MessagePresentationBlock =
  | { type: "text"; text: string }
  | { type: "context"; text: string }
  | { type: "divider" }
  | { type: "buttons"; buttons: MessagePresentationButton[] }
  | { type: "select"; placeholder?: string; options: MessagePresentationOption[] };

type MessagePresentationButton = {
  label: string;
  value?: string;
  url?: string;
  style?: "primary" | "secondary" | "success" | "danger";
};

type MessagePresentationOption = {
  label: string;
  value: string;
};
```

**设计要点**：
- `tone`： 消息语气（neutral/info/success/warning/danger）
- `blocks`： 消息块数组（text/context/divider/buttons/select）
- `interactive` 成为 `presentation` 的子集（迁移期间保留）

### ReplyPayloadDelivery

```typescript
type ReplyPayloadDelivery = {
  pin?:
    | boolean
    | {
        enabled: boolean;
        notify?: boolean;
        required?: boolean;
      };
};
```

**设计要点**：
- `delivery.pin`： 发送后 pin 消息
- `notify` 默认 false
- `required` 默认 false；不支持的 channel 或 failed pinning 自动 degrade

## Runtime Capability Contract

### ChannelPresentationCapabilities

```typescript
type ChannelPresentationCapabilities = {
  supported: boolean;
  buttons?: boolean;
  selects?: boolean;
  context?: boolean;
  divider?: boolean;
  tones?: MessagePresentationTone[];
  limits?: {
    actions?: {
      maxActions?: number;
      maxActionsPerRow?: number;
      maxRows?: number;
      maxLabelLength?: number;
      maxValueBytes?: number;
      supportsStyles?: boolean;
      supportsDisabled?: boolean;
      supportsLayoutHints?: boolean;
    };
    selects?: {
      maxOptions?: number;
      maxLabelLength?: number;
      maxValueBytes?: number;
    };
    text?: {
      maxLength?: number;
      encoding?: "characters" | "utf8-bytes" | "utf16-units";
      markdownDialect?: "plain" | "markdown" | "html" | "slack-mrkdwn" | "discord-markdown";
      supportsEdit?: boolean;
    };
  };
};
```

### ChannelOutboundAdapter

```typescript
type ChannelOutboundAdapter = {
  presentationCapabilities?: ChannelPresentationCapabilities;
  renderPresentation?: (params: {
    payload: ReplyPayload;
    presentation: MessagePresentation;
    ctx: ChannelOutboundSendContext;
  }) => ReplyPayload | null;
  deliveryCapabilities?: ChannelDeliveryCapabilities;
  pinDeliveredMessage?: (params: {
    cfg: OpenClawConfig;
    accountId?: string | null;
    to: string;
    threadId?: string | number | null;
    messageId: string;
    notify: boolean;
  }) => Promise<void>;
};
```

**设计要点**：
- Extensions 声明 `presentationCapabilities`
- Core 在渲染前询问 capabilities，auto-degrade 不支持的 blocks
- `renderPresentation` 将 semantic presentation 转换为 native transport payload
- `pinDeliveredMessage` 在发送成功后调用

## Core 行为

```
1. Resolve target channel and runtime adapter
2. Ask for presentation capabilities
3. Degrade unsupported blocks and apply generic capability limits
4. Call renderPresentation
5. If no renderer exists, convert presentation to text fallback
6. After successful send, call pinDeliveredMessage when delivery.pin is requested
```

## 渠道渲染器映射

| 渠道 | 渲染策略 |
|------|----------|
| Discord | `presentation` → components v2 + Carbon containers（runtime-only modules） |
| Slack | `presentation` → Block Kit |
| Telegram | text/context/divider → text；actions/select → inline keyboards |
| Mattermost | actions → interactive buttons；其他 → text fallback |
| MS Teams | `presentation` → Adaptive Cards |
| Feishu | `presentation` → interactive cards |
| LINE | `presentation` → Flex or template messages；unsupported → text |
| Plain/limited | conservative text formatting |

## 重构步骤

1. Discord release fix： split `ui-colors.ts` from Carbon， remove `DiscordUiContainer` imports
2. Add `presentation` and `delivery` to `ReplyPayload`
3. Add `MessagePresentation` schema and parser helpers
4. Replace `buttons`/`cards`/`components`/`blocks` with semantic presentation capabilities
5. Add runtime outbound adapter hooks
6. Replace `buildCrossContextComponents` with `buildCrossContextPresentation`
7. Delete `src/infra/outbound/channel-adapters.ts`
8. Change `maybeApplyCrossContextMarker` to attach `presentation`
9. Update plugin-dispatch send paths
10. Remove agent and CLI native payload params
11. Remove SDK helpers for native message-tool schemas
12. Remove UI/native envelopes from `channelData`
13. Migrate all channel renderers
14. Update docs
15. Run import fanout profiling

## 可二次开发性

**中高**。UI Channels 设计清晰，分层明确：

### 扩展点
1. **新增渠道**： 实现 `ChannelOutboundAdapter` 的 `renderPresentation`
2. **新增 block 类型**： 扩展 `MessagePresentationBlock` union
3. **自定义 capabilities**： 在 `ChannelPresentationCapabilities` 添加新能力
4. **自定义 degrade 策略**： 修改 core 的 degrade 逻辑

### 限制
- 重构已完成（Steps 1-11 and 13-14 implemented）
- 强依赖 ReplyPayload 类型定义
- 渠道渲染器是 provider-specific 的

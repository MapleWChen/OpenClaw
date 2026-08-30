---
title: Channels消息管线纵深精读
summary: transport stall-watchdog（可复位的空闲看门狗）、turn lifecycle（assemble→dispatch→run→delivery→finalize 五阶段）、pending-delivery-notice 重启恢复机制、outbound interactive 兼容层、inbound-event 媒体与会话上下文
type: 方案
status: 有效
updated: 2026-08-29
---

# 17 Channels 消息管线纵深精读

> 接 12 篇，深挖 src/channels/turn/、transport/、plugins/outbound/、inbound-event/

## Transport Stall Watchdog（src/channels/transport/stall-watchdog.ts）

**可复位的空闲看门狗**——针对长运行渠道传输的停滞检测：
- `arm(atMs)` / `touch(atMs)` / `disarm()` / `stop()` 控制面
-  armed 后若超过 timeoutMs 无活动，触发 `onTimeout` 回调
- 检查间隔：默认 `min(5s, max(250ms, timeoutMs/6))`——超时越长检查越稀疏，但有上下界
- **错误处理健壮性**：`stringifyFailure` 捕获字符串化失败（" hostile input; coercion must not create a second failure"）——看门狗自身的错误不得逃逸出定时器边界

## Turn Lifecycle（src/channels/turn/lifecycle.ts）

单条入站消息的完整生命周期五阶段：

1. **Assemble**：`assembleResolvedChannelTurn`——从路由事实、会话状态、发送者身份组装 `AssembledChannelTurn`
2. **Dispatch**：`dispatchAssembledChannelTurn` / `dispatchRoutedChannelTurn`——按路由分发；`ChannelEventDeliveryAdapter` 处理环境事件 vs `ChannelTurnDeliveryAdapter` 处理对话回合
3. **Run**：`runPreparedChannelTurn`（execution.ts）——执行 agent 回合，流式产出 assistant/tool delta
4. **Delivery**：`deliverInboundReplyWithMessageSendContextCore`（durable-delivery.ts）——持久化投递最终回复；`ChannelProviderOwnedMessageSendingDeliveryAdapter` 允许渠道插件拥有发送逻辑
5. **Finalize**：记录历史、清理 pending state、发送系统事件

`run-channel-turn.ts` 是 orchestrator：校验 admission、调用 assemble → dispatch → run → delivery，产出 `ChannelTurnResult`。

## Pending Delivery Notice（src/channels/turn/pending-delivery-notice.ts）

**Gateway 重启恢复的兜底机制**：
- 当 Gateway 重启时，某些"已发出但未确认送达"的回复会进入 `owed` 状态（`pendingDeliveryNotice`）
- 下次 Gateway 恢复后，对 owed 的会话自动投递一条固定文本：
  > "I couldn't confirm whether my previous reply reached this chat, so I won't resend it automatically. Please ask for any missing remainder."
- 通过 `loadSessionEntryReadOnly` + `updateSessionEntry` 读写 session store；`getGatewayRecoveryRuntime` 仅在恢复运行时可用
- 设计哲学：**不自动重发**（防消息风暴），但诚实告知用户可能漏了内容——宁可少发不可多发

## Outbound Interactive（src/channels/plugins/outbound/interactive.ts）

- `adaptMessagePresentationForChannel`：将通用 `MessagePresentation` 适配为渠道特定的呈现格式
- `applyPresentationActionLimits`：应用渠道能力限制（如最大按钮数、媒体类型）
- `presentationPageSize`：分页大小
- `reduceLegacyInteractiveReply`（deprecated）：遗留兼容，新渲染路径用 MessagePresentation helpers

## Inbound Event 媒体与会话上下文

- `inbound-event/media.ts`：从入站事件提取媒体附件（图片/文件），转为 `HistoryMediaEntries`
- `inbound-event/session-transcript-context.runtime.ts`：运行时会话 transcript 上下文——入站事件携带会话历史摘要，供 agent 决策用
- `inbound-event/host-context-builder.ts`：构建宿主上下文（设备能力、渠道能力、发送者身份）

## 设计精华

1. **stall-watchdog 的错误隔离**：看门狗自己的字符串化失败被吞掉，不破坏宿主传输——小细节体现防御深度
2. **pending-delivery-notice 的"诚实不重发"策略**：重启后不猜测哪些消息送达了，只发一条通知让用户主动追问——比静默丢失或盲目重发都更诚实
3. **五阶段 turn lifecycle**：assemble→dispatch→run→delivery→finalize，每阶段可插拔（adapter 模式），渠道插件可在 delivery 阶段接管发送逻辑
4. **ChannelProviderOwnedMessageSendingDeliveryAdapter**：渠道插件可声明"我负责发送"，核心不硬编码发送——渠道能力自我声明

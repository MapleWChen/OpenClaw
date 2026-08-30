---
title: Channels消息管线精读
summary: 入站决策图（route→sender→command→mention 四层门控）、草稿流 single-flight 节流/最终化、typing 生命周期（start/keepalive/maxDuration）、ack-reactions 策略、bot-loop 保护、线程寻址（address/message 模式）、durable-delivery 持久投递、inbound-event 二分法（user_request/room_event）
type: 方案
status: 有效
updated: 2026-08-29
---

# 12 Channels 消息管线精读

> 源码：src/channels/（~47k 行），含 message-access/、turn/、transport/、plugins/、inbound-event/、status/ 等子域

## 入站决策图（message-access/decision.ts）

一条入站消息经过**四层门控**，按序短路：

1. **Route gates**（最先跑）：匹配路由，`block-dispatch` 立即拦截；路由匹配但 sender 策略为 `deny-when-empty` 且无配置发送者列表 → `route_sender_empty` 显式阻断
2. **Command gate**：控制命令（如 `/config set`）需要 owner+group allowlists 双授权；未授权时 `block-command`，但普通文本消息放行；身份认证策略影响匹配结果
3. **Sender gate**：direct/group 分别评估发送者身份
4. **Mention gate**：群聊中是否被 @（可配置 bypass）

每层都产出 `AccessGraphGate`（含 id/phase/kind/effect/reasonCode/match），最终决策携带完整门控图（`graph.gates`）——**审计可回溯哪一层、因为什么规则放过或阻断**。

## 草稿流（Draft Stream）——流式"正在输入"的工程实现

三个文件协作：
- `draft-stream-loop.ts`：**节流 + single-flight 编辑语义**的草稿发送器；pendingValue 保留最新值（旧 pending 被覆盖而非排队）；inFlightPromise 串行化；空值哨兵可配置；定时器节流
- `draft-stream-controls.ts`：草稿生命周期协调器——preview 更新、final 刷新、clear、delete 回调；finalizable 状态标志（stopped/final）控制收尾
- `draft-streaming-chunking.ts`：流式分块（按字符/ token 预算切分）

## Typing 指示器生命周期

- `typing.ts`：创建 typing keepalive loop；**start 失败连续 2 次即停止**；maxDuration 默认 60s 安全 TTL（防僵尸 typing）
- `typing-start-guard.ts`：启动守卫（防在不需要时发送 typing）
- `typing-lifecycle.ts`：底层 keepalive 实现

## Ack Reactions

`ack-reactions.ts`：策略Scope 为 all/direct/group-all/group-mentions/off/none；room_event（环境噪音）默认静默，除非 scope=all；可配置 mention 绕过（`shouldBypassMention`）。

## Bot-Loop 保护

`bot-loop-protection.ts`：基于 pair-loop guard（60s 清理周期），记录 bot 对 bot 的交互（scopeId/conversationId/senderId/receiverId/eventId），防止 AI 之间互相对话无限循环。

## 线程寻址（Thread Addressing）

`thread-addressing.ts`：渠道插件声明 `threadAddressing` 模式——`"address"`（路由层带 threadId）或 `"message"`（消息层）；`channelSupportsThreadDelivery` 检查插件 capabilities。**声明式而非推断式**：路由能带 threadId 但渠道无法寻址时，投递会落到对话根——硬错误优于静默错投。

## Durable Delivery（持久化投递）

`durable-delivery.ts`：入站回合的最终回复通过**持久化消息发送**确保送达；要求从渠道能力派生（`deriveDurableFinalDeliveryRequirements`）；支持 batch 发送与部分成功处理。

## Inbound Event 二分法

`inbound-event/kind.ts`：所有入站事件只分两类：
- `user_request`：可操作的人类请求（触发 agent 回合）
- `room_event`：环境活动（消息已读、成员加入等，默认不触发 agent，除非 scope=all）

## 设计精华

1. **决策图携带完整门控历史**——不只是 allow/deny，而是"哪一层、什么规则、匹配什么"全记录
2. **route 最先评估且可 block-dispatch**——在消耗任何计算前拦截
3. **draft stream 的 single-flight + 保留最新**是流式 UI 的标准解法（类似 React setState 批处理）
4. **typing 指示器带安全 TTL 和连续失败上限**——防远端崩溃后 typing 永远停着
5. **bot-loop 60s 清理**——不长不短，够挡住爆发循环又不拖内存
6. **线程寻址声明式**——渠道自己声明能力，核心不猜

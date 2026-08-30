---
title: custodian 与系统变更历史精读
summary: Custodian 管理页面精读：System Changes 历史分页、Channel Onboarding、Session Store、Alert/Nudge 机制
status: 有效
type: 报告
updated: 2026-08-29
---

# custodian 与系统变更历史精读

## 概览

`ui/src/pages/custodian/` 是 OpenClaw 的"管家"管理页面，约 15 个文件、4000 行 TypeScript。它提供系统变更历史、channel onboarding、session 管理、alert/nudge 等功能。

## 系统变更历史

### 分页加载

```typescript
const SYSTEM_CHANGE_PAGE_SIZE = 50;
```

系统变更历史通过 `openclaw.changes.list` API 分页加载，每页 50 条。

### 请求防重入

```typescript
private async loadHistory(reset: boolean): Promise<void> {
  const client = this.historyClient;
  const cursor = reset ? undefined : (this.historyNextCursor ?? undefined);
  if (!client || !this.historyAvailable || this.historyLoading || this.historyLoadingMore || (!reset && !cursor)) {
    return;
  }
  const epoch = ++this.historyRequestEpoch;
  // ...
}
```

**设计要点**：
- `historyRequestEpoch` 确保旧请求结果被丢弃
- `isCurrent()` 检查确保只处理最新请求的响应

## Channel Onboarding

### 自动检测

```typescript
private ensureOnboardingChannelStatus(): void {
  const channels = this.channelsSource;
  if (!this.onboarding || this.store.channelOnboardingNudgeClosed || !channels) {
    return;
  }
  const channelState = channels.state;
  if (!channelState.connected || channelState.channelsSnapshot || channelState.channelsLoading || channelState.channelsError) {
    return;
  }
  void channels.refresh(false);
}
```

**设计要点**：
- Onboarding 模式自动检测 channel 状态
- 当 channels 就绪但未配置 active channel 时，显示 onboarding nudge
- 通过 `custodian-surface` 组件渲染具体内容

## Session Store

### 核心类型

```typescript
export type CustodianSessionStore = {
  setupRequired: boolean;
  channelOnboardingNudgeClosed: boolean;
  sending: boolean;
  // ...
};
```

### 方法

- `refreshTranscriptIfIdle()`：空闲时刷新 transcript
- `exitSetup()`：退出 onboarding 模式
- `subscribe()`：订阅 store 变更

## Alert/Nudge 机制

### Alert Store

```typescript
export class CustodianAlertStore {
  // 管理 custodian alerts
}
```

### Nudge 系统

Custodian 页面包含多个 nudge 系统：
- **Channel onboarding nudge**：提示配置渠道
- **Session lifecycle nudge**：提示创建/管理 session
- **History nudge**：提示查看系统变更历史

## 可二次开发性

**中**。Custodian 页面是管理入口，改动需谨慎：

### 扩展点
1. **新增 nudge 类型**：在 `custodian-page.ts` 添加新的 nudge 逻辑
2. **系统变更过滤**：修改 `openclaw.changes.list` 请求参数
3. **Alert 类型**：扩展 `custodian-alert-store.ts`

### 限制
- 强依赖 Gateway 的 `openclaw.changes.list` API
- Onboarding 流程是硬编码的状态机
- Session store 是全局单例，改动影响所有页面

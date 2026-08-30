---
title: cron 自动化页面精读
summary: Cron 自动化页面精读：任务列表、创建/编辑表单、调度类型（at/every/cron/on-exit/stream）、投递模式（channel/webhook）、运行历史、失败告警
status: 有效
type: 报告
updated: 2026-08-29
---

# cron 自动化页面精读

## 概览

`ui/src/pages/cron/` 是 OpenClaw 的自动化（cron）页面，约 20 个文件、1955 行 TypeScript。它支持创建/编辑/管理定时任务，包括 at、every、cron expression、on-exit、stream 五种调度类型。

## 调度类型

| 类型 | 说明 | 关键字段 |
|------|------|----------|
| `at` | 单次执行 | `scheduleAt` |
| `every` | 间隔执行 | `everyAmount`、`staggerAmount` |
| `cron` | Cron 表达式 | `cronExpr` |
| `on-exit` | 退出时重复 | `triggerScript` |
| `stream` | 流式重复 | `triggerScript` |

## 投递模式

| 模式 | 说明 | 关键字段 |
|------|------|----------|
| `channel` | 投递到渠道 | `deliveryTo`、`account` |
| `webhook` | 投递到 Webhook | `deliveryTo`（URL） |

## 表单验证

```typescript
const CRON_FIELD_LABEL_KEYS: Record<CronFieldKey, string> = {
  name: "cron.form.fieldName",
  scheduleAt: "cron.form.runAt",
  everyAmount: "cron.form.every",
  cronExpr: "cron.form.expression",
  staggerAmount: "cron.form.staggerWindow",
  triggerScript: "cron.form.triggerScript",
  payloadText: "cron.form.assistantTaskPrompt",
  payloadModel: "cron.form.model",
  payloadThinking: "cron.form.thinking",
  timeoutSeconds: "cron.form.timeoutSeconds",
  deliveryTo: "cron.form.to",
  failureAlertAfter: "cron.form.failureAlertAfter",
  failureAlertCooldownSeconds: "cron.form.failureAlertCooldown",
};
```

## 失败告警

```typescript
failureAlertAfter: string;          // N 次失败后告警
failureAlertCooldownSeconds: number; // 告警冷却时间
```

## 可二次开发性

**中高**。Cron 页面结构清晰：

### 扩展点
1. **新增调度类型**：在 `src/cron/types.ts` 添加新类型，在 `view.ts` 添加表单字段
2. **新增投递模式**：扩展 `deliveryMode` 枚举
3. **自定义验证**：修改 `CronFieldErrors` 和验证逻辑
4. **运行历史过滤**：在 `view-runs.ts` 添加新过滤条件

### 限制
- 强依赖 Gateway 的 `openclaw.cron.*` API
- 表单状态是大型 `CronFormState` 对象，新增字段需同步修改多个组件
- 调度逻辑在服务端，前端仅负责配置和展示

---
title: Crabbox Marketplace结算与路由策略深挖
summary: Crabbox Marketplace preview模式的quote引擎、四策略路由、Rate Card定价、Largest-Remainder流量分配与provider允许列表完整实现分析
type: 方案
status: 有效
updated: 2026-08-30
---

# Crabbox Marketplace 结算与路由策略深挖

## 1. 概述

Crabbox Marketplace 是一个**预览模式（preview-only）**的结算与路由系统，目前不实际扣费或保留信用额度，但提供了完整的 quote 引擎、路由计划和定价策略框架。这是 Crabbox 未来商业化或多租户计费的基础设施。

**核心特性**：
- **Quote 引擎**：基于 Rate Card 的实时定价计算
- **四策略路由**：`cheapest` / `balanced` / `weighted` / `provider-default`
- **Failover 阶梯**：按优先级分层的故障转移路由计划
- **加权负载均衡**：Largest-Remainder 算法保证份额总和精确为 1
- **Provider 允许列表**：`CRABBOX_MARKETPLACE_ALLOWED_PROVIDERS` 控制可用供应商

**当前状态**：`mode: "preview"`，所有 quote 均为预估，不触发实际资源分配或扣费。

---

## 2. 状态与功能矩阵

### 2.1 MarketplaceStatus

```typescript
interface MarketplaceStatus {
  enabled: boolean;
  mode: "disabled" | "preview";
  currency: "USD";
  creditUnit: "usd";
  requireCreditsForLeases: boolean;
  supportedProviders: Provider[];
  features: {
    quotes: boolean;
    bidding: boolean;
    payments: boolean;      // false
    creditLedger: boolean;  // false
    leaseEnforcement: boolean; // false
  };
  settlement: {
    paymentProvider: string;
    ledgerProvider: string;
    providerSettlement: "external";
  };
  decisionsRequired: string[];
}
```

**当前限制**：
- `payments/creditLedger/leaseEnforcement` 均为 `false`
- `providerSettlement: "external"` 表示结算由外部系统处理
- `decisionsRequired` 列出 6 个待决策项（支付处理器、信用台账、退款模型等）

### 2.2 环境变量控制

| 环境变量 | 用途 | 默认值 |
|---------|------|--------|
| `CRABBOX_MARKETPLACE_ENABLED` | 启用 Marketplace | `false` |
| `CRABBOX_MARKETPLACE_REQUIRE_CREDITS` | 租约创建需信用额度 | `false` |
| `CRABBOX_MARKETPLACE_BIDDING_ENABLED` | 启用竞价（bidding） | `false` |
| `CRABBOX_MARKETPLACE_ALLOWED_PROVIDERS` | 允许的供应商列表 | 全部 coordinator providers |
| `CRABBOX_MARKETPLACE_RATE_CARD_JSON` | Rate Card JSON | `{}` |
| `CRABBOX_MARKETPLACE_MARKUP_BPS` | 默认加价（基点） | `0` |
| `CRABBOX_MARKETPLACE_PAYMENT_PROVIDER` | 支付处理器 | `"none"` |
| `CRABBOX_MARKETPLACE_LEDGER_PROVIDER` | 台账提供商 | `"none"` |

---

## 3. Quote 引擎

### 3.1 请求处理流程

```
marketplaceQuote(env, input)
  ├─ 验证 input 类型和字段
  ├─ 解析 ttlSeconds（默认 3600，最大 30 天）
  ├─ 解析 className/serverType/target/strategy
  ├─ 确定 providers 列表（intersect with allowlist）
  ├─ 对每个 provider 调用 quoteCandidate
  │   ├─ 查询 Rate Card（marketplaceRate）
  │   ├─ 计算 baseHourlyUSD（leaseCost）
  │   ├─ 应用 markupBps
  │   ├─ 计算 estimatedCostUSD 和 credits
  │   └─ 检查 available（enabled + target 支持 + maxCredits）
  ├─ 按策略排序（candidateRank）
  ├─ 选择首个 available candidate
  ├─ 若 strategy=weighted，构建 routingPlan
  └─ 生成 warnings
```

### 3.2 Rate Card 查询

`marketplaceRate` 采用**多级 key 匹配**：

```typescript
const keys = [
  `${provider}:${serverType}`,    // 精确匹配：aws:mac2.metal
  `${provider}:${className}`,     // 类匹配：aws:beast
  `${provider}:*`,                // 供应商通配：aws:*
  `*:${serverType}`,              // 实例通配：*:mac2.metal
  `*:${className}`,               // 类通配：*:beast
  "*"                             // 全局默认
];
```

**Rate Card 格式**：

```json
{
  "aws:mac2.metal": 5.00,
  "aws:beast": { "costHourlyUSD": 3.00, "retailHourlyUSD": 4.50, "markupBps": 1500 },
  "aws:*": { "priority": 10, "weight": 2, "enabled": true },
  "*": 1.00
}
```

### 3.3 定价计算

```typescript
const baseHourlyUSD = leaseCost(env, provider, leaseServerType, ttlSeconds, rate?.costHourlyUSD).hourlyUSD;
const markupBps = rate?.markupBps ?? envInt(env.CRABBOX_MARKETPLACE_MARKUP_BPS);
const costHourlyUSD = roundUSD(rate?.costHourlyUSD ?? baseHourlyUSD);
const retailHourlyUSD = roundUSD(Math.max(costHourlyUSD, costHourlyUSD * (1 + markupBps / 10000)));
const estimatedCostUSD = roundUSD((ttlSeconds / 3600) * costHourlyUSD);
const credits = roundUSD((ttlSeconds / 3600) * retailHourlyUSD);
const marginUSD = roundUSD(credits - estimatedCostUSD);
```

**公式**：
- `costHourlyUSD`：实际成本（来自 Rate Card 或 leaseCost）
- `retailHourlyUSD`：零售价（成本 × (1 + markupBps/10000)）
- `credits`：客户支付信用额度（retail × 时间）
- `marginUSD`：利润（credits - cost）

---

## 4. 路由策略

### 4.1 四种策略

| 策略 | 说明 | 排序依据 |
|------|------|---------|
| `cheapest` | 最低成本优先 | credits 升序 |
| `balanced` | 平衡策略 | priority 降序 → weight 降序 → credits 升序 |
| `weighted` | 加权负载均衡 | priority 降序 → weight 降序 → credits 升序 |
| `provider-default` | 供应商默认 | provider 默认顺序 |

### 4.2 候选排序（candidateRank）

```typescript
function candidateRank(left, right, strategy): number {
  if (strategy === "cheapest") {
    return left.credits - right.credits;  // 成本最低优先
  }
  // balanced/weighted/provider-default
  const priorityDiff = (right.priority ?? 0) - (left.priority ?? 0);
  if (priorityDiff !== 0) return priorityDiff;  // 优先级高优先
  const weightDiff = right.weight - left.weight;  // 权重高优先
  if (weightDiff !== 0) return weightDiff;
  return left.credits - right.credits;  // 成本低优先
}
```

### 4.3 路由阶梯（routingPlan）

`buildRoutingPlan` 构建**故障转移阶梯**：

```
Priority 10: [aws:beast (weight=3), cloudflare:standard (weight=1)]  ← 活跃 tier
Priority 5:  [azure:standard]                                        ← fallback tier
Priority 0:  [gcp:standard]                                          ← 最后 fallback
```

**每个 tier 内部**：按 weight 加权分配流量份额。

**active tier**：包含 `selected` candidate 的 tier。

---

## 5. Largest-Remainder 流量分配

### 5.1 算法实现

```typescript
function weightedShares(weights: number[]): number[] {
  const total = weights.reduce((sum, w) => sum + w, 0);
  const scaled = weights.map(w => (w / total) * 10000);  // 放大到整数
  const base = scaled.map(v => Math.floor(v));            // 整数部分
  const residual = 10000 - base.reduce((s, v) => s + v, 0);  // 余数
  
  // 将余数分配给小数部分最大的位置
  const bump = new Set(
    scaled.map((v, i) => ({ index: i, frac: v - Math.floor(v) }))
      .toSorted((l, r) => r.frac - l.frac)
      .slice(0, residual)
      .map(entry => entry.index)
  );
  
  return base.map((v, i) => (v + (bump.has(i) ? 1 : 0)) / 10000);
}
```

**示例**：
- weights = [3, 1] → scaled = [7500, 2500] → base = [7500, 2500] → residual = 0
- weights = [1, 1, 1] → scaled = [3333, 3333, 3333] → base = [3333, 3333, 3333] → residual = 1
  - 余数 1 分配给 frac 最大的（输入顺序第一个）
  - 结果：[0.3334, 0.3333, 0.3333]，总和 = 1.0000

### 5.2 routeShare 投影

`routeShare` 字段将 tier 级别的份额**镜像**到每个 candidate：

```typescript
const active = routingPlan.find(tier => tier.active);
const shareByRoute = new Map(active.members.map(m => [m.routeKey, m.routeShare]));
for (const candidate of candidates) {
  const share = shareByRoute.get(candidate.routeKey);
  if (share !== undefined) candidate.routeShare = share;
}
```

---

## 6. Provider 允许列表

### 6.1 允许列表逻辑

```typescript
function marketplaceProviders(env: Env): Provider[] {
  const configured = splitList(env.CRABBOX_MARKETPLACE_ALLOWED_PROVIDERS);
  if (configured.length === 0) {
    return [...coordinatorProviders];  // 默认全部
  }
  return uniqueProviders(configured);
}
```

**安全设计**：
- 显式请求的 provider 若不在允许列表中，直接抛出 `invalid_provider` 错误
- 防止绕过路由/计费策略

### 6.2 目标兼容性

```typescript
function providerSupportsTarget(provider: Provider, target: TargetOS): boolean {
  if (target === "linux") return true;
  if (target === "macos") return provider === "aws";
  if (target === "windows") return provider === "aws" || provider === "azure";
  return false;
}
```

**当前限制**：
- macOS 仅支持 AWS
- Windows 支持 AWS + Azure
- 其他 provider 仅支持 Linux

---

## 7. 与租约创建的集成点

### 7.1 leaseCost 基础定价

```typescript
const baseHourlyUSD = leaseCost(
  env,
  provider,
  leaseServerType,  // 注意：class 不为 concrete type 时 fallback 到 "standard"
  ttlSeconds,
  rate?.costHourlyUSD
).hourlyUSD;
```

`leaseCost` 从 usage.ts 计算基础成本，Rate Card 可覆盖。

### 7.2 租约创建时的校验

在 `fleet.ts` 的 `createLease` 流程中：

```typescript
const providerHourlyUSD = await provider.hourlyPriceUSD(config.serverType, config).catch(() => undefined);
const cost = leaseCost(this.env, config.provider, config.serverType, config.ttlSeconds, providerHourlyUSD);
```

**与 Marketplace 的关系**：
- 当前 `leaseCost` 独立于 Marketplace
- 未来 `requireCreditsForLeases: true` 时，需在此处检查信用额度
- `cost` 对象包含 `hourlyUSD` 和 `maxUSD`，与 Marketplace 的 `costHourlyUSD` 对齐

---

## 8. 关键代码路径索引

| 功能 | 文件 | 行号 |
|------|------|------|
| Marketplace 状态 | `marketplace.ts` | ~60 |
| Quote 入口 | `marketplace.ts` | ~120 |
| Rate Card 查询 | `marketplace.ts` | ~380 |
| 候选排序 | `marketplace.ts` | ~460 |
| 路由阶梯构建 | `marketplace.ts` | ~280 |
| Largest-Remainder | `marketplace.ts` | ~310 |
| Provider 允许列表 | `marketplace.ts` | ~420 |
| Fleet 集成 | `fleet.ts` | 122-126 |
| 路由接口 | `fleet.ts` | 1096-1100 |
| leaseCost | `usage.ts` | - |

---

## 9. 设计亮点与可借鉴点

1. **Rate Card 多级匹配**：从精确到通配的 6 级 key 查找，兼顾精确控制和全局默认
2. **Largest-Remainder 算法**：保证份额总和精确为 1，避免浮点漂移
3. **Preview-only 模式**：安全的设计允许在不触发实际资源分配的情况下测试完整流程
4. **Provider 允许列表**：前置权限校验，防止越权访问
5. **四策略适配**：同一套数据支持不同业务场景（成本敏感/负载均衡/供应商默认）
6. **6 个决策待办**：`decisionsRequired` 明确列出商业化所需的未决决策，避免隐含假设

---

## 10. 待深挖方向

- [ ] Tailscale 与 Pond SSH-mesh 的深度集成细节
- [ ] macOS 实例的 Tailscale 支持路线图
- [ ] 与 Marketplace 的结算关联：Mac Host 的 hourly rate 如何计入 quote
- [ ] Runtime Adapter Relay 的完整协议设计（62号文档已覆盖 coordinator-runtime，需补充 relay 细节）
- [ ] Egress Bridge（Ticket + WebSocket）的完整生命周期

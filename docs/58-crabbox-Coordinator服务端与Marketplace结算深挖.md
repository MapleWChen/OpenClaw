---
title: Crabbox Coordinator服务端与Marketplace结算深挖
summary: Coordinator服务端运行时架构（Cloudflare Worker/Durable Object）、请求队列路由、Marketplace预览模式结算协议（quote/bidding/weighted routing）、Fast Snapshot Restore与Variant Selectors图像变体管理。
type: 方案
status: 有效
updated: 2026-08-30
---

# Crabbox Coordinator服务端与Marketplace结算深挖

## 一、Coordinator 服务端架构

### 1.1 部署模型

Crabbox Coordinator 是一个 **Cloudflare Worker + Durable Object** 服务，位于 `worker/src/coordinator-entry.ts` 和 `worker/src/coordinator-runtime.ts`。

**核心特性**：
- 单 Region 全局一致性（Durable Object 单线程 + `runExclusive`）
- WebSocket 支持（lease 实时事件、WebVNC、code agent、egress agent）
- 两种请求队列：`direct`（快速路径）和 `lifecycle`（串行化生命周期操作）

### 1.2 请求路由入口

```typescript
export async function routeCoordinatorRequest(
  request: Request,
  env: Env,
  fleetFetch: CoordinatorFetch,
  authContext: AuthRequestContext = {},
): Promise<Response>
```

**路由决策流程**：

1. **健康检查**：`GET /v1/health` → 直接返回 `{ ok: true, service: "crabbox-coordinator" }`
2. **根路径**：`GET /` → 302 到 `/portal`
3. **Portal 重定向**：`CRABBOX_PUBLIC_URL` 配置时，`/portal/*` 自动重定向到公共 URL
4. **认证分类**：
   - `/v1/auth/*`、`/portal/login` → 无认证
   - Pairing exchange、Device token → 特殊 origin 检查
   - Isolated code → 无认证 + body limit
   - WebSocket upgrades（WebVNC/code/egress/runtime-adapter）→ 无认证
   - Runtime adapter proxy → `CRABBOX_RUNTIME_ADAPTER_TOKEN` 认证
   - Portal + browser session → portal cookie 或 bearer token
5. **认证后**：`authenticatedCoordinatorRequest` → `requestWithAdminGrantVersion`

### 1.3 双请求队列模型

```typescript
export type CoordinatorRequestQueue = "direct" | "lifecycle";
```

**direct 队列**（并发处理）：
- 租约创建/心跳/释放（`/v1/leases/*`）
- 工作区操作（`/v1/workspaces`）
- 就绪池（`/v1/ready-pools`）
- 图像查询（`/v1/images` 除 promote/delete）
- 设备管理、pairing、device token
- Portal 页面、WebVNC bootstrap
- Adapter proxy

**lifecycle 队列**（串行化）：
- 图像 promote/delete（需要跨 provider I/O + 事务）
- 租约删除（需要清理 + 审计）
- Image catalog mutations

**设计意图**：将需要 provider I/O 的罕见 admin 调用与高频租约操作隔离，避免长生命周期操作阻塞实时租约管理。

### 1.4 Durable Object 运行时

```typescript
export class CloudflareCoordinatorRuntime implements CoordinatorRuntime {
  readonly storage: CoordinatorStorage;
  private readonly attachments = new WeakMap<WebSocket, unknown>();
  private exclusiveTail = Promise.resolve();
}
```

**核心抽象**：
- `CoordinatorStorage`：Durable Object storage 的包装，支持 `transaction`
- `runExclusive`：串行化执行屏障，保证同一 Durable Object 实例内的操作顺序
- `createWebSocketUpgrade`：创建 WebSocket 配对（101 Switching Protocols）
- `acceptWebSocket` / `acceptEphemeralWebSocket`：区分长连接和临时连接
- `take<T>`：原子取后删除（用于消息队列模式）

**WebSocket 分类**：
- `control` 附着：通过 `runExclusive` 串行化处理
- 其他附着：并行处理

### 1.5 认证体系

**多种认证方式**：
1. **Bearer Token**：`CRABBOX_ADMIN_TOKEN`、`CRABBOX_SHARED_TOKEN`、`CRABBOX_RUNTIME_ADAPTER_TOKEN`
2. **Portal Cookie**：`portalSessionCookieName` → 转为 Bearer token
3. **GitHub OAuth**：`/v1/auth/github/start` → `/v1/auth/github/callback`
4. **Device Token**：device management 专用
5. **Pairing Exchange**：设备配对临时认证

**AuthContext 注入**：
- `x-crabbox-auth`、`x-crabbox-admin`、`x-crabbox-owner`、`x-crabbox-org`
- `x-crabbox-github-login`、`x-crabbox-token-expires-at`

---

## 二、Marketplace 结算协议

### 2.1 状态模型

```typescript
export interface MarketplaceStatus {
  enabled: boolean;
  mode: "disabled" | "preview";
  currency: "USD";
  creditUnit: "usd";
  requireCreditsForLeases: boolean;
  supportedProviders: Provider[];
  features: {
    quotes: boolean;
    bidding: boolean;
    payments: boolean;      // 当前为 false
    creditLedger: boolean;  // 当前为 false
    leaseEnforcement: boolean; // 当前为 false
  };
  settlement: {
    paymentProvider: string;
    ledgerProvider: string;
    providerSettlement: "external";
  };
  decisionsRequired: string[];
}
```

**当前状态**：`preview` 模式，仅 quotes 和 bidding 功能可用，payments/creditLedger/leaseEnforcement 均未实现。

**未决决策**（代码中硬编码的待办项）：
1. 选择支付处理器和客户身份边界
2. 选择持久化信用账本和退款调整模型
3. 定义 provider 结算、税费、发票、拒付责任
4. 决定信用执行是 advisory 还是 mandatory for lease creation
5. 定义路由组（priority/weight/active/compatibility）
6. 决定未知定价数据是否阻断信用强制执行租约创建

### 2.2 Quote 请求与候选

```typescript
export interface MarketplaceQuoteRequest {
  provider?: Provider | "auto";
  providers?: string[];
  class?: string;
  serverType?: string;
  target?: TargetOS;
  ttlSeconds?: number;
  maxCredits?: number;
  strategy?: MarketplaceStrategy;
}
```

**策略**：
- `cheapest`：最低 credits 优先
- `balanced`：margin 和 credits 平衡
- `weighted`：同优先级 tier 内按 weight 分配流量
- `provider-default`：保持输入顺序

**候选生成**：
```typescript
function quoteCandidate(env, provider, target, className, serverType, ttlSeconds, maxCredits?)
```

**定价来源**（优先级从高到低）：
1. `marketplaceRateCard`（`CRABBOX_MARKETPLACE_RATE_CARD_JSON` env）
   - 支持通配符：`provider:*`、`*:serverType`、`*`
   - 支持对象格式：`{ costHourlyUSD, retailHourlyUSD, markupBps, priority, weight, enabled }`
2. `leaseCost` 基础成本（内部成本表）
3. `markupBps`（`CRABBOX_MARKETPLACE_MARKUP_BPS`，默认值从环境读取）

**成本计算**：
```
costHourlyUSD = rate?.costHourlyUSD ?? leaseCost.baseHourlyUSD
retailHourlyUSD = max(costHourlyUSD, costHourlyUSD * (1 + markupBps/10000))
estimatedCostUSD = (ttlSeconds / 3600) * costHourlyUSD
credits = (ttlSeconds / 3600) * retailHourlyUSD
marginUSD = credits - estimatedCostUSD
```

### 2.3 路由计划（Failover Ladder）

```typescript
export interface MarketplaceRouteTier {
  priority: number;
  active: boolean;  //  winning tier
  members: MarketplaceRouteTierMember[];
}
```

**构建逻辑**：
1. 可用候选按 `priority` 分组（高 priority = 高 failover 顺序）
2. 同 priority tier 内按 `weight` 降序排序
3. 使用 Largest-Remainder 分配（base 10000 份，按 weight 比例分配，余数给最大 fractional part）
4. `routeShare` 精确到 4 位小数，保证 sum to exactly 1.0

**示例**：3 个同 priority 候选，weight = [3, 2, 1]
- 总 weight = 6
- 分配：5000/3000/2000（精确）
- 若 weight = [1, 1, 1] → 3334/3333/3333（Largest-Remainder 修正）

### 2.4 Provider 允许列表

```typescript
function marketplaceProviders(env: Env): Provider[] {
  const configured = splitList(env.CRABBOX_MARKETPLACE_ALLOWED_PROVIDERS);
  if (configured.length === 0) return [...coordinatorProviders];
  return uniqueProviders(configured);
}
```

- 空 `CRABBOX_MARKETPLACE_ALLOWED_PROVIDERS` → 所有 coordinator providers
- 非空 → 仅允许列表中的 providers
- 显式请求的 provider 不在允许列表 → 报错 `invalid_provider`

---

## 三、Fast Snapshot Restore（FSR）

### 3.1 概念

AWS Fast Snapshot Restore（FSR）通过预初始化 EBS 快照的卷，将实例启动时间从数分钟降到数秒。

**Crabbox 中的用途**：
- 图像 promote 时可选启用 FSR
- 仅适用于 AWS provider
- 需要指定 Availability Zones

### 3.2 实现流程

```typescript
// 1. 检查 snapshot 存在
if ((image.snapshots ?? []).length === 0) {
  return json({ error: "image_snapshots_missing", ... }, { status: 409 });
}

// 2. 解析 AZ
const availabilityZones = fastSnapshotRestoreAZs(
  input.fastSnapshotRestoreAvailabilityZones, url, imageRegion, env
);

// 3. 启用 FSR
const fastSnapshotRestores = await provider.enableFastSnapshotRestore(
  image.snapshots ?? [],
  availabilityZones
);
```

**AZ 来源（优先级）**：
1. `fsrAz` 查询参数（逗号分隔）
2. `fastSnapshotRestoreAvailabilityZones` body 字段
3. `CRABBOX_AWS_FAST_SNAPSHOT_RESTORE_AZS` env
4. `CRABBOX_CAPACITY_AVAILABILITY_ZONES` env

### 3.3 CLI 支持

```go
// internal/cli/cli_kong.go
FSRStatus imageFSRStatusKongCmd `cmd:"" name:"fsr-status" help:"Show AWS Fast Snapshot Restore status for an image."`
```

CLI 提供 `crabbox image fsr-status` 命令查询图像的 FSR 状态。

### 3.4 状态查询

```typescript
async fastSnapshotRestoreForImage(imageID, metadata, url): Promise<...> {
  const snapshots = image.snapshots ?? [];
  const availabilityZones = fastSnapshotRestoreStatusAZs(url, image.region);
  const fastSnapshotRestores = await provider.fastSnapshotRestoreStatus(
    snapshots, availabilityZones
  );
  return { image: { ...image, fastSnapshotRestores }, fastSnapshotRestores };
}
```

---

## 四、Image Variant Selectors

### 4.1 概念

Variant Selectors 允许在图像 catalog 中定义**精确匹配的变体**，用于区分同一基础镜像的不同 SDK/Runtime 版本组合。

```typescript
export interface ImageVariantSelectors {
  sdks?: Record<string, string>;      // { "xcode": "15.0", "android": "34" }
  runtimes?: Record<string, string>;  // { "node": "20", "python": "3.12" }
}
```

### 4.2 catalogOnly 模式

```typescript
const catalogOnly = boolFromUnknown(url.searchParams.get("catalogOnly") ?? input.catalogOnly);
if (catalogOnly && !variantSelectors) {
  return json({ error: "catalog_only_variant_selectors_required", ... }, { status: 400 });
}
if (!catalogOnly && variantSelectors) {
  return json({ error: "variant_selectors_require_catalog_only", ... }, { status: 400 });
}
```

**约束**：Variant Selectors 仅在 `catalogOnly=true` 时允许使用，普通 promote 不能携带 variantSelectors。

### 4.3 存储结构

```typescript
// catalog-only 变体存储
await transaction.put(promotedAWSImageVariantKey(next), next);

// 普通 catalog
await transaction.put(promotedAWSImageCatalogKey(next), next);

// 默认 Linux OS 镜像
await transaction.put(promotedAWSLinuxOSImageKey(next), next);

// 主镜像（覆盖写）
await transaction.put(promotedAWSImageKey(next), next);
```

### 4.4 选择逻辑

```typescript
private async promotedImage(config: LeaseConfig): Promise<PromotedImageRecord | undefined> {
  const [selected, catalog, variants] = await Promise.all([
    this.storage.get<PromotedImageRecord>(promotedAWSImageKey(imageScope)),  // 主镜像
    this.storage.list<PromotedImageRecord>({ prefix: promotedAWSImageCatalogPrefix(imageScope) }), // catalog
    this.storage.list<PromotedImageRecord>({ prefix: promotedAWSImageVariantPrefix(imageScope) }), // variants
  ]);
  
  const candidates = [
    ...[selected, ...catalog.values()].map(image => ({ image, variant: false })),
    ...[...variants.values()].map(image => ({ image, variant: true })),
  ];
  
  return candidates
    .filter(({ image }) => imageSatisfiesRequirements(image.capabilities, config.imageRequirements))
    .filter(({ image, variant }) => !variant || catalogOnlyImageRequested(image.variantSelectors, config.imageRequirements))
    .toSorted((left, right) =>
      right.image.promotedAt.localeCompare(left.image.promotedAt) ||
      left.image.id.localeCompare(right.image.id)
    )[0]?.image;
}
```

**选择优先级**：
1. 满足 `imageRequirements`（capabilities 匹配）
2. 如果请求了 variant selectors（通过 `imageRequirements.sdks/runtimes` 精确匹配），只选择 `variant: true` 的变体
3. 按 `promotedAt` 降序（最新优先）
4. 同时间戳按 `id` 升序

### 4.5 variantSelectors 与 imageRequirements 的关联

```typescript
export function catalogOnlyImageRequested(
  selectors: ImageVariantSelectors | undefined,
  requirements: ImageRequirements,
): boolean {
  return (
    Object.entries(selectors?.sdks ?? {}).some(([name, version]) => {
      const requested = requirements.sdks?.[name];
      return requested !== undefined && version === requested;
    }) ||
    Object.entries(selectors?.runtimes ?? {}).some(([name, version]) => {
      const requested = requirements.runtimes?.[name];
      return requested !== undefined && version === requested;
    })
  );
}
```

**关键洞察**：variant selector 的 `sdks/runtimes` 与 `imageRequirements` 的 `sdks/runtimes` 做精确匹配（`===`），不是范围比较。这意味着：
- 如果 variant selector 定义了 `xcode: "15.0"`，则只有 `imageRequirements.sdks.xcode === "15.0"` 的请求才会选择该变体
- 版本范围匹配由 `imageSatisfiesRequirements` 处理（`versionAtLeast`）

---

## 五、完整数据流示例

### 5.1 图像 Promote + FSR + Variant

```
1. POST /v1/images/{id}/promote
   Body: {
     "target": "linux",
     "os": "ubuntu:24.04",
     "serverType": "beast",
     "catalogOnly": true,
     "variantSelectors": { "sdks": { "xcode": "15.0" } },
     "fastSnapshotRestore": true,
     "fastSnapshotRestoreAvailabilityZones": ["us-east-1a", "us-east-1b"]
   }

2. Coordinator 验证：
   - catalogOnly=true → variantSelectors 必填
   - FSR=true → AZ 必填
   - target=linux → os 可选（默认 ubuntu:24.04）

3. AWSProvider.promoteImage():
   a. 获取当前镜像 + 已有 promoted 记录
   b. 合并 capabilities（新旧 merge，保留旧值）
   c. 调用 AWS enableFastSnapshotRestore(snapshots, AZs)
   d. 事务存储：
      - 删除旧 variant 记录
      - 写入新 variant 记录（catalogOnly=true, variantSelectors）
      - 写入 catalog 记录
      - 写入主镜像记录
   e. 返回 promoted image

4. 后续 Lease 创建：
   a. 用户请求 imageRequirements: { sdks: { xcode: "15.0" } }
   b. promotedImage() 查询主镜像 + catalog + variants
   c. catalogOnlyImageRequested(variantSelectors, requirements) → true
   d. 仅筛选 variant: true 的候选
   e. 匹配到 xcode: "15.0" 的变体
```

### 5.2 Marketplace Quote Flow

```
1. POST /v1/marketplace/quote
   Body: {
     "provider": "auto",
     "class": "beast",
     "target": "linux",
     "ttlSeconds": 3600,
     "strategy": "weighted"
   }

2. marketplaceQuote():
   a. 获取 supportedProviders
   b. 对每个 provider 调用 quoteCandidate()
      - 查 marketplaceRateCard → costHourlyUSD, retailHourlyUSD, markupBps
      - 回退到 leaseCost() → baseHourlyUSD
      - 计算 credits, margin, priority, weight
      - 检查 providerSupportsTarget()
   c. 按 strategy 排序候选
   d. 选择第一个 available 的候选
   e. 构建 routingPlan（weighted strategy）

3. 返回 MarketplaceQuote：
   {
     id: "mq_1a2b3c4d",
     strategy: "weighted",
     selected: { provider: "aws", costHourlyUSD: 1.50, credits: 2.00, priority: 10, weight: 3 },
     routingPlan: [
       { priority: 10, active: true, members: [
         { provider: "aws", weight: 3, routeShare: 0.5 },
         { provider: "gcp", weight: 2, routeShare: 0.3333 },
         { provider: "azure", weight: 1, routeShare: 0.1667 }
       ]}
     ],
     warnings: ["preview quote only..."]
   }
```

---

## 六、关键设计决策

| 决策 | 理由 |
|------|------|
| Coordinator 部署为 Cloudflare Worker + Durable Object | 利用 CF 全球边缘 + DO 单线程一致性，避免自建状态管理 |
| 双请求队列（direct/lifecycle） | 隔离高频租约操作与低频生命周期 admin 操作，防止 I/O 阻塞实时路径 |
| Marketplace 仅 preview 模式 | payments/creditLedger 涉及真实资金，需明确法律/财务边界后再上线 |
| FSR 仅 AWS | 其他 provider 无等效的预初始化卷机制 |
| Variant Selectors 仅 catalogOnly | 普通 promote 应该是"最新通用镜像"，变体选择通过 catalog 路由实现 |
| Largest-Remainder 分配 | 保证 weighted strategy 的 routeShare 精确 sum to 1.0，避免浮点漂移 |
| 成本 + markup 分离 | costHourlyUSD 用于内部核算，retailHourlyUSD 用于客户计费，markupBps 可动态调整 |

---

## 七、与南模生物场景的关联

| 功能 | 适用场景 | 建议 |
|------|---------|------|
| Marketplace quote | 多云成本优化（AWS/GCP/Azure 比价） | 可用于内部资源成本可视化，暂不启用 payments |
| FSR | macOS CI/CD 镜像加速启动 | 南模 macOS 构建节点可启用，减少排队时间 |
| Variant Selectors | 多版本 SDK 并行测试（如 Xcode 15/16） | CI 矩阵测试时可按 variant selector 选择对应镜像 |
| Coordinator 双队列 | 高并发租约创建 + 后台 admin 操作 | 当前已内建，无需额外配置 |

---

## 八、源码路径索引

| 文件 | 行数 | 核心内容 |
|------|------|---------|
| `worker/src/coordinator-entry.ts` | 448 | 请求路由、认证分类、Portal 重定向 |
| `worker/src/coordinator-runtime.ts` | 336 | Cloudflare DO 运行时、WebSocket、runExclusive |
| `worker/src/marketplace.ts` | 662 | 结算协议、quote/bidding/weighted routing、rate card |
| `worker/src/fleet.ts` | 25583 | AWS provider、FSR、promoteImage、variant selectors |
| `worker/src/image-capabilities.ts` | 216 | ImageCapabilities/Requirements/VariantSelectors 规范化 |
| `worker/src/usage.ts` | - | leaseCost 基础成本计算 |
| `internal/cli/cli_kong.go` | - | FSR CLI 命令注册 |
| `internal/cli/coordinator.go` | - | Coordinator 客户端交互 |

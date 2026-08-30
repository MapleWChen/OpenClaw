---
title: Crabbox Worker完整实现
summary: 对 Crabbox CLI 中 Worker 层的完整实现分析，包含 Cloudflare Worker + Durable Object 架构、FleetCoordinator、路由系统、认证与 WebSocket 管理等核心细节。
type: 报告
status: 有效
updated: 2026-08-30
---

# Crabbox Worker完整实现

## 一、架构概览

```typescript
export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    return routeCoordinatorRequest(request, env, async (fleetRequest) => {
      const id = env.FLEET.idFromName("default");
      return env.FLEET.get(id).fetch(fleetRequest);
    });
  },

  async scheduled(_controller: ScheduledController, env: Env, ctx: ExecutionContext): Promise<void> {
    const id = env.FLEET.idFromName("default");
    ctx.waitUntil(
      requestWithAdminGrantVersion(
        new Request("https://crabbox.internal/v1/internal/scheduled", { method: "POST" }),
        env,
      ).then((request) => env.FLEET.get(id).fetch(request)),
    );
  },
};
```

**核心架构**：
- **Cloudflare Worker**：边缘计算层，处理 HTTP 请求路由
- **Durable Object (FLEET)**：有状态计算层，维护 lease、run、WebSocket 连接
- **FleetCoordinator**：核心协调器，管理所有租约和运行时连接

---

## 二、核心组件

### 2.1 FleetCoordinator

```typescript
export class FleetCoordinator {
  private readonly webVNCAgents = new Map<string, Map<string, WebSocket>>();
  private readonly webVNCAgentCapabilities = new Map<string, Map<string, Set<string>>>();
  private readonly webVNCViewers = new Map<string, Map<string, WebVNCViewerSession>>();
  private readonly codeAgents = new Map<string, WebSocket>();
  private readonly codeViewers = new Map<string, WebSocket>();
  private readonly egressHosts = new Map<string, WebSocket>();
  private readonly egressClients = new Map<string, WebSocket>();
  private readonly runtimeAdapterAgents = new Map<string, WebSocket>();
  private readonly controlSockets = new Map<string, WebSocket>();
  private readonly workspaceTerminals = new Map<string, Set<WebSocket>>();
  private readonly bridgeTickets: BridgeTickets;
  private readonly webVNCCredentialHandoffs: WebVNCCredentialHandoffs;
}
```

**关键数据结构**：
- WebVNC agent/viewer 映射
- Code agent/viewer 映射
- Egress host/client 映射
- Runtime adapter agent 映射
- Control socket 映射
- Workspace terminal 映射
- Bridge tickets（票据系统）
- WebVNC credential handoffs（凭据交接）

### 2.2 CloudflareCoordinatorRuntime

```typescript
export class CloudflareCoordinatorRuntime implements CoordinatorRuntime {
  readonly storage: CoordinatorStorage;
  private readonly attachments = new WeakMap<WebSocket, unknown>();
  private exclusiveTail = Promise.resolve();

  async runExclusive<T>(callback: () => Promise<T>): Promise<T> {
    const predecessor = this.exclusiveTail;
    let release!: () => void;
    this.exclusiveTail = new Promise<void>((resolve) => { release = resolve; });
    await predecessor;
    try { return await callback(); } finally { release(); }
  }
}
```

提供 Durable Object 的存储和 WebSocket 管理抽象。

---

## 三、路由系统

### 3.1 请求分发

```typescript
async fetch(request: Request): Promise<Response> {
  const parts = pathParts(request);
  const method = request.method.toUpperCase();
  
  // 健康检查
  if (method === "GET" && parts.join("/") === "v1/health") { ... }
  
  // 定时任务
  if (method === "POST" && parts.join("/") === "v1/internal/scheduled") { ... }
  
  // OAuth
  if (parts[0] === "v1" && parts[1] === "auth" && parts[2] === "github") { ... }
  
  // Portal
  if (parts[0] === "portal") { return await this.portalRoute(request, parts); }
  
  // Pool
  if (method === "GET" && parts.join("/") === "v1/pool") { ... }
  
  // Ready Pools
  if (parts[0] === "v1" && parts[1] === "ready-pools") { ... }
  
  // Usage
  if (method === "GET" && parts.join("/") === "v1/usage") { ... }
  
  // Marketplace
  if (method === "GET" && parts.join("/") === "v1/marketplace/status") { ... }
  
  // Pairing/Devices
  if (method === "POST" && parts.join("/") === "v1/pairing/grants") { ... }
  
  // Providers
  if (parts[0] === "v1" && parts[1] === "providers" && parts[3] === "readiness") { ... }
  
  // Control
  if (method === "GET" && parts.join("/") === "v1/control") { ... }
  
  // Admin
  if (method === "GET" && parts.join("/") === "v1/admin/leases") { ... }
  
  // Runs
  if (method === "GET" && parts.join("/") === "v1/runs") { ... }
  
  // Images
  if (method === "POST" && parts.join("/") === "v1/images") { ... }
  
  // Leases
  if (method === "GET" && parts.join("/") === "v1/leases") { ... }
  if (method === "POST" && parts.join("/") === "v1/leases") { ... }
  
  // Workspaces
  if (method === "POST" && parts.join("/") === "v1/workspaces") { ... }
  
  // Adapters
  if (parts[0] === "v1" && parts[1] === "adapters" && parts[2]) { ... }
  
  // Egress
  if (parts[0] === "v1" && parts[1] === "leases" && parts[3] === "egress") { ... }
  
  // WebVNC
  if (parts[0] === "v1" && parts[1] === "leases" && parts[3] === "webvnc") { ... }
  
  // Code
  if (parts[0] === "v1" && parts[1] === "leases" && parts[3] === "code") { ... }
  
  // 404
  return json({ error: "not_found" }, { status: 404 });
}
```

### 3.2 请求队列

```typescript
export function coordinatorRequestQueue(request: Request): CoordinatorRequestQueue {
  // 根据路径和方法判断请求队列
  // "direct" - 直接处理
  // "lifecycle" - 生命周期队列（串行化）
}
```

关键生命周期队列路由：
- `POST /v1/leases` → direct
- `PUT /v1/leases/:id` → direct
- `POST /v1/leases/:id/release` → direct
- `POST /v1/images` → lifecycle（串行化）
- `POST /v1/admin/leases` → lifecycle

---

## 四、认证系统

### 4.1 多层认证

```typescript
export async function authenticateRequest(request: Request, env: Env): Promise<AuthContext | null> {
  // 1. Bearer Token
  // 2. Device Token
  // 3. GitHub OAuth
  // 4. Proxy Token
}
```

**认证层级**：
1. **Bearer Token**：`CRABBOX_ADMIN_TOKEN`、`CRABBOX_SHARED_TOKEN`
2. **Device Token**：设备配对 token
3. **GitHub OAuth**：GitHub 用户认证
4. **Proxy Token**：受信任代理

### 4.2 GitHub 会员验证

```typescript
async function requireFreshGitHubMembership(
  identity: GitHubMembershipIdentity,
  env: GitHubMembershipEnv,
  policy: GitHubMembershipPolicy,
): Promise<void> {
  // 验证 GitHub 组织会员资格
}
```

### 4.3 Device 配对

```typescript
// 创建配对授权
private async createPairingGrant(request: Request): Promise<Response> {
  const credentials = await newPairingGrant();
  // 存储 grant hash
}

// 交换设备 token
private async exchangePairingGrant(request: Request): Promise<Response> {
  const credentials = await newDeviceToken();
  // 存储 device token
}
```

---

## 五、WebSocket 管理

### 5.1 Bridge Attachments

```typescript
type BridgeAttachment =
  | { kind: "webvnc-agent"; leaseID: string; id: string; capabilities: Set<string>; ... }
  | { kind: "webvnc-viewer"; leaseID: string; id: string; agentID: string; ... }
  | { kind: "code-agent"; leaseID: string; ... }
  | { kind: "code-viewer"; leaseID: string; id: string; ... }
  | { kind: "egress-host"; leaseID: string; sessionID: string; ... }
  | { kind: "egress-client"; leaseID: string; sessionID: string; ... }
  | { kind: "runtime-adapter-agent"; adapterID: string; ... }
  | { kind: "control"; clientID: string; ... };
```

### 5.2 Bridge Tickets

```typescript
export class BridgeTickets {
  // 票据生命周期管理
  // - 创建票据
  // - 验证票据
  // - 消费票据
}
```

### 5.3 Runtime Adapter Relay

```typescript
interface RuntimeAdapterPendingRequest {
  adapterID: string;
  owner: string;
  org: string;
  dispatched: boolean;
  clientSettled: boolean;
  resolve: (result: RuntimeAdapterRelayResult) => void;
  timeout: ReturnType<typeof setTimeout>;
  signal: AbortSignal;
  abortHandler: () => void;
}
```

---

## 六、维护任务

### 6.1 定时任务

```typescript
async scheduled(_controller: ScheduledController, env: Env, ctx: ExecutionContext): Promise<void> {
  // 触发定时维护
}
```

### 6.2 Orphan Sweep

```typescript
interface AWSOrphanSweepConfig {
  enabled: boolean;
  deleteEnabled: boolean;
  macHostReleaseEnabled: boolean;
  intervalSeconds: number;
  graceSeconds: number;
  regions: string[];
}

interface AzureOrphanSweepConfig {
  enabled: boolean;
  deleteEnabled: boolean;
  intervalSeconds: number;
  graceSeconds: number;
  regions: string[];
}
```

定期扫描并清理孤儿资源：
- AWS 实例和 Mac 主机
- Azure 实例

### 6.3 Lease Cleanup

```typescript
const leaseCleanupRetryDelayMs = 5 * 60 * 1000;
const leaseCleanupClaimStaleMs = 30 * 60 * 1000;
const leaseCleanupBatchSize = 16;
```

定期清理过期 lease：
- 重试延迟：5 分钟
- 陈旧阈值：30 分钟
- 批次大小：16

### 6.4 Run Prune

```typescript
const defaultTerminalRunRetentionDays = 30;
const runPruneCursorKey = "maintenance:run-prune-cursor";
const terminalRunPruneBatchSize = 16;
```

定期清理过期 run 记录：
- 保留期：30 天
- 批次大小：16

---

## 七、安全设计

### 7.1 敏感信息脱敏

```typescript
function coordinatorDiagnosticSecrets(env: Env): Array<string | undefined> {
  return [
    ...coordinatorProviderRegistry.flatMap((provider) =>
      provider.requiredSecrets.map((name) => env[name]),
    ),
    env.AWS_SESSION_TOKEN,
    env.CRABBOX_RUNTIME_ADAPTER_TOKEN,
    env.CRABBOX_SHARED_TOKEN,
    env.CRABBOX_ADMIN_TOKEN,
    env.CRABBOX_SESSION_SECRET,
    env.CRABBOX_GITHUB_CLIENT_SECRET,
    env.CRABBOX_WORKSPACE_SSH_PRIVATE_KEY,
    env.CRABBOX_TRUSTED_PROXY_SECRET,
    env.CRABBOX_TAILSCALE_CLIENT_SECRET,
    env.CRABBOX_ARTIFACTS_ACCESS_KEY_ID,
    env.CRABBOX_ARTIFACTS_SECRET_ACCESS_KEY,
    env.CRABBOX_ARTIFACTS_SESSION_TOKEN,
  ];
}
```

### 7.2 权限控制

```typescript
const adminGrantRevalidationIntervalMs = 1_000;
const userGrantRevalidationIntervalMs = 1_000;
const deviceMembershipCacheTTLMS = 60_000;
```

Admin grant 和 user grant 定期重新验证（1 秒间隔）。

### 7.3 设备限制

```typescript
const maxDeviceTokensPerOwner = 1024;
const maxPairingGrantsPerOwner = 1024;
```

每个用户最多 1024 个设备 token 和 1024 个配对授权。

---

## 八、核心功能模块

### 8.1 Lease 管理

- 创建 lease（支持 capability-aware）
- 查询 lease
- 释放 lease
- 心跳续期
- Tailscale 元数据更新

### 8.2 Run 管理

- 创建 run
- 查询 run
- 流式日志
- Run 事件记录
- Run telemetry

### 8.3 Image 管理

- 创建 image
- 查询 image
- 推广 image（promote）
- 镜像能力匹配

### 8.4 Marketplace

- 报价查询
- 状态查询

### 8.5 Portal

- 用户登录/登出
- Lease 详情
- Run 详情
- Mac Host 详情
- 外部 Runner 详情
- VNC 查看
- Code 查看

---

## 九、与 Coordinator 对比

| 维度 | FleetCoordinator | Coordinator |
|------|------------------|-------------|
| 运行环境 | Cloudflare Durable Object | 独立服务 |
| 存储 | Durable Object Storage | 外部数据库 |
| WebSocket | 原生支持 | 需要适配 |
| 定时任务 | `scheduled` 事件 | Cron |
| 扩展性 | 单 DO 实例 | 多实例集群 |
| 状态持久化 | 自动快照 | 需手动管理 |

---

## 十、可二次开发点

| 方向 | 说明 |
|------|------|
| **新 Provider** | 在 `coordinatorProviderRegistry` 注册新 provider |
| **新 Bridge 类型** | 扩展 `BridgeAttachment` 类型 |
| **新 Portal 页面** | 添加新的 portal 路由 |
| **新 Admin API** | 添加新的 admin 路由 |
| **新维护任务** | 扩展 `scheduledMaintenance` |
| **新认证方式** | 扩展 `authenticateRequest` |
| **新 Workspace 类型** | 扩展 workspace 管理 |
| **新 Runtime Adapter** | 扩展 runtime adapter 支持 |

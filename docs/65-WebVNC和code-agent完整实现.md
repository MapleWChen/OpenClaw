---
title: WebVNC和code-agent完整实现深挖
summary: 对 Crabbox Worker 中 WebVNC 远程桌面和 code-agent 代码代理的完整实现分析，包含 Ticket 机制、WebSocket 双工通信、认证授权、控制权转移等核心流程。
type: 报告
status: 有效
updated: 2026-08-30
---

# WebVNC和code-agent完整实现深挖

## 一、整体架构概览

WebVNC 和 code-agent 是 Crabbox Worker 提供的两类**Bridge Agent**（桥接代理），分别面向远程桌面控制和代码编辑器代理场景。两者共享同一套 **Bridge Ticket 基础设施**，通过 WebSocket 与外部 Agent 建立持久连接，再由前端通过 HTTP/WebSocket 与 Coordinator 交互，实现"浏览器 → Coordinator → Agent → 目标环境"的多层转发。

```
┌─────────────┐     HTTP/WS      ┌──────────────────┐     WebSocket     ┌─────────────┐
│   浏览器     │ ───────────────▶ │   Coordinator    │ ◀─────────────── │   Agent      │
│  (WebVNC)   │                  │   (Worker DO)    │                  │ (VNC/Code)   │
└─────────────┘                  └──────────────────┘                  └─────────────┘
```

**核心子模块：**
- **Bridge Tickets**：Ticket 的创建、消费、清理（`bridge-tickets.ts`）
- **WebVNC Agent/Viewer**：VNC daemon 桥接与浏览器 viewer 会话管理
- **Code Agent/Portal**：代码编辑器代理与会话隔离
- **凭据 Handoff**：VNC 用户名密码的安全传递机制

---

## 二、Bridge Tickets 基础设施

### 2.1 Ticket 类型与策略

四种 Ticket 共享同一套 `BridgeTickets` 类，通过 `ticketPolicies` 区分：

| Ticket Kind | Namespace | Token 前缀 | 格式正则 | TTL |
|-------------|-----------|------------|----------|-----|
| `webvnc-agent` | `webvnc-ticket:` | `wvnc_` | `wvnc_[a-f0-9]{32}` | 120s |
| `code-agent` | `code-ticket:` | `code_` | `code_[a-f0-9]{32}` | 120s |
| `egress-host` | `egress-ticket:` | `egress_` | `egress_[a-f0-9]{32}` | 120s |
| `egress-client` | `egress-ticket:` | `egress_` | `egress_[a-f0-9]{32}` | 120s |

### 2.2 核心流程

```typescript
// 创建流程
async create(kind, prepare(now)) → 
  1. cleanupExpired(namespace)
  2. prepare(now) 获取 BridgeTicketInput
  3. crypto.getRandomValues(16 bytes) 生成 token
  4. storage.put(namespace + ticket, record)
  5. 返回 ticket

// 消费流程
async consumeAndUse(kind, value, identifier, use) →
  1. withLock 全局锁（避免并发消费）
  2. validBridgeTicket 格式校验
  3. storage.get 读取 ticket
  4. 过期/租约不匹配 → invalid/not_found
  5. currentTicket 校验 grant 有效性
  6. storage.delete 删除 ticket（一次性）
  7. use(result) 回调处理
```

**关键设计：**
- **一次性消费**：ticket 被消费后立即从 storage 删除
- **租约绑定**：消费时校验 ticket 中的 leaseID 与当前请求的 identifier 是否匹配
- **Grant 有效性检查**：通过 `currentTicket` 回调重新验证 GitHub/shared/bearer grant 是否仍然有效
- **锁机制**：`withLock` 确保从 storage 读取到删除的原子性，防止并发请求重复消费

---

## 三、WebVNC 完整实现

### 3.1 核心数据结构

```typescript
// Viewer Ticket（HTTP 兑换 Session 的凭证）
interface WebVNCPortalViewerTicketRecord {
  ticket: string;           // wvnc_xxx
  leaseID: string;
  auth: "github" | "bearer";
  admin?: boolean;
  owner: string;
  org: string;
  sharedTokenHash?: string;
  portalSessionHash?: string;
  githubGrant?: GitHubUserGrant;
  credentialHandoffTicket?: string;  // 凭据传递 ticket
  takeControl?: boolean;              // 是否带控制权
  createdAt: string;
  expiresAt: string;         // TTL 120s
  viewerExpiresAt?: string;  // 跟随 token 过期时间
}

// Viewer Session（Cookie 标识的登录态）
interface WebVNCPortalViewerSessionRecord {
  session: string;           // 随机 session ID
  leaseID: string;
  auth: ticket.auth;
  admin?: boolean;
  owner: string;
  org: string;
  // ... 同 ticket 的 grant 字段
  credentialHandoffTicket?: string;
  credentialStorageID?: string;
  takeControl?: boolean;
  createdAt: string;
  expiresAt: string;
}
```

### 3.2 WebVNC 端点路由

| 端点 | 方法 | 功能 |
|------|------|------|
| `/v1/leases/{id}/vnc/ticket` | POST | 创建 WebVNC viewer ticket |
| `/v1/leases/{id}/vnc/agent` | POST (WS upgrade) | 建立 Agent WebSocket 连接 |
| `/portal/leases/{id}/vnc` | GET | 浏览器 Viewer 入口（302 跳转到 session） |
| `/portal/leases/{id}/vnc/status` | GET | 查询 WebVNC 状态（连接数、控制者等） |
| `/portal/leases/{id}/vnc/take-control` | POST | 请求控制权 |
| `/portal/leases/{id}/vnc/theme` | POST | 切换桌面主题（light/dark） |
| `/portal/leases/{id}/vnc/reset` | POST | 重置 WebVNC 连接 |
| `/portal/leases/{id}/vnc/credentials` | POST | 凭据 handoff（提供/消费） |

### 3.3 核心流程详解

#### 3.3.1 创建 Viewer Ticket（createWebVNCPortalViewerBootstrap）

1. 请求携带 `x-crabbox-auth: bearer` 头
2. 解析 identifier，resolve lease
3. 检查 lease 是否满足 WebVNC 条件（`webVNCLeaseError`）
4. 验证 bridge grant（GitHub/session 有效性）
5. 可选读取 `credentialHandoffTicket` 和 `takeControl` 参数
6. 生成 `wvnc_` 前缀的 32 位 hex token
7. 写入 storage，TTL 120s
8. 返回 ticket + leaseID + expiresAt

#### 3.3.2 兑换 Session（bootstrapWebVNCPortalViewer）

1. 接收 `application/x-www-form-urlencoded` 格式的 `ticket` 参数
2. 调用 `consumeWebVNCPortalViewerTicket` 原子性消费 ticket
3. 创建 `WebVNCPortalViewerSessionRecord`：
   - 复制 ticket 中的授权信息
   - 如有 credentialHandoffTicket，生成 `credentialStorageID`
   - 计算 expiresAt（取 token 过期时间与默认 TTL 的较小值）
4. 写入 storage
5. 返回 HTML 页面，通过 JavaScript `location.replace` 重定向到 `/portal/leases/{id}/vnc`
6. 设置 `crabbox_webvnc_session` Cookie

#### 3.3.3 凭据 Handoff（webVNCCredentialHandoff）

**问题**：VNC 凭据（用户名/密码）不能通过前端 URL 传递，需要安全机制。

**方案**：
1. 管理员通过 `/portal/leases/{id}/vnc/credentials` POST `{username, password}`
2. Coordinator 调用 `webVNCCredentialHandoffs.issue(leaseID, {username, password})` 生成 handoff ticket
3. Viewer 通过 `credentialHandoffTicket` 参数在创建 ticket 时传入
4. 消费时，`consumeWebVNCPortalViewerCredentials` 从 session 中提取 handoff ticket 并消费
5. 返回 `{username, password}` 给前端

**Portal 路径特殊处理**：Portal 模式下，前端直接通过 `/portal/leases/{id}/vnc/credentials` POST `{ticket}` 来消费 handoff，无需通过 session 中间层。

#### 3.3.4 控制权管理（webVNCTakeControl）

```typescript
private async webVNCTakeControl(request, identifier): Promise<Response> {
  const viewerID = input.viewerID;
  const viewer = this.webVNCViewers.get(lease.id)?.get(viewerID);
  // 必须 viewer 已连接
  this.webVNCControllers.set(lease.id, viewerID);
  // 记录事件
  this.recordWebVNCEvent(lease.id, "control_taken", `${viewer.label} took control`);
}
```

- **单一控制者**：`webVNCControllers` Map 存储当前控制者
- **事件日志**：`webVNCEvents` 记录控制权变更历史

#### 3.3.5 主题切换（webVNCTheme）

- 仅当前控制者或 lease manager 可切换
- 通过 WebSocket 发送 `{type: "desktop_theme", theme}` 消息给 Agent
- Agent 需声明支持 `desktop_theme` capability

### 3.4 Agent WebSocket 管理

**WebVNC Agent 连接建立**（`webVNCAgent` 端点）：
1. 请求携带 `code_` 或 `wvnc_` ticket
2. `createAgentBridgeTicket` 消费 ticket，验证 lease 可用性
3. 关闭同 lease 已有 agent 连接（`closeSocket(old, 1012, "replaced")`）
4. 创建 WebSocket upgrade
5. `acceptBridgeWebSocket` 注册 attachment（`kind: "webvnc-agent"`）
6. Agent 连接后可通过 `webVNCBridgeCommand` 获取启动命令

**Viewer WebSocket 连接**（`webVNCViewerSession` 验证后）：
1. 前端 WebSocket 携带 `crabbox_webvnc_session` Cookie
2. Coordinator 验证 session 有效性
3. 注册到 `webVNCViewers` Map，关联到具体 agent
4. 消息通过 `webVNCPending` 路由到对应 agent

---

## 四、code-agent 完整实现

### 4.1 核心数据结构

```typescript
// Code Agent Ticket（与 WebVNC 共享结构）
interface LeaseBridgeTicketRecord {
  ticket: string;           // code_xxx
  leaseID: string;
  auth: "github" | "bearer";
  admin?: boolean;
  owner: string;
  org: string;
  // ... grant 字段
  createdAt: string;
  expiresAt: string;
}

// Code Viewer Session（隔离的代码查看会话）
interface CodeViewerSessionRecord {
  session: string;
  leaseID: string;
  auth: "github" | "bearer";
  admin?: boolean;
  owner: string;
  org: string;
  // ... grant 字段
  createdAt: string;
  expiresAt: string;
}
```

### 4.2 code-agent 端点路由

| 端点 | 方法 | 功能 |
|------|------|------|
| `/v1/leases/{id}/code/ticket` | POST | 创建 code-agent bridge ticket |
| `/v1/leases/{id}/code/agent` | POST (WS upgrade) | 建立 Agent WebSocket |
| `/portal/leases/{id}/code/*` | GET/POST | 代码查看器代理（隔离模式） |

### 4.3 核心流程

#### 4.3.1 创建 Ticket → 建立 Agent 连接

```typescript
// 路由
if (parts[3] === "code" && parts[4] === "ticket") {
  return await this.createAgentBridgeTicket(request, parts[2], "code-agent");
}

// codeAgent 处理
private async codeAgent(request, identifier): Promise<Response> {
  return await this.bridgeTickets.consumeAndUse(
    "code-agent",
    bridgeTicketFromRequest(request, this.env),
    identifier,
    async (consumed) => {
      // 验证 lease 可用性（codeLeaseError）
      // 创建 WebSocket upgrade
      // 关闭旧 code agent
      this.clearCodeLease(lease.id);
      this.codeAgents.set(lease.id, agent);
      // 注册 attachment
      this.acceptBridgeWebSocket(agent, {
        ...leaseBridgeTicketPrincipal(ticket),
        kind: "code-agent",
        leaseID: lease.id,
      });
      return upgrade.response;
    }
  );
}
```

#### 4.3.2 Code Portal Proxy

代码查看器通过 `/portal/leases/{id}/code/*` 访问，支持**隔离模式**（isolated）：

1. **隔离模式检测**：`isIsolatedCodeRequest` 检查是否携带有效 viewer session
2. **Session 验证**：`codeViewerSession` 从 Cookie 提取 session，验证有效性
3. **Origin 检查**：`isolatedCodeRequestOriginAllowed` 验证请求来源
4. **请求转发**：
   - 非隔离模式：302 重定向到 isolated origin（需配置 `CRABBOX_CODE_ORIGIN_TEMPLATE`）
   - 隔离模式：通过 code-agent WebSocket 转发到 Agent

**健康检查端点**：`/portal/leases/{id}/code/health` 用于检测 code-agent 连接状态。

---

## 五、安全模型

### 5.1 多层认证

```
┌──────────────────────────────────────────────────────┐
│ Layer 1: Bearer Token 认证（API Key / Service Token） │
├──────────────────────────────────────────────────────┤
│ Layer 2: GitHub OAuth 会话（user session）            │
├──────────────────────────────────────────────────────┤
│ Layer 3: Bridge Ticket（短期凭证，120s TTL）           │
├──────────────────────────────────────────────────────┤
│ Layer 4: Session Cookie（浏览器会话态）                │
└──────────────────────────────────────────────────────┘
```

### 5.2 授权检查点

| 检查点 | 位置 | 逻辑 |
|--------|------|------|
| `webVNCLeaseError` | 每个操作前 | 检查 lease 是否支持 WebVNC |
| `codeLeaseError` | 每个操作前 | 检查 lease 是否支持 code-agent |
| `leaseManageableByRequest` | 管理操作 | 检查请求者是否有 lease 管理权限 |
| `leaseViewerAuthorized` | Viewer 连接 | 检查请求者是否有 lease 查看权限 |
| `currentWebVNCPortalViewerGrant` | Session 验证 | 重新验证 grant 有效性 |
| `currentBridgeRecipient` | Agent 路由 | 确保 agent 身份与 attachment 一致 |

### 5.3 隔离与来源控制

- **Portal 隔离**：Portal 请求通过 `resolvePortalLease` 解析，不依赖 Bearer Token
- **Origin 白名单**：`isolatedCodeRequestOriginAllowed` 限制代码查看器的来源
- **Credential Handoff**：VNC 凭据通过一次性 ticket 传递，不暴露在前端 URL 中
- **Session 绑定**：Cookie 中的 session 与 storage 中的 session 双向验证

---

## 六、关键设计模式

### 6.1 Ticket 消费原子性

```typescript
async consumeAndUse(kind, value, identifier, use) {
  return this.context.withLock(async () =>
    use(await this.consumeUnderLock(kind, value, identifier))
  );
}
```

- `withLock` 确保消费操作的原子性
- 消费后立即删除 ticket，防止重放

### 6.2 WebSocket Attachment 模式

```typescript
interface BridgeAttachment {
  kind: "webvnc-agent" | "code-agent" | "egress-host" | "egress-client" | "runtime-adapter-agent";
  leaseID?: string;
  adapterID?: string;
  // ... grant 字段
}

// 通过 attachment 快速判断 socket 类型
socketAttachmentKind(attachment) => "webvnc-agent" | "code-agent" | ...
```

### 6.3 事件溯源

```typescript
recordWebVNCEvent(lease.id, "reset", "WebVNC reset requested");
recordWebVNCEvent(lease.id, "control_taken", `${viewer.label} took control`);
recordWebVNCEvent(lease.id, "theme_changed", theme);
```

WebVNC 状态变更记录到 `webVNCEvents`，支持前端实时查看历史。

---

## 七、可二次开发点

| 方向 | 说明 |
|------|------|
| **新增 Bridge Agent 类型** | 参照 webvnc-agent/code-agent 的模式，新增 `kind` 和 `ticketPolicies` 条目 |
| **自定义 Viewer 前端** | WebVNC 前端为自包含 HTML，可替换为自定义 VNC 客户端（如 noVNC） |
| **扩展凭据传递** | 当前仅支持 VNC 用户名密码，可扩展为 SSH key、证书等 |
| **主题与能力协商** | Agent 通过 `webVNCAgentCapabilities` 声明能力，可扩展更多 capability |
| **隔离模式扩展** | Code Portal 的 isolated 模式可复用到其他需要浏览器隔离的场景 |

---

## 八、踩坑与限制

1. **Ticket TTL 过短（120s）**：Agent 启动慢时可能错过兑换窗口
2. **单控制者限制**：WebVNC 同一时间仅允许一个控制者，Observer 只能观看
3. **Cookie 依赖**：Portal 模式强依赖 Cookie，API 场景需额外处理
4. **Origin 配置复杂**：Code Portal 隔离模式需要 `CRABBOX_CODE_ORIGIN_TEMPLATE` 配置通配符 TLS 和 WebSocket 路由

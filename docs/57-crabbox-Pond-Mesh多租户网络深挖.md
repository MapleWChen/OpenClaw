---
title: Crabbox Pond/Mesh多租户网络深挖
summary: 多租户网络隔离系统源码深挖，涵盖Pond标签体系、多传输平面（Tailscale/SSH-mesh/URL Bridge）、ACL自动引导、SSH转发 orchestration、进程树生命周期管理及跨provider端点发现。
type: 方案
status: 有效
updated: 2026-08-30
---

# Crabbox Pond/Mesh多租户网络系统深挖

## 一、架构概览

Crabbox 的 Pond 系统是一个**多租户网络隔离层**，允许同一个 Operator 下的多个 Lease 组成逻辑网络（Pond），并通过三种传输平面实现互通：

| 传输平面 | 机制 | 适用 Provider |
|---------|------|--------------|
| **Tailnet** | 双向 P2P Tailscale mesh | Hetzner、AWS（Tailscale-enabled）、Azure（部分） |
| **SSH-mesh** | Operator 侧 `ssh -L` 本地转发 | SSH-lease providers（exe.dev、RunPod、Daytona 等） |
| **URL Bridge** | 提供者托管 HTTPS 端点 | Islo、E2B、Modal、Cloudflare、Railway |

核心设计原则：**Pond 是 emergent 的**——不存在顶层 pond 对象，只要至少一个 Lease 携带 `pond` provider label，pond 就存在。

---

## 二、Pond 标签与身份体系

### 2.1 Provider Label 机制

```go
const pondLabelKey = "pond"  // provider label key
```

- 每个 Lease 通过 provider label 携带 pond 名称
- `list --pond <name>` 直接利用现有 provider label index 过滤，无需新增 verb tree
- 标签规范化：lowercase + `[a-z0-9-]` 字符集 + 去重连字符 +  trimming

### 2.2 Tailscale ACL Tag 生成

```go
const pondTailscaleTagPrefix = "tag:cbx-pond-"
// 格式: tag:cbx-pond-<owner>-<pond>
// 例: tag:cbx-pond-alice-myapp
```

**Owner 推导逻辑**：
1. 从 `localCoordinatorOwner()`（git email local-part）取身份
2. 截断到 `@` 前
3. 规范化后长度 > 7 时，用 SHA256 + base32 截断为 7 字符稳定哈希
4. 空值时 fallback 到 `"user"`

**Tag 长度约束**：
- Tailscale tag 上限 63 字符
- `tag:cbx-pond-` = 14 字符
- pond name 上限 41 字符 + 1 分隔符
- owner 上限 7 字符

### 2.3 Pond Hosts 文件（Linux peers）

每台 Tailscale-capable Linux peer 上运行 systemd timer，每 30 秒刷新：

```
/etc/hosts.cbx          # Crabbox 管理的 pond hosts
/etc/hosts              # managed block 注入
```

刷新脚本 `crabbox-pond-hosts` 逻辑：
1. 执行 `tailscale status --json`
2. 用 `jq` 过滤携带 pond ACL tag 的 peers
3. 渲染 `<tailscale-ipv4> <slug>.cbx`
4. 原子替换 `/etc/hosts.cbx`
5. 用 `BEGIN/END` 标记块替换 `/etc/hosts` 中对应段

**关键安全特性**：broker 永远看不到 Tailscale credential，所有发现都在 box-local 完成。

---

## 三、多传输平面能力模型

### 3.1 ProviderCapabilities 结构

```go
type ProviderCapabilities struct {
    Tailscale       bool // 双向 tailnet peer plane
    TailscaleEgress bool // 出站-only userspace tailnet 访问
    SSHMesh         bool // operator-side `ssh -L` 转发
    URLBridge       bool // 原生 HTTPS 端点暴露
}
```

**能力来源**：从 provider 的 `FeatureSet` 动态派生，非静态表。

- `Tailscale` = `FeatureTailscale && !TailscaleEgressOnly`
- `SSHMesh` = `ProviderKindSSHLease && FeatureSSH`
- `URLBridge` = `FeatureURLBridge`

### 3.2 优先级排序

```go
func (c ProviderCapabilities) Available() []string {
    // 顺序: Tailnet → URL → SSH
}
func (c ProviderCapabilities) Primary() string {
    // 单值推荐: 同上
}
```

**注意**：Hetzner/Azure/GCP 可同时 advertise Tailscale + SSH-mesh，但推荐值取 Tailscale。

---

## 四、Tailscale ACL 自动引导

### 4.1 自动引导流程

`maybeBootstrapPondACL` 在 lease claim 路径中触发，条件极严格：

| 条件 | 说明 |
|------|------|
| `cfg.Pond != ""` | 指定了 pond |
| `cfg.Tailscale.Enabled` | 启用了 Tailscale |
| `pondDynamicTailscaleTagAllowed` | 非 brokered coordinator + 支持 Tailscale |
| `CRABBOX_POND_ACL_BOOTSTRAP=1` | 显式 opt-in |
| `TS_API_KEY` 非空 | 有 API key |
| Tailscale auth key 已配置 | 否则会留下 dangling policy mutation |

### 4.2 ACL Patch 策略

```go
func pondACLEnsure(ctx, client, tailnet, owner, pond) error
```

**核心流程**：
1. GET `api.tailscale.com/api/v2/tailnet/{tailnet}/acl` with ETag
2. 用 `hujson` 解析 HuJSON policy
3. 检查是否已有 `tagOwners` + `grants`/`acls` 行
4. 构建 JSON Patch（最小化变更）
5. PUT with `If-Match: <etag>`
6. 412 冲突时重试一次（并发编辑保护）

**HuJSON 保留格式**：使用 `hujson` AST 操作，确保未修改的字节级稳定（trailing comma 等格式保留）。

### 4.3 ACL 行结构

```json
// tagOwners 段
"tagOwners": {
    "tag:cbx-pond-alice-myapp": ["autogroup:admin"]
}

// grants 段（新格式）
"grants": [{
    "src": ["tag:cbx-pond-alice-myapp"],
    "dst": ["tag:cbx-pond-alice-myapp"],
    "ip": ["*"]
}]

// acls 段（旧格式）
"acls": [{
    "action": "accept",
    "src": ["tag:cbx-pond-alice-myapp"],
    "dst": ["tag:cbx-pond-alice-myapp:*"]
}]
```

### 4.4 Self-hosted Control Plane 兼容

- Headscale 等不暴露 `/api/v2/tailnet/.../acl` 时返回 `ErrPondACLAutoBootstrapUnavailable`
- 不阻塞 lease 创建，doctor 提示手动应用 snippet
- 网络平面本身仍工作（client-side Tailscale binary）

---

## 五、BridgePeer 跨 Provider 端点发现

### 5.1 BridgePeer 结构

```go
type BridgePeer struct {
    Slug       string
    LeaseID    string
    Provider   string
    Pond       string
    Transport  string           // 主传输平面
    Transports []string         // 所有可用平面（按优先级）
    Endpoint   string
    Labels     map[string]string
    Note       string
    Targets    []BridgePeerTarget
    BridgeState string
}
```

### 5.2 Transport Class 推导

| Class | 判定条件 | Endpoint 来源 |
|-------|---------|--------------|
| `tailnet` | provider caps.Tailscale && claim 有 tailnet 元数据 | `TailscaleIPv4` / `TailscaleFQDN` |
| `ssh` | provider caps.SSHMesh && claim 有 SSHHost/SSHPort | `ssh://host:port` |
| `url` | provider caps.URLBridge | `BridgeURL` / bridge.ListPeerTargets |
| `pending` | 主传输平面已知但 endpoint 未记录 | - |
| `none` | 无 advertised 传输 | - |

### 5.3 BridgeProvider 接口

```go
type BridgeProvider interface {
    PublishPeer(ctx, leaseID, port, ttl) (BridgePeerTarget, error)
    ListPeerTargets(ctx, leaseID) ([]BridgePeerTarget, error)
}
```

**实现方**：Islo、E2B、Modal、Cloudflare、Railway、Tensorlake 等 delegated providers。

**调用策略**：
- `--share-port` 时调用 `PublishPeer`（幂等，可缓存已有 shares）
- 无 share 时调用 `ListPeerTargets`（只读，用于 doctor probe）
- 未实现时返回 `"unsupported"` 状态，不假装可达

### 5.4 跨 Provider 解析

`resolvePondPeers` 按 provider 分组后并发解析：

1. 读取所有 lease claims
2. 按 `pond` label 过滤
3. 按 provider 分组（每个 backend 只初始化一次）
4. 对每个 provider 调用 `resolvePondPeersForProvider`
5. 合并结果按 slug 排序

---

## 六、SSH-mesh 转发 Orchestration

### 6.1 核心流程

`pond connect <name>` 完整链路：

```
1. collectPondMembersAcrossProviders
   └─ 读取所有 SSH-mesh-capable providers 的 leases
   └─ 过滤 pond 成员
   └─ 解析 SSHTarget（仅暴露端口的成员）

2. preparePondMeshSummary
   └─ 为每个 (member, port) 分配本地端口（51820-52819）
   └─ 渲染 /etc/hosts.cbx 和 env 文件
   └─ 生成 CRABBOX_POND_<PEER>_<PORT> 环境变量

3. 启动模式选择：
   ├─ --export: daemon 模式（后台持久化）
   └─ 默认: 前台阻塞（Ctrl-C 终止）

4. runPondMeshForwards / startPondMeshDaemons
   └─ 按 peer 分组（同一 peer 的多端口共享一个 SSH 连接）
   └─ 为每组启动 SSH 进程
   └─ 等待/监听
```

### 6.2 端口分配策略

```go
const (
    pondMeshLocalPortStart = 51820
    pondMeshLocalPortEnd   = 52819
)
```

- 在 51820-52819 范围内扫描
- 通过 `net.Listen("tcp", "127.0.0.1:<port>")` 探测可用性
- 避免与开发环境服务冲突（IANA 注册范围之上）

### 6.3 Forward Group 设计

**关键设计**：同一 peer 的多端口共享一个 SSH 连接，避免：
- 多路复用 master 在短生命周期 client 退出后保留 listener
- 每个端口的独立 handshake 开销

```go
type pondMeshForwardGroup struct {
    Target   SSHTarget
    Forwards []pondMeshForward
}
```

SSH 参数构建：
```go
args = [
    "-o", "ControlPath=none",
    "-o", "ControlPersist=no",
    "-N",
    "-o", "ExitOnForwardFailure=yes",
    "-L", "127.0.0.1:<local>:127.0.0.1:<remote>",  // 每个 forward
    "<user>@<host>"
]
```

### 6.4 Daemon 模式（`--export`）

- 使用 `exec.Command`（非 `CommandContext`），使隧道进程在 CLI 退出后持久化
- `Setpgid`（Unix）或 `CREATE_NEW_PROCESS_GROUP`（Windows）使内核 orphan-adopt
- 状态持久化到 `~/.crabbox/pond/<pond>/daemon.json`（PID + forward 表）
- `pond disconnect <name>` 读取 daemon.json，终止所有记录进程

**Windows 限制**：`--export` 在 Windows operator host 上禁用（Job Object 与 daemon 生命周期不兼容）。

---

## 七、进程生命周期管理

### 7.1 Unix 平台

**锚点进程（Anchor）设计**：

```
┌─ Crabbox CLI
│
├─ pond-mesh-anchor (Setpgid, new group leader)
│  └─ 维持 pipe 打开状态
│
└─ SSH root (Setpgid, Pgid = anchor.PID)
   └─ -L 127.0.0.1:<local>:127.0.0.1:<remote>
```

**终止流程**：
1. CLI 收到 Ctrl-C / context cancel
2. 关闭 anchor pipe
3. anchor 检测到 EOF → `SIGKILL -<pgid>`（整个进程组）
4. SSH root 及所有后代被 SIGKILL
5. `killAttributableToCancel` 通过 `WaitStatus.Signaled()` 判断

**信号转发**：
```go
func pondMeshTerminationContext(ctx) (context.Context, func()) {
    // HUP/QUIT/TSTP → owned teardown，防止 Ctrl-Z 留下隧道
    return signal.NotifyContext(ctx, syscall.SIGHUP, syscall.SIGQUIT, syscall.SIGTSTP)
}
```

### 7.2 Windows 平台

**Job Object 设计**：

```
┌─ Crabbox CLI
│
├─ Job Object (LIMIT_KILL_ON_JOB_CLOSE)
│  ├─ SSH root (CREATE_SUSPENDED → resume)
│  │  └─ -L 127.0.0.1:<local>:127.0.0.1:<remote>
│  │
│  └─ (所有后代自动加入 Job)
```

**终止流程**：
1. CLI 关闭或 cancel
2. `TerminateJobObject(job, 0x43425801)` — 原子终止整个 Job
3. 自定义退出码 `0x43425801`（= 'CBX' 魔数）用于区分主动取消 vs 自然退出
4. `killAttributableToCancel` 通过 `ExitCode() == 0x43425801` 判断

**线程恢复**：SSH root 以 `CREATE_SUSPENDED` 创建，Job 绑定后再 `ResumeThread`，确保没有竞态窗口让 SSH 在 Job 外启动子进程。

---

## 八、Listener 所有权验证

### 8.1 目的

防止 SSH 隧道还没建立就报告"ready"，或确认 listener 确实由我们启动的 SSH 进程拥有。

### 8.2 Linux 实现

```go
func controllerLinuxLoopbackListenerInodes(port int) (map[string]struct{}, error)
func controllerLinuxSocketOwners(inodes) ([]int, error)
func controllerLinuxProcessDescendsFrom(pid, ancestor) (bool, error)
```

**步骤**：
1. 读取 `/proc/net/tcp`，找到 `0100007F:<port>` 的 inode
2. 遍历 `/proc/*/fd/*`，通过 `readlink` 匹配 socket inode
3. 对每个 owner PID，向上遍历 `/proc/<pid>/stat` 的 PPID，验证是否属于 supervisor PID

**轮询**：`waitSSHForwardRoots` 每 50ms 检查一次，直到 listener ready 或超时。

### 8.3 Windows 实现

```go
func controllerVerifyDaemonOwnedListener(port string, expectedPID int) error
```

使用 `GetExtendedTcpTable`（AF_INET, TCP_TABLE_OWNER_PID_LISTENER）获取所有监听 socket 的 owner PID，验证：
- 状态 = `LISTEN`
- 地址 = `127.0.0.1`
- 端口匹配
- Owner PID == expected PID

---

## 九、多租户隔离模型

### 9.1 Pond 与 Lease Claim 的关系

```go
type leaseClaim struct {
    LeaseID   string
    Provider  string
    Pond      string            // ← pond 标签
    Labels    map[string]string
    // ...
}
```

- Pond 是 **label-based** 的，不是独立对象
- 一个 Lease 只能属于一个 Pond
- 多个 Provider 的 Leases 可以同属一个 Pond
- `pond release <name>` 会释放该 Pond 下所有 Provider 的 Leases

### 9.2 Tailscale 多租户 ACL

- 每个 Pond 生成独立 ACL tag: `tag:cbx-pond-<owner>-<pond>`
- `tagOwners` 将 tag 授权给 `autogroup:admin`
- `grants` 或 `acls` 允许 tag 内自通信
- 同一 Operator 下不同 Pond 之间**默认隔离**
- Owner 从 git email 推导，支持共享 tailnet

### 9.3 环境变量注入

SSH 子进程的环境通过 `ChildEnvDenylist` 和 `ChildEnv` 控制：

```go
func applyTargetChildEnvironment(cmd *exec.Cmd, target SSHTarget) {
    // 1. 移除 denied 环境变量
    // 2. 覆盖 childEnv 中的变量
}
```

用于在 SSH 会话中传递 provider 特定的认证 token 或配置，同时避免泄漏敏感环境变量。

---

## 十、Doctor 可观测性

### 10.1 Pond Doctor Check

`doctorPondSummary` 返回三种状态：

| 状态 | 说明 |
|------|------|
| `ok` | Tailscale ACL row 已存在且正确 |
| `failed` | ACL row 缺失或 API 错误 |
| `skip` | 无 pond claims / 无 Tailscale provider / TS_API_KEY 缺失 / 自托管控制平面 |

### 10.2 Reachability Matrix

`buildPondReachabilityMatrix` 生成 N×N 可达性矩阵：

| From \ To | tailnet | url | ssh | none/pending |
|-----------|---------|-----|-----|--------------|
| tailnet | OK | OK (via HTTPS) | WARN (需 operator bridge) | NO |
| url | NO | OK | WARN | NO |
| ssh | WARN | OK | WARN (peers do not share mesh) | NO |

**不对称性**：URL-plane 的 peer 无法主动 dial tailnet peer（tailnet peer 无公网端点）。

### 10.3 Bridge Peer Probe

`ProbeBridgePeers` 对每个 peer 的第一个 target 发 HEAD 请求：
- `reachable`: 任何 HTTP 状态码（含 4xx/5xx，因为 app 可能对 HEAD 返回 404）
- `unreachable`: 网络/TLS/dial 错误
- `no-targets`: 无 published targets
- `unsupported`/`unsupported-provider`: provider 无 bridge adapter

---

## 十一、关键设计决策与权衡

| 决策 | 理由 |
|------|------|
| Pond 是 emergent label，非顶层对象 | 利用现有 provider label index，零新增存储 |
| ACL 自动引导需显式 `CRABBOX_POND_ACL_BOOTSTRAP=1` | 修改 tailnet policy 是高权限操作，必须显式 consent |
| SSH-mesh 用 process group SIGKILL 而非 graceful signal | 可捕获信号会导致 `Exited()` 与 `Signaled()` 无法区分，影响取消归属判断 |
| Windows 用 Job Object + 自定义退出码 | Windows 无 Unix signals，通过 `ExitCode() == 0x43425801` 原子标记主动取消 |
| `/etc/hosts.cbx` 独立于系统 `/etc/hosts` | 避免冲突，managed block 用 BEGIN/END 标记 |
| BridgePeer 的 Transports 字段暴露所有能力 | `pond peers` 展示完整可达性表面，不隐藏"理论上可用但未配置"的平面 |
| `pond connect` 跨所有 SSH-mesh-capable providers | 不要求用户手动枚举 providers，符合 emergent pond 语义 |

---

## 十二、与 Windows 的兼容性

| 特性 | Windows 支持 | 说明 |
|------|-------------|------|
| Tailscale pod | ✅ | 同 Linux |
| SSH-mesh 转发 | ✅ | 支持 `pond connect`（前台模式） |
| `--export` daemon 模式 | ❌ | 禁用，提示用户用前台模式或 macOS/Linux |
| Listener ownership 验证 | ✅ | 通过 `GetExtendedTcpTable` |
| 进程树终止 | ✅ | Job Object + `TerminateJobObject` |
| SSH 可执行文件 | ✅ | 优先 `%WINDIR%\System32\OpenSSH\ssh.exe` |

---

## 十三、安全模型

### 13.1 威胁边界

- **Broker 不可见 Tailscale credential**：`tailscale status --json` 在 box-local 执行
- **Pond ACL 修改需双重 consent**：`TS_API_KEY` + `CRABBOX_POND_ACL_BOOTSTRAP=1`
- **SSH 配置隔离**：每个 transport session 生成私有 `ssh_config`（0600），用完即删
- **Token 用户不进 argv**：ProxyCommand 中的 `%r` 被验证，防止 managed SSH user 泄漏
- **Daemon 环境最小化**：Windows taskkill 仅传递 `SYSTEMROOT`/`WINDIR`/`COMSPEC`

### 13.2 并发安全

- ACL patch 使用 ETag + `If-Match`，412 时重试一次
- Claim sidecar 通过 `flock` 文件锁保证 CAS 原子性
- `pondACLMergePolicy` 用 `hujson` AST 操作，避免字符串替换的竞态

---

## 十四、可二次开发点

| 扩展点 | 实现方式 | 适用场景 |
|--------|---------|---------|
| 新增 Provider 的 Bridge 平面 | 实现 `BridgeProvider` 接口 | 为自定义 provider 暴露 URL endpoints |
| 新增 Provider 的 Tailscale 集成 | 实现 `TailnetPeerValidator` + claim 元数据填充 | 自定义 provider 支持 tailnet |
| 自定义 Transport | 扩展 `ProviderCapabilities` + `bridgePeerFromClaim` | 新增传输平面（如 WireGuard、ZeroTier） |
| Pond 路由策略 | 修改 `reachabilityCell` 矩阵 | 自定义可达性规则 |
| 自定义 ACL 模板 | 修改 `pondACLMergePolicy` | 非 Tailscale 的 ACL 系统（Headscale 自定义策略） |
| Daemon 持久化格式 | 修改 `pondMeshDaemonState` | 持久化到其他状态存储 |
| 进程管理平台 | 替换 `pondMeshRunner` | 支持非 SSH 的转发机制 |

---

## 十五、源码路径索引

| 文件 | 行数 | 核心内容 |
|------|------|---------|
| `internal/cli/pond.go` | 300 | Pond 标签体系、Tailscale tag 生成、ProviderCapabilities |
| `internal/cli/pond_acl.go` | 565 | ACL 自动引导、HuJSON patch、ETag 并发控制 |
| `internal/cli/pond_bridge.go` | 709 | BridgePeer 模型、跨 Provider 解析、BridgeProvider 接口 |
| `internal/cli/pond_bridge_doctor.go` | 294 | Reachability matrix、Bridge probe |
| `internal/cli/pond_mesh.go` | 1255 | SSH-mesh orchestration、forward groups、daemon state |
| `internal/cli/pond_mesh_daemon.go` | 162 | Daemon 模式启动、SSH 隧道持久化 |
| `internal/cli/pond_mesh_cancel_unix.go` | 163 | Unix 进程组 SIGKILL、anchor 设计 |
| `internal/cli/pond_mesh_cancel_windows.go` | 238 | Windows Job Object、自定义退出码 |
| `internal/cli/ssh_transport_session.go` | 1125 | 私有 SSH 配置生成、ProxyJump/ProxyCommand 路由 |
| `internal/cli/ssh_forward_startup.go` | 98 | Listener readiness 轮询、所有权验证 |
| `internal/cli/controller_listener_linux.go` | 173 | Linux /proc/net/tcp + fd 解析 |
| `internal/cli/controller_listener_windows.go` | 104 | Windows GetExtendedTcpTable |
| `internal/cli/bootstrap.go` | 1422 | cloud-init pond hosts bootstrap、systemd timer |
| `internal/cli/lease_flags.go` | 672 | maybeBootstrapPondACL 触发点 |

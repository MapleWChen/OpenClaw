---
title: Crabbox Tailscale集成与网络暴露深挖
summary: Crabbox云沙箱后端的Tailscale网络集成完整实现：OAuth认证、Auth Key minting、bootstrap安装、租约生命周期管理、与SSH/mesh的协同
type: 方案
status: 有效
updated: 2026-08-30
---

# Crabbox Tailscale 集成与网络暴露深挖

## 1. 概述

Crabbox 通过 Tailscale 为沙箱租约提供**零配置网络暴露**能力，使临时创建的云实例能够自动加入租约发起者的 Tailscale tailnet，实现：
- 无需打开公网端口即可 SSH 访问
- 基于 Tailscale ACL 的细粒度访问控制
- 自定义 hostname 与标签（tags）的多租户隔离
- Exit Node 能力（租约可作为出口节点）

**核心设计原则**：
- ** ephemeral 优先**：Auth Key 设置为 ephemeral（10分钟过期），避免长期凭证泄露风险
- **标签驱动**：通过 Tailscale tags 实现租约级网络策略隔离
- **Linux only**：当前仅支持 Linux 托管租约（brokered provider）
- **零信任集成**：与 Crabbox 的 SSH 主机发现、ready pool 深度集成

---

## 2. 配置模型

### 2.1 LeaseConfig 扩展字段

租约配置中新增 7 个 Tailscale 相关字段：

| 字段 | 类型 | 说明 |
|------|------|------|
| `tailscale` | `boolean` | 启用开关 |
| `tailscaleTags` | `string[]` | 请求的标签列表 |
| `tailscaleHostname` | `string` | 设备主机名模板 |
| `tailscaleAuthKey` | `string` | 自动生成的 ephemeral auth key |
| `tailscaleInstallMode` | `"package" \| "pinned"` | 安装模式 |
| `tailscaleVersion` | `string` | 固定版本（pinned 模式） |
| `tailscaleSHA256` | `{amd64, arm64}` | 二进制校验和 |
| `tailscaleExitNode` | `string` | 出口节点 FQDN |
| `tailscaleExitNodeAllowLanAccess` | `boolean` | 出口节点是否允许 LAN 访问 |

### 2.2 环境变量控制

| 环境变量 | 用途 |
|---------|------|
| `CRABBOX_TAILSCALE_ENABLED` | `"1"` 强制启用，`"0"` 强制禁用 |
| `CRABBOX_TAILSCALE_CLIENT_ID` | OAuth2 client ID |
| `CRABBOX_TAILSCALE_CLIENT_SECRET` | OAuth2 client secret |
| `CRABBOX_TAILSCALE_TAILNET` | Tailnet 名称（默认 `"-"` 表示个人 tailnet） |
| `CRABBOX_TAILSCALE_TAGS` | 默认允许标签（逗号分隔） |
| `CRABBOX_TAILSCALE_INSTALL_MODE` | `"package"` 或 `"pinned"` |
| `CRABBOX_TAILSCALE_VERSION` | pinned 版本 |
| `CRABBOX_TAILSCALE_SHA256_AMD64` | amd64 校验和 |
| `CRABBOX_TAILSCALE_SHA256_ARM64` | arm64 校验和 |

**启用条件**：`tailscaleAllowed()` 函数实现"有凭据即启用"的默认策略——只要配置了 `CLIENT_ID` 和 `CLIENT_SECRET` 就自动启用，无需额外开关。

---

## 3. OAuth2 与 Auth Key Minting

### 3.1 标签所有权模型

Crabbox 的 Tailscale 集成采用**严格的标签所有权验证**：

```typescript
// 默认标签
tag:crabbox

// 验证规则
1. 所有请求的标签必须属于 OAuth client 的标签集合
2. 或通过 tagOwners 配置实现 subset 授权
3. 标签格式：^tag:[a-z0-9_-]{1,63}$
4. 至少需要一个标签
```

**错误处理**：当标签被拒绝时，返回详细的 `tailscaleTagOwnershipErrorMessage`，提示用户配置 `tagOwners` 或使用专用 deployment-owner tag。

### 3.2 Auth Key 创建流程

```
createTailscaleAuthKey()
  ├─ tailscaleOAuthToken(clientID, clientSecret, scope="auth_keys", tags)
  │   └─ POST /api/v2/oauth/token (client_credentials)
  ├─ POST /api/v2/tailnet/{tailnet}/keys
  │   ├─ capabilities.devices.create
  │   │   ├─ reusable: false
  │   │   ├─ ephemeral: true
  │   │   ├─ preauthorized: true
  │   │   └─ tags: [requested tags]
  │   ├─ expirySeconds: 600（10分钟）
  │   └─ description: "crabbox {leaseID} {slug}"
  └─ return key
```

**安全设计**：
- `ephemeral: true` → 设备删除后 key 自动失效
- `preauthorized: true` → 无需管理员审批即可加入
- `expirySeconds: 600` → 10分钟过期，即使泄露也只能在短时间内使用
- `reusable: false` → 单次使用

---

## 4. 实例启动时的 Tailscale 配置（Bootstrap）

### 4.1 安装模式

#### 4.1.1 Pinned 模式（默认推荐）

直接从 `pkgs.tailscale.com` 下载指定版本二进制：
- 根据架构选择 `amd64` 或 `arm64`
- SHA256 校验确保二进制完整性
- 安装到 `/usr/local/bin/tailscale` 和 `/usr/local/sbin/tailscaled`

#### 4.1.2 Package 模式

通过 apt 安装（仅 Ubuntu/Debian）：
- 添加 Tailscale 官方 apt 源
- GPG 密钥校验
- `apt-get install -y --no-install-recommends tailscale`

### 4.2 Systemd 服务

```ini
[Unit]
Description=Tailscale node agent
After=network-online.target
Wants=network-online.target

[Service]
ExecStart=/usr/local/sbin/tailscaled --state=/var/lib/tailscale/tailscaled.state --socket=/run/tailscale/tailscaled.sock
Restart=on-failure
RuntimeDirectory=tailscale
StateDirectory=tailscale

[Install]
WantedBy=multi-user.target
```

### 4.3 设备启动脚本（tailscaleBootstrap）

```bash
# 1. 安装 Tailscale
tailscaleInstallBootstrap(config)

# 2. 启动 tailscaled 服务
systemctl enable --now tailscaled || service tailscaled start || true

# 3. 清理旧 logout service（防止残留配置干扰）
systemctl disable crabbox-tailscale-logout.service || true
rm -f /etc/systemd/system/crabbox-tailscale-logout.service

# 4. 执行 tailscale up
TS_AUTHKEY="{auth_key}" | tailscale up \
  --auth-key=file:/dev/stdin \
  --hostname={hostname} \
  --advertise-tags={tags} \
  [--exit-node={exit_node}] \
  [--exit-node-allow-lan-access]

# 5. 等待 IPv4 分配（最多 24×5秒=2分钟）
for _ in $(seq 1 24); do
  ts_ip="$(tailscale ip -4 2>/dev/null | head -n1 || true)"
  [ -n "$ts_ip" ] && break
  sleep 5
done

# 6. 收集运行状态
tailscale ip -4 → /var/lib/crabbox/tailscale-ipv4
tailscale hostname → /var/lib/crabbox/tailscale-hostname
tailscale version → /var/lib/crabbox/tailscale-version
tailscale status --json → jq 提取 fqdn/device-id
```

**关键设计**：
- Auth Key 通过 stdin 传递，不写入磁盘
- 最多等待 2 分钟获取 IPv4，超时失败
- 所有状态文件权限设置为 `0640`，属主为 `crabbox:crabbox`

---

## 5. 租约生命周期中的 Tailscale 状态机

### 5.1 状态流转

```
requested → (bootstrap) → ready
                    ↘ (failed)
```

| 状态 | 触发条件 | 存储位置 |
|------|---------|---------|
| `requested` | 租约创建时 `withRequestedTailscaleMetadata` | LeaseRecord.tailscale |
| `ready` | bootstrap 成功，运行时上报 `tailscale status --json` | LeaseRecord.tailscale |
| `failed` | bootstrap 超时或错误 | LeaseRecord.tailscale + error |

### 5.2 运行时状态上报

租约通过 `POST /leases/{id}/tailscale` 上报运行时状态：

```json
{
  "enabled": true,
  "hostname": "crabbox-my-project",
  "fqdn": "crabbox-my-project.tail1234.ts.net",
  "ipv4": "100.64.0.1",
  "tags": ["tag:crabbox", "tag:project-x"],
  "state": "ready",
  "version": "1.68.0",
  "deviceID": "abc123def456",
  "exitNode": "exit-node.tail1234.ts.net",
  "exitNodeAllowLanAccess": false
}
```

**幂等合并**：`mergeTailscaleMetadata` 采用"输入优先、当前兜底"策略：
- `tags`：输入覆盖当前，否则保留当前
- `hostname/fqdn/ipv4/error/version/deviceID`：非空输入覆盖当前
- `state`：仅接受 `"ready"|"failed"|"requested"`，忽略非法值
- `error`：仅在 `state !== "failed"` 时清除

### 5.3 准备阶段校验

`prepareTailscaleConfig` 在租约创建早期执行：

1. **目标检查**：仅 `target === "linux"` 允许
2. **启用检查**：`tailscaleAllowed(env)` 必须通过
3. **标签验证**：`validateTailscaleTags` + 所有权检查
4. **Hostname 生成**：`renderTailscaleHostname`（模板变量 `{id}/{slug}/{provider}`，限制 63 字符 DNS label）
5. **Exit Node 配置**：若指定 exit node，强制 `allowLanAccess = true`（除非显式为 false）
6. **Auth Key 生成**：调用 Tailscale API 创建 ephemeral key

**失败处理**：
- 标签错误 → `400 invalid_tailscale_tags`
- OAuth 失败 → `502 tailscale_unavailable`

---

## 6. 与 SSH 主机的发现集成

### 6.1 Ready Pool SSH Host 选择

`readyPoolLeaseSSHHost` 实现了**多网络平面优先**的 SSH 主机选择：

```typescript
const allowed = new Set([
  lease.host,           // 公网 IP / DNS
  lease.tailscale?.fqdn, // Tailscale FQDN
  lease.tailscale?.ipv4  // Tailscale 内网 IP
]);
return host && allowed.has(host) ? host : lease.host;
```

**设计意图**：当租约启用 Tailscale 时，SSH 客户端可通过 Tailscale 内网 IP（`100.x.x.x`）直接连接，绕过公网网关，降低延迟并提高安全性。

### 6.2 Provider 标签暴露

`provider-labels.ts` 将 Tailscale 状态编码到云资源标签：

| 标签 Key | 值 | 用途 |
|---------|---|------|
| `tailscale` | `"true"` | 标识已启用 Tailscale |
| `tailscale_state` | `"requested"` | 期望状态 |
| `tailscale_hostname` | hostname | 设备名 |
| `tailscale_tags` | 逗号分隔 | 标签集合 |
| `tailscale_exit_node` | FQDN | 出口节点 |
| `tailscale_exit_node_allow_lan_access` | `"true"/"false"` | LAN 访问开关 |

这些标签便于在 AWS/Cloudflare 控制台快速筛选已启用 Tailscale 的资源。

---

## 7. 安全模型

### 7.1 凭证管理

| 凭证 | 存储位置 | 生命周期 |
|------|---------|---------|
| `CRABBOX_TAILSCALE_CLIENT_ID` | Coordinator 环境变量 | 长期 |
| `CRABBOX_TAILSCALE_CLIENT_SECRET` | Coordinator 环境变量 | 长期 |
| Tailscale Auth Key | 租约配置（`tailscaleAuthKey`） | 10分钟 |
| `tailscaled.state` | 实例 `/var/lib/tailscale/` | 实例生命周期 |

**关键安全措施**：
- Auth Key 通过 stdin 传递，不写入文件系统
- `set +x` 防止 shell trace 泄露 key
- 实例释放后 `tailscaled.state` 随实例销毁
- ephemeral key 确保设备删除后网络访问自动失效

### 7.2 标签权限边界

Crabbox 的 OAuth2 client 只能 mint 其**自有标签**的 auth key：
- 若 OAuth client 拥有 `tag:crabbox`，只能 mint `tag:crabbox` 的 key
- 若需要 mint `tag:project-x`，需在 Tailscale 中配置 `tagOwners`
- 防止租约用户通过 Crabbox 获得超出授权的标签权限

### 7.3 限制与风险

| 限制 | 原因 |
|------|------|
| 仅支持 Linux | bootstrap 脚本依赖 systemd + apt/pinned 二进制 |
| 不支持 Windows/macOS | 缺少对应平台的安装脚本和 tailscaled 配置 |
| 10分钟 key 过期 | 安全性优先，但 bootstrap 超时（2分钟）在安全范围内 |
| 单租约单 key | 无 key 复用机制，每次创建租约都 mint 新 key |

---

## 8. 管理员接口

### 8.1 Preflight 检测

```
POST /v1/admin/tailscale-preflight
```

返回 Tailscale 连接状态：

```json
{
  "status": "ok",
  "enabled": true,
  "tailnet": "-",
  "tags": ["tag:crabbox"],
  "install": {
    "mode": "pinned",
    "version": "1.68.0",
    "sha256": { "amd64": "...", "arm64": "..." }
  },
  "mintedAuthKey": true
}
```

**状态枚举**：
- `disabled`：Coordinator 禁用 Tailscale
- `missing_oauth_credentials`：缺少 client ID/secret
- `invalid_tags`：默认标签格式错误
- `oauth_token_failed`：OAuth2 token 获取失败
- `auth_key_mint_failed`：Auth Key 创建失败
- `ok`：一切正常

---

## 9. 与 Pond/Mesh 多租户网络的关系

Crabbox 存在**两层网络抽象**：

| 层级 | 技术 | 用途 |
|------|------|------|
| **Pond/Mesh** | SSH-mesh + Tailscale 用户级 | 跨 provider 端点发现、多租户 SSH 转发 |
| **租约级 Tailscale** | 实例级 tailscaled | 单租约内部网络暴露、SSH 直连 |

**关系**：
1. **独立但互补**：Pond 解决"如何找到远程实例"，租约级 Tailscale 解决"如何安全访问"
2. **标签体系对齐**：Pond 使用 `tag:crabbox` 作为多租户边界，租约级 Tailscale 继承相同标签语义
3. **SSH 主机发现协同**：`readyPoolLeaseSSHHost` 优先返回 Tailscale FQDN/IPv4，Pond 的 SSH 转发可基于此建立更短的路径

**当前限制**：Pond 系统主要针对 Linux 托管实例，macOS/Windows 实例无法加入 Pond mesh。

---

## 10. 关键代码路径索引

| 功能 | 文件 | 行号 |
|------|------|------|
| Tailscale 类型定义 | `types.ts` | 658 |
| LeaseConfig 扩展 | `config.ts` | 38-49 |
| OAuth token 获取 | `tailscale.ts` | 195 |
| Auth Key 创建 | `tailscale.ts` | 133 |
| 标签验证 | `tailscale.ts` | 112 |
| Hostname 渲染 | `tailscale.ts` | 126 |
| Preflight 检查 | `tailscale.ts` | 168 |
| 租约创建时配置 | `fleet.ts` | 4013-4053 |
| 租约状态更新 | `fleet.ts` | 6561-6581 |
| 元数据合并 | `fleet.ts` | 20434 |
| SSH 主机发现 | `fleet.ts` | 17370 |
| Provider 标签 | `provider-labels.ts` | 67-73 |
| Bootstrap 安装 | `bootstrap.ts` | 1266 |
| Bootstrap 配置 | `bootstrap.ts` | 1277 |
| 路由集成 | `coordinator-runtime.ts` | 125 |

---

## 11. 设计亮点与可借鉴点

1. **Ephemeral Auth Key**：10分钟过期 + preauthorized，安全性远超长期 key
2. **标签所有权前置校验**：在租约创建阶段就验证标签权限，避免运行时才发现权限不足
3. **双安装模式**：pinned 保证供应链安全，package 兼顾运维便利
4. **状态机清晰**：`requested → ready/failed`，运行时通过 API 上报，支持 observability
5. **SSH 多平面发现**：公网 IP、Tailscale FQDN、Tailscale IPv4 三级发现，优先内网
6. **零侵入 bootstrap**：通过 heredoc 注入 shell 脚本，无需自定义 AMI

---

## 12. 待深挖方向

- [ ] Tailscale 与 Pond SSH-mesh 的深度集成细节（57号文档已覆盖 Pond，需补充两者的协同）
- [ ] macOS/Windows 实例的 Tailscale 支持路线图（当前明确不支持）
- [ ] Tailscale ACL 策略如何与 Crabbox 租约权限模型映射
- [ ] Exit Node 的实际使用场景与性能影响
- [ ] 与 Marketplace 的结算关联：Tailscale 带宽是否计入 quote

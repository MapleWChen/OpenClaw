---
title: Crabbox扩展与云沙箱集成精读
summary: OpenClaw cloud worker provider backed by the Crabbox CLI 扩展精读：27文件、CLI桥接、provision生命周期、warm-image预热镜像、node enrollment、desktop-setup、doctor健康检查
type: 报告
status: 有效
updated: 2026-08-29
---

# Crabbox 扩展与云沙箱集成精读

## 基本信息
- 路径：`extensions/crabbox/`（27 文件，主入口 + 15 个 worker 子模块）
- 插件 ID：`crabbox`
- 描述：Cloud worker provider backed by the Crabbox CLI
- 版本：`2026.8.1`（跟随 OpenClaw 主仓版本号）
- 依赖：`@openclaw/plugin-sdk`（workspace:\*）
- 激活：`onStartup: false`（按需加载）

## 扩展定位

Crabbox 是 OpenClaw 的 **云 Worker Provider**，通过 CLI 子进程桥接 Crabbox 后端，将远程云沙箱（AWS/Hetzner/machine0 等）包装为 `WorkerProvider` 供 Gateway 调度。它是 OpenClaw 五级可二次开发方向中 **Fork Core** 级别的扩展——不修改内核，通过 plugin-sdk 注册新 provider 实现完全替换。

## 文件结构

```
extensions/crabbox/
├── assets/
│   └── openclaw-worker-wallpaper.png
├── index.ts                          # 插件入口
├── doctor.ts                         # Doctor 健康检查注册
├── doctor-health-api.ts              # Health API 适配
├── index.test.ts                     # 入口测试
├── openclaw.plugin.json              # 插件描述（contracts: workerProviders）
├── package.json                      # @openclaw/crabbox-provider
└── src/
    ├── crabbox-worker-command.ts     # CLI 命令执行包装（runCrabboxCommand/stopCrabboxLease）
    ├── crabbox-worker-command-error.ts  # 错误分类（permanent/transient）
    ├── crabbox-worker-desktop-setup.ts  # XFCE 桌面 setup（browser/terminal launcher）
    ├── crabbox-worker-doctor-runtime.ts # doctor 版本探测
    ├── crabbox-worker-env-profile.ts    # 环境变量 profile 安全注入
    ├── crabbox-worker-heartbeat.ts      # lease 心跳定时器
    ├── crabbox-worker-inspect.ts        # inspect 输出解析
    ├── crabbox-worker-machine-options.ts # 机器规格列表
    ├── crabbox-worker-node-enrollment.ts # 节点注册 setup script 生成
    ├── crabbox-worker-node-enrollment-diagnostics.ts # 诊断
    ├── crabbox-worker-profile.ts        # Profile 解析与配置模型
    ├── crabbox-worker-provider.ts       # WorkerProvider 实现（735行核心）
    ├── crabbox-worker-timeouts.ts        # 各阶段超时常量
    ├── crabbox-worker-wallpaper.ts       # wallpaper base64 加载
    ├── crabbox-worker-warm-image.ts      # warm image 预热镜像管理（452行）
    └── (tests)
```

## 核心架构：WorkerProvider 实现

`createCrabboxWorkerProvider` 返回 `WorkerProvider` 接口实现，核心职责：

### 1. 生命周期管理

```typescript
supportedExecutionModes: ["worker-turn", "remote-exec"]
provisionBeforeInstallation: true
requiresNodeEnrollment: true
```

- **provision**：创建云租约（lease）→ 运行 setup → 等待 ready → 返回 lease
- **inspect**：查询 lease 状态（inspect/status）
- **dispose**：清理 heartbeat 管理器

### 2. 租约 ID 生成

```typescript
export function operationLeaseId(operationId: string): string {
  return `cbx_${createHash("sha256")
    .update(CRABBOX_LEASE_ID_DOMAIN)
    .update(operationId)
    .digest("hex")
    .slice(0, 12)}`;
}
```

前缀 `cbx_` + SHA256(domain + operationId) 前 12 字符。模式：`^(?:cbx_|tbx_)[A-Za-z0-9][A-Za-z0-9_-]{0,127}$`。

### 3. Provision 流程（provisionBeforeInstallation）

```
provision(profile, operationId, options)
  ├── 校验 executionMode（仅 worker-turn / remote-exec）
  ├── resolveCrabboxProvisionProfile → 解析 profile + forwardedEnv
  ├── 计算 deadline（base timeout + setup phases + node enrollment）
  ├── 拒绝 legacy provision state（不能安全重放）
  ├── binary 解析（explicit / sibling / PATH）
  ├── provider 前置校验
  │   ├── AWS: 断言无 instance profile attached
  │   └── Hetzner desktop: 断言 managed coordinator
  ├── crabbox warmup --provider ... --lease-id ... --slug ...
  ├── waitForProvisionReady（轮询 inspect/status）
  │   ├── assertProvisionSecurityPolicy（Tailscale 禁用、AWS profile 验证）
  │   └── 循环直到 ready 或进入 terminal state
  ├── runProvisionSetupAndWaitReady（注入 setup script via stdin）
  │   └── withCrabboxWorkerEnvProfile（环境变量安全注入）
  └── 返回 WorkerLease
```

### 4. 安全策略

**AWS 实例配置档禁止附加**：
```typescript
async function assertAwsWorkerHasNoInstanceProfile(...) {
  const config = await loadCrabboxConfigShow(...);
  const instanceProfile = config?.aws?.instanceProfile;
  if (typeof instanceProfile !== "string" || nonEmptyString(instanceProfile)) {
    throw new WorkerProviderError("Crabbox AWS instance profile must be empty for cloud workers");
  }
}
```

**Hetzner Desktop 要求托管协调器**：
```typescript
async function assertHetznerDesktopHasManagedCoordinator(...) {
  const view = isRecord(config) ? config : undefined;
  if (nonEmptyString(view?.coordinator) && view?.brokerMode === "managed") return;
  throw new WorkerProviderError("...");
}
```

### 5. 心跳管理

`createCrabboxHeartbeatManager` 管理多个 lease 的心跳定时器：

- **周期计算**：`min(max(5000, idleTimeoutMs/3), max(1, floor(idleTimeoutMs/2)))`
- **失败处理**：区分永久失败（provider 不支持 heartbeat）和 transient 失败
- **版本检查**：需要 Crabbox >= v0.44.0 支持 `heartbeat` 命令

### 6. Warm Image 预热镜像

`createCrabboxWarmImageManager` 实现 checkpoint fork 机制：

```typescript
const WARM_IMAGE_RETENTION_MS = 14 * 24 * 60 * 60 * 1_000;  // 14天
const WARM_IMAGE_REFRESH_MS = 24 * 60 * 60 * 1_000;         // 24小时刷新
const WARM_IMAGE_MAX_ENTRIES = 128;
```

**关键命令**：
- `checkpoint scrub`：清理 worker 状态（`~/.openclaw/cloud-workers` + `~/.openclaw-worker/workspaces`）
- `checkpoint create`：创建 native checkpoint
- `checkpoint fork`：从 checkpoint  fork 新 lease
- `checkpoint inspect --verify`：验证 checkpoint 可用性
- `checkpoint delete`：删除旧 checkpoint

**竞争处理**：
- 单飞（single-flight）capture  reservation
- 并发 fork 检测（通过 `registerIfAbsent` / `update` CAS）
- 过期清理（14 天 retention + 24 小时 refresh）

### 7. Desktop Setup（XFCE）

`createCrabboxWorkerDesktopSetup` 生成大型 shell script，在云 box 内：

1. **环境准备**：`DISPLAY=:99`，绑定 XFCE session 的 D-Bus
2. **Browser Launcher**：
   - `/usr/local/bin/openclaw-worker-browser`（监听 CDP 9222）
   - 启动 `crabbox-browser` with remote-debugging
   - 20s CDP ready 等待
3. **Terminal Launcher**：`xfce4-terminal` 直接 nohup
4. **Wallpaper**：base64 解码写入 `~/.local/share/backgrounds/openclaw-worker.png`
5. **xfdesktop re-bind**：杀死旧 renderer，绑定到 worker session

**Desktop Endpoint**：
```typescript
{ protocol: "rfb", port: 5900, passwordFilePath: "/var/lib/crabbox/vnc.password",
  apps: [{ id: "browser", executablePath, cdpPort: 9222 }, { id: "terminal" }] }
```

### 8. Node Enrollment

`createCrabboxNodeEnrollmentSetup` 生成 worker 端 bootstrap script：

- **connect 模式**：写入 setup-code 到 `~/.openclaw/cloud-workers/{leaseId}/setup-code`
- **node run 模式**：直接启动 ephemeral node
- **Codex remote-exec 验证**（硬约束）：
  1. 插件必须是官方 `@openclaw/codex`，版本精确匹配
  2. `@openclaw/codex` 必须通过 npm 安装
  3. 必须存在 platform-native `codex` 可执行文件
  4. 在非 bundled 情况下，必须创建 `~/.openclaw/npm/projects/codex/node_modules/@openclaw/codex` 符号链接

### 9. Doctor 健康检查

`registerCrabboxWorkerProviderDoctorChecks` 注册：
- **检查 ID**：`crabbox/cloud-worker-profiles`
- **探测目标**：所有 `cloudWorkers.profiles.*` 中 provider 为 crabbox 的配置
- **检查内容**：
  - Crabbox binary 是否存在且可执行
  - 版本 >= 0.41.1
- **修复提示**：指导用户安装或配置 binary 路径

## CLI 接口契约

Crabbox 扩展调用以下 CLI 子命令：

| 子命令 | 用途 | 关键参数 | 超时 |
|--------|------|---------|------|
| `config show --json` | 读取当前配置 | --json | LIFECYCLE |
| `warmup --provider --network public --tailscale=false --id --ttl --idle-timeout --lease-id --slug --keep=true` | 预热云 box | --class, --desktop, --browser | PROVISION |
| `inspect --provider --network public --id --json` | 查询租约状态 | --wait (machine0) | LIFECYCLE |
| `status --provider ...` | 等待 ready（仅 machine0） | --wait-timeout | MACHINE0_READY |
| `heartbeat --provider --id --idle-timeout --json` | 心跳保活 | --idle-timeout | HEARTBEAT_TIMEOUT |
| `stop --provider --id` | 停止租约 | - | LIFECYCLE |
| `run --provider ... --id ... --keep=true --no-sync --script-stdin` | 执行 setup script | --allow-env, --env-from-profile | SETUP |
| `checkpoint scrub` | 清理 worker 状态 | - | 60s |
| `checkpoint create --provider --id --mode native --wait=false --json` | 创建镜像 | --strategy image (machine0) | 180s/600s |
| `checkpoint inspect --verify --json` | 验证镜像 | - | 60s |
| `checkpoint fork --provider --lease-id --class --slug --json` | fork 镜像 | - | dynamic |
| `checkpoint delete <id>` | 删除镜像 | - | 60s |

## 超时配置

```typescript
CRABBOX_LIFECYCLE_TIMEOUT_MS        // 通用生命周期命令
CRABBOX_WARMUP_TIMEOUT_MS           // 预热
CRABBOX_DESKTOP_WARMUP_TIMEOUT_MS   // 桌面预热
CRABBOX_SETUP_TIMEOUT_MS            // setup script
CRABBOX_NODE_ENROLLMENT_TIMEOUT_MS  // 节点注册
CRABBOX_HEARTBEAT_TIMEOUT_MS        // 心跳
CRABBOX_READY_POLL_INTERVAL_MS      // ready 轮询间隔
CRABBOX_MACHINE0_READY_WAIT_TIMEOUT // machine0 等待
```

## 可二次开发性分析

### 扩展点

1. **新增 Provider**：参照 crabbox 扩展，实现 `WorkerProvider` 接口
2. **修改 CLI 桥接**：替换 `runCrabboxCommand` 为自定义 transport
3. **warm-image 策略**：调整 retention/refresh/capture 超时
4. **desktop-setup**：替换 XFCE 为其他桌面环境（GNOME/KDE）

### 安全边界

- **必须使用 Crabbox 0.41.1+**：固定 lease ID 支持
- **AWS instance profile 强制为空**：防止 IAM 角色泄漏
- **Tailscale 强制禁用**：云 worker 必须走 public network
- **setupEnv 限制**：最多 16 个 env var，POSIX 命名，禁止 `CRABBOX_ENV_ALLOW`
- **环境变量注入隔离**：通过临时文件 `setup.env`（mode 0o600）+ `CRABBOX_ENV_ALLOW=,` 限制继承

## 与主仓库的集成方式

Crabbox 独立仓库（`openclaw/crabbox`）提供：
- CLI 二进制（Go 实现）
- cloud worker backend（AWS/Hetzner/machine0 等 provider）
- coordinator / broker 服务

OpenClaw 主仓的 `extensions/crabbox` 是：
- plugin-sdk 扩展，注册 `WorkerProvider`
- 纯 TS/JS，无 provider 实现细节
- 通过 CLI 子进程与独立仓库交互

## 总结

Crabbox 扩展是 OpenClaw 云执行能力的 CLI 桥接层。核心设计：
- **固定 lease ID**：幂等 provision，支持重放
- **warm-image checkpoint**：14 天 retention，fork 快速启动
- **三重超时体系**：provision / lifecycle / heartbeat
- **security-first**：AWS profile 空、Tailscale 禁用、env 隔离
- **desktop 支持**：XFCE + CDP + RFB 完整桌面堆栈

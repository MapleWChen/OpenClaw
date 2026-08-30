---
title: Crabbox启动与配置模型深挖
summary: 深挖Crabbox CLI启动流程（kong路由/50+命令）、Config多层级配置加载与信任模型、init项目检测与 scaffolding、bootstrap远程启动（Linux cloud-init/Windows PowerShell/macOS bash）及安全设计
type: 方案
status: 有效
updated: 2026-08-29
---

# Crabbox启动与配置模型深挖

## 1. CLI启动流程

### 1.1 入口与命令路由
**文件**：`internal/cli/app.go` + `cli_kong.go`

**启动链**：
```
main() → Run(ctx, args) → runKong(ctx, args) → kong.Parse() → kctx.Run(app)
```

**关键设计**：
- `runKong` 使用 `github.com/alecthomas/kong` 框架，`crabboxKongCLI` 结构体定义所有顶级命令
- ~50个顶级命令，分为：
  - **直接命令**：`init/login/logout/whoami/doctor/run/...`（通过 `directCommandHelp` 短路到具体方法）
  - **命令组**：`actions/adapter/admin/artifacts/bench/cache/capsule/checkpoint/config/desktop/job/machine/media/pool/pond`（子命令通过嵌套struct实现）
- `normalizeKongHelpArgs` 将 `help <cmd>` 转换为 `<cmd> --help`

### 1.2 App结构体
```go
type App struct {
    Stdout, Stderr io.Writer
    Stdin          io.Reader
    runOutcome             *shardRunOutcome
    workspaceOwnerAcquirer func(context.Context, SSHTarget, string, io.Writer) (*workspaceOwner, error)
}
```

## 2. Config配置模型

### 2.1 多层级加载策略
**文件**：`internal/cli/config.go`（`loadConfigWithOverrides`）

**加载顺序**（后加载覆盖先加载）：
1. `baseConfig()`：编译期默认值（provider=hetzner, class=beast, TargetOS=linux等）
2. 配置文件（按优先级）：
   - `CRABBOX_CONFIG`环境变量指定路径
   - 用户config：`~/.config/crabbox/config.yaml`（**trusted**）
   - 仓库config：`crabbox.yaml` / `.crabbox.yaml`（**untrusted**）
3. 环境变量：`applyEnv(&cfg)`
4. 命令行覆盖：`--provider` / `--coordinator` 等
5. Provider默认值：`applyProviderConfigDefaults(&cfg)`
6. 规范化：`normalizeTargetConfig` / `canonicalizeConfigProvider` / `routeConfiguredProvider`

### 2.2 信任模型
```go
type configPathTrust struct {
    trusted        bool
    repositoryRoot string
}
```

- **trusted=true**：用户config（`~/.config/crabbox/config.yaml`），允许设置凭据
- **trusted=false**：仓库config（`.crabbox.yaml`），禁止设置凭据（API key/token会被标记来源）
- 仓库config中设置的provider仅标记为 `providerSelectionRepoConfig`，不覆盖用户显式设置

### 2.3 Config结构体（超大配置对象）
**关键字段**：
```go
type Config struct {
    // 通用
    Profile, Provider, TargetOS, Architecture, Class string
    Sync                          SyncConfig
    Run                           RunConfig
    EnvAllow                      []string
    Capacity                      CapacityConfig
    Actions                       ActionsConfig
    SSHUser, SSHKey, SSHPort      string
    WorkRoot                      string
    TTL, IdleTimeout              time.Duration
    // 80+ provider子配置
    AWS, Azure, GCP, LocalContainer, Cloudflare, Lambda ...
}
```

**显式标记模式**：几乎所有字段都有对应的 `xxxExplicit bool` 标记，用于追踪用户是否显式设置：
```go
AWSRegion               string
awsRegionExplicit       bool  // 追踪是否用户显式设置
```

### 2.4 环境变量注入
`applyEnv(&cfg)` 支持的环境变量示例：
- `CRABBOX_COORDINATOR` / `CRABBOX_PROVIDER` / `CRABBOX_TARGET`
- `CRABBOX_SSH_FALLBACK_PORTS` / `CRABBOX_IDLE_TIMEOUT`
- Provider专属：`HCLOUD_TOKEN` / `CRABBOX_MORPH_API_KEY` / `AWS_PROFILE` 等

## 3. Init项目初始化

### 3.1 生成文件
**文件**：`internal/cli/init.go`

`crabbox init` 生成：
1. `.crabbox.yaml`：项目级配置（profile/class/sync/env/ssh/cache/jobs）
2. `.github/workflows/crabbox.yml`：GitHub Actions hydration workflow
3. `.agents/skills/crabbox/SKILL.md`：Agent skill定义

### 3.2 项目检测（init_detect.go）
**检测逻辑**：
- `go.mod` → `go test ./...`
- `package.json` → `test:ci` > `test` > `check` > `build` 脚本选择
- `Cargo.toml` → `cargo test`
- `Makefile` → `make test`
- 自动推断包管理器（pnpm/yarn/npm/bun）和lockfile
- 自动设置sync exclude（`node_modules/.npm/.yarn/cache/.pnpm-store/target/dist`）

### 3.3 默认配置模板
```yaml
profile: <repo-name>-check
class: beast
capacity:
  market: spot
  strategy: most-available
  fallback: on-demand-after-120s
sync:
  delete: true
  gitSeed: true
  gitOverlay: false
  timeout: 15m
  warnFiles: 50000
  warnBytes: 5GB
  failFiles: 150000
  failBytes: 20GB
```

## 4. Bootstrap远程启动

### 4.1 Linux（cloud-init）
**文件**：`internal/cli/bootstrap.go`（`cloudInit`）

**生成cloud-config YAML**：
- **users**：创建crabbox用户（sudo权限）+ 注入SSH公钥
- **write_files**：
  - `/etc/ssh/sshd_config.d/99-crabbox-port.conf`：自定义SSH端口
  - `/usr/local/bin/crabbox-ready`：就绪验证脚本（git/rsync/curl/jq/tmux/flock）
  - Desktop模式：systemd service（crabbox-xvfb/crabbox-desktop/crabbox-desktop-session）
  - Wayland模式：labwc + wayvnc + dbus-run-session
- **runcmd**：
  - `retry` 函数（8次重试，指数退避）
  - `apt-get update` + `apt-get install`（仅最小依赖：ca-certificates/curl/git/jq/rsync/tmux）
  - 创建工作目录 `/work/crabbox`
  - 重启ssh服务
  - `touch /var/lib/crabbox/bootstrapped`

**设计要点**：
- **不安装项目运行时**（不预装go/node/pnpm/docker），由hydration步骤安装
- **就绪验证**：`crabbox-ready` 脚本检查必要工具 + workdir可写
- **Tailscale集成**：可选安装，支持pinned binary或package两种模式

### 4.2 Windows（PowerShell）
**文件**：`internal/cli/bootstrap.go` + `bootstrap_generated.go`

**三种模式**：
1. **Normal Desktop**：
   - 创建本地管理员用户（随机18位密码）
   - 安装Win32-OpenSSH（SHA256校验）
   - 配置sshd_config（多端口、HostKey、PubkeyOnly）
   - 安装Git for Windows
   - 安装TightVNC（MSI静默安装，配置VNC密码和loopback）
   - 配置自动登录（AutoAdminLogon + DefaultPassword）
   - 重启进入桌面
2. **WSL2**：
   - 启用WSL/VirtualMachinePlatform/HypervisorPlatform特性
   - 设置bcdedit hypervisorlaunchtype
   - 下载Ubuntu Noble rootfs（SHA256校验）
   - `wsl --import` + `wsl --set-default`
   - WSL内执行linux-setup.sh（apt install + trufflehog安装）
   - 重启进入WSL
3. **Native（无桌面）**：
   - 仅安装SSH + Git，不安装VNC

**安全设计**：
- `Assert-CrabboxFileSHA256`：所有下载 artifact 均校验SHA256
- 密码策略：`Cb1!` + Base64随机18位，满足大小写+数字+特殊字符
- icacls权限：credential文件仅User/Administrators/System可访问

### 4.3 macOS（bash）
**文件**：`internal/cli/bootstrap.go`（`sharedMacOS`）

- 创建用户 + 设置VNC密码（16位随机）
- 配置sshd_config（crabbox端口标记）
- 启用Screen Sharing（Apple VNC）
- `crabbox-ready` 验证：rsync/curl/SSH端口/VNC端口

## 5. 关键安全设计

### 5.1 配置信任边界
- 仓库config（`.crabbox.yaml`）标记为untrusted，禁止设置凭据
- 凭据来源追踪：`credentialProvenance` 记录每个敏感字段的来源

### 5.2 Bootstrap hermetic性
- Linux：cloud-init的 `#cloud-config` 仅声明式配置，runcmd中使用 `/usr/bin/env -i` 清空环境
- Windows：PowerShell脚本开头设置 `$ErrorActionPreference = "Stop"`，所有下载校验SHA256
- 所有远程脚本禁止交互式提示

### 5.3 幂等性
- `crabbox-ready` 标记文件 `/var/lib/crabbox/bootstrapped`
- Windows setup-complete标记
- idempotent设计：重复bootstrap不破坏现有配置

## 6. 工程价值与二次开发点

### 6.1 可复用的配置框架
- 多层级配置加载（编译默认→文件→环境→命令行）+ 信任模型可直接复用于任何需要安全配置管理的CLI工具
- 显式标记模式（`xxxExplicit bool`）可精确定位用户配置来源

### 6.2 可复用的bootstrap模板
- `cloudInit*` 系列函数生成的cloud-config可直接用于任何需要在云虚拟机中预配置SSH+工具的场景
- `sharedWindowsCore` 的PowerShell hermetic脚本（SHA256校验+权限控制）是Windows远程配置的安全模板

### 6.3 项目检测引擎
- `init_detect.go` 的多语言项目检测（Go/Node/Rust/Make）可复用于任何需要自动识别项目类型的工具

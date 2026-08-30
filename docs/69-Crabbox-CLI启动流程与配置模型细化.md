---
title: Crabbox CLI启动流程与配置模型细化
summary: 对 Crabbox CLI 启动流程、配置加载、多层级覆盖、provider 路由与 trust 模型的完整分析。
type: 报告
status: 有效
updated: 2026-08-30
---

# Crabbox CLI启动流程与配置模型细化

## 一、启动流程概览

```
main.go
  └── cli.Run(ctx, args)
        ├── 信号处理（SIGINT/SIGTERM）
        ├── 特殊模式：__vercel-sandbox-bridge
        └── 标准 CLI 路由
              ├── 解析命令行参数
              ├── 加载配置（多源覆盖）
              ├── Provider 路由
              ├── 命令执行
              └── 错误处理（ExitError）
```

### 1.1 入口点

```go
// cmd/crabbox/main.go
func main() {
    ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
    defer stop()
    args := os.Args[1:]
    if len(args) > 0 && args[0] == "__vercel-sandbox-bridge" {
        err = vercelsandbox.RunBridgeCLI(ctx, os.Stdin, os.Stdout, os.Stderr)
    } else {
        err = cli.Run(ctx, args)
    }
    // ExitError 处理
}
```

**设计要点**：
- 使用 `signal.NotifyContext` 统一处理中断信号
- `__vercel-sandbox-bridge` 是嵌入式子命令，供 Vercel Sandbox 使用
- 所有 provider 通过 `import _ "github.com/openclaw/crabbox/internal/providers/all"` 注册

---

## 二、配置加载模型

### 2.1 配置源优先级（从低到高）

| 优先级 | 来源 | 路径/格式 | 说明 |
|--------|------|----------|------|
| 1 | 编译默认值 | Go 常量 | `baseConfig()` |
| 2 | 用户配置目录 | `~/.config/crabbox/config.yaml` | 用户级全局配置 |
| 3 | 项目配置 | `crabbox.yaml` / `.crabbox.yaml` | 项目级配置 |
| 4 | 环境变量 | `CRABBOX_*` | 覆盖文件配置 |
| 5 | 命令行参数 | `--flag` | 最高优先级 |

### 2.2 配置路径解析

```go
func configPaths() []string {
    // 1. CRABBOX_CONFIG 环境变量（单文件，最高优先）
    if explicit := os.Getenv("CRABBOX_CONFIG"); explicit != "" {
        return []string{explicit}
    }
    // 2. 用户配置目录
    if userPath := userConfigPath(); userPath != "" {
        paths = append(paths, userPath)
    }
    // 3. 项目本地配置
    for _, path := range []string{"crabbox.yaml", ".crabbox.yaml"} {
        if _, err := os.Stat(path); err == nil {
            paths = append(paths, path)
        }
    }
    return paths
}
```

### 2.3 Trust 模型

```go
type configTrust struct {
    trust    bool
    source   string
}
```

| 配置源 | Trust 级别 | 影响 |
|--------|-----------|------|
| `CRABBOX_CONFIG` | 显式指定 | 完全信任 |
| 用户配置目录 | 受信任 | 可覆盖敏感字段 |
| `crabbox.yaml` | 需分类 | `Freestyle.APIURL` 等字段会被排除 |
| 环境变量 | 受信任 | 可覆盖所有字段 |

**安全设计**：非受信任配置文件中的 `Freestyle.APIURL` 会被重置，防止项目级配置劫持 API 端点。

---

## 三、baseConfig 默认值

```go
func baseConfig() Config {
    return Config{
        Profile:          "default",
        Provider:         "hetzner",      // 默认 provider
        TargetOS:         "linux",        // 默认目标 OS
        Architecture:     ArchitectureAMD64,
        DesktopEnv:       desktopEnvXFCE,
        Network:          NetworkAuto,    // 自动网络选择
        Class:            "beast",        // 最大规格
        BrokerMode:       BrokerModeManaged,
        BrokerAutoWebVNC: true,
        Location:         "fsn1",         // Hetzner 默认区域
        AWSRegion:        "eu-west-1",
        AzureLocation:    "eastus",
        AzureResourceGroup: "crabbox-leases",
        // ... 各 provider 默认镜像
    }
}
```

**默认 Provider 策略**：Hetzner（欧洲，性价比高），但 Azure/AWS/GCP 均有完整默认配置。

---

## 四、配置加载流程

```go
func loadConfigWithOverrides(coordinator, provider string) (Config, error) {
    cfg := baseConfig()
    
    // 1. 应用所有配置文件（按优先级顺序）
    for _, path := range configPaths() {
        trust := classifyConfigPath(path)
        applyConfigFile(&cfg, path, trust)
    }
    
    // 2. 应用环境变量
    applyEnv(&cfg)
    
    // 3. 应用 coordinator/provider 覆盖
    if coordinator != "" { cfg.Coordinator = coordinator }
    if provider != "" { setProviderSelection(&cfg, provider, providerSelectionFlag) }
    
    // 4. 规范化与路由
    normalizeBrokerConfig(&cfg)
    canonicalizeConfigProvider(&cfg)
    routeConfiguredProvider(&cfg)
    applyProviderConfigDefaults(&cfg)
    
    // 5. 目标与网络验证
    normalizeTargetConfig(&cfg)
    validateTargetConfig(cfg)
    validateNetworkConfig(cfg)
    
    // 6. 自动推断 server type
    if cfg.ServerType == "" {
        cfg.ServerType = serverTypeForConfig(cfg)
    }
    
    return cfg, nil
}
```

### 4.1 关键步骤详解

#### 4.1.1 applyConfigFile

```go
func applyConfigFile(cfg *Config, path string, trust configTrust) error {
    fileCfg, err := readFileConfig(path)
    // 合并 fileCfg → cfg
    // 非受信任配置：排除 Freestyle.APIURL
    if !trust.trusted {
        cfg.Freestyle.APIURL = freestyleAPIURL
    }
}
```

#### 4.1.2 routeConfiguredProvider

```go
func routeConfiguredProvider(cfg *Config) error {
    // Azure 特殊路由：--azure-backend=dynamic-sessions → provider=azure-dynamic-sessions
    // 其他 provider 保持原名
}
```

#### 4.1.3 applyProviderConfigDefaults

```go
func applyProviderConfigDefaults(cfg *Config) {
    // 根据选定的 provider 应用默认值
    // 如 Azure 默认 resource group、GCP 默认 zone 等
}
```

---

## 五、Provider 路由系统

### 5.1 Provider 注册

```go
// 每个 provider 在 init() 中注册
func init() {
    core.RegisterProvider(Provider{})
}
```

**注册表**：
```go
var providers = map[string]Provider{}
func RegisterProvider(p Provider) { providers[p.Name()] = p }
```

### 5.2 Provider 接口

```go
type Provider interface {
    Name() string
    Aliases() []string
    Spec() ProviderSpec
    RegisterFlags(fs *flag.FlagSet, defaults Config) any
    RouteConfig(cfg *Config, fs *flag.FlagSet, values any) error
    ApplyFlags(cfg *Config, fs *flag.FlagSet, values any) error
    Configure(cfg Config, rt Runtime) (Backend, error)
    ConfigureDoctor(cfg Config, rt Runtime) (DoctorBackend, error)
    NativeCheckpointCapability(req NativeCheckpointRequest) (NativeCheckpointCapability, bool)
    ApplyNativeCheckpointForkConfig(req NativeCheckpointForkRequest) error
    ApplyNativeCheckpointForkFlags(cfg *Config, fs *flag.FlagSet, values any) error
    ServerTypeForConfig(cfg Config) string
    ServerTypeForClass(class string) string
    ClassProfiles() []ProviderClassProfile
    ClassSpecs() []ClassSpec
}
```

### 5.3 Provider 路由标志

| Provider | 路由标志 | 说明 |
|---------|---------|------|
| azure | `--azure-backend` | vm / dynamic-sessions |
| 其他 | 无 | 直接使用 provider name |

**路由逻辑**：
```go
func (Provider) RouteConfig(cfg *Config, fs *flag.FlagSet, values any) error {
    backend := cfg.AzureBackend
    if fs != nil && core.FlagWasSet(fs, "azure-backend") {
        backend = *flags.Backend
    }
    normalized, err := core.NormalizeAzureBackend(backend)
    if normalized == core.AzureBackendDynamicSessions {
        cfg.Provider = "azure-dynamic-sessions"
    } else {
        cfg.Provider = "azure"
    }
}
```

---

## 六、目标 OS 与架构

### 6.1 目标 OS

```go
const (
    TargetLinux   = "linux"
    TargetWindows = "windows"
    TargetMacOS   = "macos"
)
```

### 6.2 Windows Mode

```go
const (
    WindowsModeNormal = "normal"
    WindowsModeWSL2   = "wsl2"
)
```

### 6.3 架构

```go
const (
    ArchitectureAMD64 = "amd64"
    ArchitectureARM64 = "arm64"
)
```

### 6.4 目标规范化

```go
func normalizeTargetConfig(cfg *Config) {
    // 自动推断目标 OS
    // 处理 Windows mode 默认值
    // 验证架构与 provider 兼容性
}
```

---

## 七、Class 与 Server Type

### 7.1 Class Profiles

```go
type ProviderClassProfile struct {
    Class        string
    Target       string
    WindowsMode  string
    Architecture string
    Machines     []ProviderClassMachine
}

type ProviderClassMachine struct {
    Type     string
    VCPU     *int
    Memory   *ProviderMemory
    GPUs     []ProviderGPU
}
```

### 7.2 预定义 Class

| Class | 典型规格 | 适用场景 |
|-------|---------|---------|
| tiny | 2 vCPU / 8 GB | 轻量任务 |
| small | 8 vCPU / 32 GB | 标准开发 |
| standard | 32 vCPU / 128 GB | 大型项目 |
| fast | 64 vCPU / 256 GB | 高性能计算 |
| large | 96 vCPU / 384 GB | 大规模测试 |
| beast | 192 vCPU / 768 GB | 极限负载 |

### 7.3 Server Type 推断

```go
func serverTypeForConfig(cfg Config) string {
    if cfg.ServerTypeExplicit {
        return cfg.ServerType
    }
    // 通过 Class Profiles 匹配
    candidates := ProviderClassCandidatesForProfiles(classProfiles, cfg)
    return candidates[0]
}
```

---

## 八、Broker 模式

### 8.1 Broker Mode

```go
type BrokerMode string
const (
    BrokerModeManaged     BrokerMode = "managed"      // 自动管理
    BrokerModeRegistered  BrokerMode = "registered"   // 手动注册
)
```

### 8.2 配置项

| 字段 | 说明 |
|------|------|
| `BrokerMode` | managed（默认）/ registered |
| `BrokerURL` | Broker 服务地址 |
| `BrokerLoginRedirectOrigins` | OAuth 重定向来源 |
| `BrokerAutoWebVNC` | 自动启动 WebVNC |

### 8.3 规范化

```go
func normalizeBrokerConfig(cfg *Config) error {
    mode, err := normalizeBrokerMode(string(cfg.BrokerMode))
    cfg.BrokerMode = mode
    if mode == BrokerModeRegistered && strings.TrimSpace(cfg.Coordinator) == "" {
        return exit(2, "broker.mode=registered requires broker.url or coordinator")
    }
}
```

---

## 九、环境变量覆盖

### 9.1 常见环境变量

| 环境变量 | 对应配置 | 说明 |
|---------|---------|------|
| `CRABBOX_PROVIDER` | `Provider` | 默认 hetzner |
| `CRABBOX_TARGET_OS` | `TargetOS` | linux/windows/macos |
| `CRABBOX_CLASS` | `Class` | beast 等 |
| `CRABBOX_COORDINATOR` | `Coordinator` | Cloudflare Worker URL |
| `CRABBOX_CONFIG` | - | 显式配置文件路径 |
| `CRABBOX_TAILSCALE_AUTH_KEY` | `Tailscale.AuthKey` | Tailscale 认证密钥 |
| `CRABBOX_TAILSCALE_INSTALL_MODE` | - | pinned/default |
| `CRABBOX_TAILSCALE_VERSION` | - |  pinned 模式版本 |
| `CRABBOX_TAILSCALE_SHA256_AMD64` | - | AMD64 包校验和 |
| `CRABBOX_TAILSCALE_SHA256_ARM64` | - | ARM64 包校验和 |
| `TS_CONTROL_URL` | - | 自托管 Tailscale 控制平面 |

### 9.2 applyEnv 逻辑

```go
func applyEnv(cfg *Config) error {
    // 遍历所有 CRABBOX_* 环境变量
    // 转换为配置字段
    // 支持嵌套字段：CRABBOX_AZURE_LOCATION → cfg.AzureLocation
}
```

---

## 十、可二次开发点

| 方向 | 说明 |
|------|------|
| **新增配置源** | 在 `configPaths()` 添加新的配置路径（如 Consul、etcd） |
| **自定义 Trust 策略** | 修改 `classifyConfigPath` 调整信任级别 |
| **Provider 扩展** | 新 provider 只需实现 `Provider` 接口 + `init()` 注册 |
| **Class Profile 扩展** | 在 `buildClassProfiles` 添加新的 class/machine 组合 |
| **启动 hook** | 在 `loadConfigWithOverrides` 添加自定义验证或转换 |

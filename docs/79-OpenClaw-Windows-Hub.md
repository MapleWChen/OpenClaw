---
title: OpenClaw Windows Hub
summary: 对 Crabbox/OpenClaw 在 Windows 平台上的完整支持分析，包含原生 CLI、Windows Sandbox Provider、传输工具链、交互端支持与二次开发性评估。
type: 报告
status: 有效
updated: 2026-08-30
---

# OpenClaw Windows Hub

## 一、Windows 支持概览

Crabbox/OpenClaw 在 Windows 平台上提供多层次支持：

| 层次 | 支持状态 | 说明 |
|------|----------|------|
| **原生 CLI** | ✅ 完全支持 | `crabbox.exe` 原生 Windows 二进制 |
| **Windows Sandbox** | ✅ 支持 | 本地隔离 Windows 运行时 |
| **Azure Windows** | ✅ 支持 | Azure 云 Windows 实例 |
| **传输工具链** | ✅ WSL2 + MSYS2 | 两种传输路径 |
| **WebVNC** | ✅ 支持 | 浏览器 VNC 访问 |
| **Code Viewer** | ✅ 支持 | 浏览器代码查看 |
| **Desktop** | ❌ 不支持 | 无原生 Windows Desktop 客户端 |
| **Control UI** | ⚠️ 浏览器 | 通过 Web 界面管理 |

---

## 二、原生 CLI 支持

### 2.1 系统要求

```
- Windows 10 version 1709 或更高
- Windows Server 2019 或更高
- 支持 amd64 和 arm64 架构
```

### 2.2 传输工具链

**路径 1：WSL2（推荐）**
```powershell
wsl.exe --install --distribution Ubuntu
wsl.exe --set-default Ubuntu
wsl.exe --distribution Ubuntu -- bash -lc 'sudo apt-get install -y rsync openssh-client'
```

**路径 2：MSYS2（x64 无 WSL）**
```powershell
# 下载 MSYS2
$msysURL = "https://github.com/msys2/msys2-installer/releases/download/2026-06-11/msys2-base-x86_64-20260611.sfx.exe"
& $msysBash -lc 'pacman -Sy --needed --noconfirm rsync openssh'
```

### 2.3 SSH 控制

```powershell
# Crabbox 使用 System32 OpenSSH 进行控制命令
%WINDIR%\System32\OpenSSH\ssh.exe
```

**关键设计**：
- 传输工具（rsync）使用与它同目录的 MSYS2 ssh.exe
- 控制命令使用 System32 OpenSSH
- 禁止混用 MSYS2/Cygwin rsync 与 System32 OpenSSH

---

## 三、Windows Sandbox Provider

### 3.1 架构

```go
Provider: windows-sandbox
Aliases: wsb, windows-sandbox-provider
Targets: native Windows only
Brokered: no（本地 CLI 直接运行）
```

### 3.2 工作原理

1. 生成临时 `.wsb` 文件
2. 映射主机工作区到沙箱 `C:\crabbox-work`
3. 通过沙箱 logon 命令运行请求
4. 流式传输 stdout/stderr 日志
5. 关闭沙箱（除非 `--keep`）

### 3.3 配置选项

| Flag | 说明 |
|------|------|
| `--windows-sandbox-workdir` | 工作目录 |
| `--windows-sandbox-temp-root` | 临时根目录 |
| `--windows-sandbox-networking` | 网络（enable/disable/default） |
| `--windows-sandbox-vgpu` | 虚拟 GPU |
| `--windows-sandbox-clipboard` | 剪贴板 |
| `--windows-sandbox-protected-client` | 受保护客户端 |
| `--windows-sandbox-audio-input` | 音频输入 |
| `--windows-sandbox-video-input` | 视频输入 |
| `--windows-sandbox-printer-redirection` | 打印机重定向 |
| `--windows-sandbox-memory-mb` | 内存大小 |

### 3.4 限制

- 一次只能运行一个 Windows Sandbox 实例
- 不支持 `warmup`、`list`、`status`、`stop` 持久化生命周期
- 不支持 `--lease-output`
- 不支持 `--sync-only`
- 不支持 `--windows-mode wsl2`
- 不支持跟踪符号链接

---

## 四、Azure Windows 支持

### 4.1 Provider 特性

```go
func (Provider) Spec() core.ProviderSpec {
    return core.ProviderSpec{
        Targets: []core.TargetSpec{
            {OS: core.TargetWindows},  // Windows
            {OS: core.TargetLinux},    // Linux
        },
        Features: core.FeatureSet{
            core.FeatureSSH,
            core.FeatureCrabboxSync,
            core.FeatureCleanup,
            core.FeatureTailscale,
        },
    }
}
```

Azure 是唯一同时支持 Windows 和 Linux 的 provider。

---

## 五、Windows 交互端

### 5.1 无原生客户端

OpenClaw **没有**原生 Windows Desktop 客户端（如 Electron 应用）。Windows 用户通过以下方式交互：

| 交互方式 | 技术 | 说明 |
|----------|------|------|
| **CLI** | `crabbox.exe` | 命令行工具 |
| **Web 界面** | 浏览器 | Portal、VNC、Code Viewer |
| **WebVNC** | 浏览器 VNC | 远程桌面访问 |
| **Code Viewer** | 浏览器 WebSocket | 代码查看 |

### 5.2 WebVNC

```typescript
// VNC 通过浏览器访问
if (parts[0] === "v1" && parts[1] === "leases" && parts[3] === "webvnc") {
    return await this.webVNCAgent(request, parts[2]);
}
```

### 5.3 Code Viewer

```typescript
// 代码查看通过 WebSocket
if (parts[0] === "v1" && parts[1] === "leases" && parts[3] === "code") {
    return await this.codeAgent(request, parts[2]);
}
```

---

## 六、二次开发性评估

### 6.1 Windows 客户端开发

| 方向 | 可行性 | 说明 |
|------|--------|------|
| **Electron 客户端** | ✅ 可行 | 基于 Web 技术栈 |
| **WPF 客户端** | ✅ 可行 | .NET 生态 |
| **WinUI 3 客户端** | ✅ 可行 | 现代 Windows 原生 |
| **终端模拟器** | ✅ 可行 | 集成 Crabbox CLI |
| **VNC 客户端** | ✅ 可行 | 原生性能更好 |

### 6.2 Windows Provider 扩展

| 方向 | 说明 |
|------|------|
| **Hyper-V Provider** | 添加 Hyper-V 虚拟机 provider |
| **Docker Desktop Provider** | 添加 Docker Desktop 容器 provider |
| **WSL2 Provider** | 添加 WSL2 发行版 provider |
| **本地 VM** | 添加 VirtualBox/VMware 支持 |

### 6.3 Windows 特性集成

| 方向 | 说明 |
|------|------|
| **Win32 API** | 调用 Windows 原生 API |
| **PowerShell 集成** | 通过 PowerShell 执行命令 |
| **Windows 事件日志** | 集成系统日志 |
| **Active Directory** | 企业认证集成 |
| **SMB 共享** | 文件系统共享 |

---

## 七、与 macOS/Linux 对比

| 维度 | Windows | macOS | Linux |
|------|---------|-------|-------|
| 原生 CLI | ✅ crabbox.exe | ✅ 单二进制 | ✅ 单二进制 |
| 传输工具 | WSL2/MSYS2 | rsync/ssh | rsync/ssh |
| Sandbox | Windows Sandbox | ✅ | ✅ |
| 云 Provider | Azure | AWS/GCP/Azure | 全支持 |
| Desktop 客户端 | ❌ | ❌ | ❌ |
| Web 交互 | ✅ | ✅ | ✅ |
| 二次开发 | ✅ .NET/Electron | ✅ Swift/Electron | ✅ Go/Electron |

---

## 八、技术栈总结

### 8.1 Windows 客户端技术栈

| 层次 | 技术选项 |
|------|----------|
| **框架** | Electron / WPF / WinUI 3 |
| **终端** | xterm.js / Windows Terminal |
| **VNC** | noVNC / 原生 VNC 库 |
| **网络** | Node.js net / .NET Socket |
| **认证** | OAuth 2.0 / GitHub App |
| **存储** | SQLite / IndexedDB |

### 8.2 推荐架构

```
┌─────────────────────────────────────┐
│         Electron 主进程              │
│  ┌─────────────┐  ┌──────────────┐ │
│  │ Crabbox CLI │  │ 配置管理     │ │
│  │ 子进程      │  │ (JSON/YAML)  │ │
│  └─────────────┘  └──────────────┘ │
├─────────────────────────────────────┤
│          Electron 渲染进程            │
│  ┌─────────────┐  ┌──────────────┐ │
│  │ 终端 (xterm)│  │ VNC (noVNC)  │ │
│  │ + SSH       │  │ + WebSocket  │ │
│  └─────────────┘  └──────────────┘ │
├─────────────────────────────────────┤
│         Crabbox Worker API           │
│     (Cloudflare Worker + DO)         │
└─────────────────────────────────────┘
```

---

## 九、可二次开发点

| 方向 | 说明 |
|------|------|
| **原生 Windows 客户端** | 开发 Electron/WPF 桌面应用 |
| **Windows Sandbox 增强** | 支持更多配置选项、快照 |
| **Hyper-V Provider** | 添加 Hyper-V 虚拟机支持 |
| **WSL2 Provider** | 添加 WSL2 发行版作为 provider |
| **本地容器** | 添加 Docker Desktop 支持 |
| **PowerShell Cmdlets** | 提供 PowerShell 模块 |
| **WinGet 包** | 发布到 Windows Package Manager |
| **SCCM 部署** | 企业批量部署支持 |
| **Windows 事件日志** | 集成 ETW 日志 |
| **AD 集成** | Active Directory 认证 |

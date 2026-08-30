---
title: Windows交互端与客户端二次开发分析
summary: Windows Hub（独立仓库 WinUI 原生）、Control UI（Vite/主题系统/插件管理面板）、TUI/WebChat/五平台原生 App 的可二次开发性评估
type: 方案
status: 有效
updated: 2026-08-29
---

# 13 Windows 交互端与客户端二次开发分析

## Windows 支持现状

OpenClaw 对 Windows 的交互端是 **Windows Hub**——独立仓库 `openclaw-windows-node`（https://github.com/openclaw/openclaw-windows-node），**不在当前 monorepo 内**，技术栈为 **WinUI 3** 原生 Windows 应用（非 Electron、非 Tauri）。

功能：system tray 状态、首次运行设置（app-owned WSL Gateway）、连接管理（本地/WSL/远程/SSH 隧道）、原生聊天窗口、Command Center 诊断、Windows node mode（screen/camera/notifications/device status/talk/system.run）、本地 MCP server mode（供 Claude Desktop/Code/Cursor 调用）。

安装： signed x64/arm64 installer，无需管理员权限，Windows 10 20H2+ / Windows 11。

**关键点**：Windows Hub 源码**不在当前工作区的 openclaw/ 目录中**，若要二次开发 Windows Hub，需单独克隆 `openclaw-windows-node` 仓库。其是否开源取决于该仓库的许可证（当前未在 monorepo 中查证）。

## 客户端全景与可二次开发性

### 1. CLI（`openclaw.mjs` + `src/cli/`）

| 维度 | 评估 |
| --- | --- |
| 源码位置 | 当前 monorepo 根（openclaw.mjs 入口，src/cli/ 命令实现） |
| 技术栈 | Node.js ESM， commander/cacard 风格参数解析 |
| 可二次开发性 | **高**：命令全部在 src/cli/ 下，新增 slash 命令或 CLI 子命令直接加文件；插件可注册 CLI 命令（openclaw.plugin.json 的 cliCommands 字段） |
| 限制 | 入口 openclaw.mjs 是分发壳（版本检查 + compile-cache + respawn），核心逻辑在 dist/；本地二开改 src 后需 pnpm build |

### 2. TUI（`src/tui/`）

| 维度 | 评估 |
| --- | --- |
| 源码位置 | 当前 monorepo src/tui/ |
| 技术栈 | 终端 UI（类似 ink/ blessed），带 theme.ts 主题系统 |
| 可二次开发性 | **中**：theme.ts 支持主题定制；组件在 src/tui/components/；但 TUI 是 Gateway 的 WS 客户端，非独立入口 |
| 限制 | 终端 UI 的交互模式受终端能力限制；复杂 UI 改动不如 Control UI 灵活 |

### 3. Control UI（`ui/`，Vite Web 前端）

| 维度 | 评估 |
| --- | --- |
| 源码位置 | 当前 monorepo ui/ |
| 技术栈 | Vite + Lit/TS，自研 uirouter |
| 可二次开发性 | **高（后端驱动）/ 中（前端定制）**：页面路由全在 ui/src/pages/（chat/config/plugins/agents/cron/dashboards 等 25+ 页面）；组件在 ui/src/components/；主题系统支持 6 内置主题 + tweakcn 导入；插件可通过 Plugin hooks 注入行为，但**不能直接注册 Control UI 页面**——前端扩展需改 ui/ 源码或通过 hosted widget surface（`/__openclaw__/canvas/`、`/__openclaw__/a2ui/`）挂载自定义内容 |
| 限制 | 插件不拥有前端路由；UI 自定义止于主题和 hosted widget |

### 4. WebChat（静态 HTML/JS）

| 维度 | 评估 |
| --- | --- |
| 源码位置 | 由 Gateway 在 `/__openclaw__/` 下服务，源码在 src/ 相关服务 |
| 技术栈 | 轻量静态 Web UI |
| 可二次开发性 | **低**：设计为最小可用聊天界面，无插件机制；定制需改 Gateway 内置静态资源 |

### 5. macOS App（`apps/macos`，Swift）

| 维度 | 评估 |
| --- | --- |
| 源码位置 | 当前 monorepo apps/macos/ |
| 技术栈 | Swift + SwiftUI（推测，有 TCC 权限、后台服务、Xcode 脚本） |
| 可二次开发性 | **中**：Swift 源码在仓库内，有 signing/TCC 脚本；但 macOS App 功能边界较固定（聊天、节点、tray、onboarding） |
| 限制 | Apple 生态签名的复杂度；SwiftUI 组件定制空间有限 |

### 6. iOS App（`apps/ios`，Swift）

| 维度 | 评估 |
| --- | --- |
| 源码位置 | 当前 monorepo apps/ios/ |
| 技术栈 | Swift + Xcode，App Store 分发 |
| 可二次开发性 | **低**：App Store 分发约束强；Xcode 手动部署是默认开发路径；定制限于 OpenClaw 自有功能 |
| 限制 | 苹果审核、后台模式、推送通知权限——非 OpenClaw 能控制 |

### 7. Android App（`apps/android`，Kotlin）

| 维度 | 评估 |
| --- | --- |
| 源码位置 | 当前 monorepo apps/android/ |
| 技术栈 | Kotlin + Gradle，Google Play 分发 |
| 可二次开发性 | **低**：Play 分发约束；功能边界固定（聊天/语音/审批/屏幕/摄像头/推送） |
| 限制 | 类似 iOS 的商店约束 |

### 8. Linux App（`apps/linux`，Tauri v2）

| 维度 | 评估 |
| --- | --- |
| 源码位置 | 当前 monorepo apps/linux/ |
| 技术栈 | Tauri v2（Rust 后端 + Web 前端），WebKit，GStreamer 媒体 |
| 可二次开发性 | **中高**：Tauri 允许 Rust 后端自定义命令 + Web 前端定制；Bonjour 发现、system tray、本地 Gateway 服务管理都在源码内 |
| 限制 | Tauri 技能栈要求（Rust + Web）； media codec 依赖 |

## Windows Hub 独立仓库状态

- 仓库：https://github.com/openclaw/openclaw-windows-node
- 分发：GitHub Releases 独立发布（x64/arm64 signed installer）
- 技术栈：WinUI 3（原生 Windows，非跨平台框架）
- 源码可获取性：**需单独访问该仓库确认许可证和开放程度**——当前 monorepo 中无任何 winui/Windows 源码

## 客户端二次开发推荐路径

| 目标 | 推荐客户端 | 理由 |
| --- | --- | --- |
| 纯 Web 定制 | Control UI（ui/）+ hosted widget | 源码在手，路由/组件全可控 |
| 桌面系统集成 | Linux Tauri 或 macOS Swift | 源码在 monorepo，系统级能力（tray/node）可改 |
| 终端自动化 | TUI + CLI | 脚本友好，主题可换 |
| 移动端 | 不建议自研 | iOS/Android 源码在但商店分发约束强，且 Windows Hub 独立 |
| Windows 原生 | 跟进 openclaw-windows-node | WinUI 3，需单独克隆评估源码开放度 |

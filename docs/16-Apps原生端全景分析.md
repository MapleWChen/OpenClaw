---
title: Apps原生端全景分析
summary: macOS(Swift/SwiftUI/tray/node/TCC)、iOS(Swift/LiveActivity/ShareExtension/AppStore)、Android(Kotlin/Jetpack/Bonjour/push)、Linux(Tauri v2/Rust/WebKit/GStreamer/Bonjour) 四平台源码结构与可二次开发性
type: 方案
status: 有效
updated: 2026-08-29
---

# 16 Apps 原生端全景分析

## 总览

| 平台 | 源码位置 | 技术栈 | 行数（估算） | 分发 | 可二次开发性 |
| --- | --- | --- | --- | --- | --- |
| macOS | apps/macos/ | Swift + SwiftUI | ~15 万行（1149 文件） | 自行签名 / Mac App Store | 中 |
| iOS | apps/ios/ | Swift + Xcode | ~8 万行（441 文件） | App Store | 低 |
| Android | apps/android/ | Kotlin + Gradle | ~17.6 万行（710 文件） | Google Play | 低 |
| Linux | apps/linux/ | Tauri v2 (Rust + WebKit) | ~5 万行（Rust 部分） | .deb / AppImage | 中高 |
| Windows | 独立仓库 | WinUI 3 | 未知 | GitHub Releases signed installer | 待评估 |

## macOS App（Swift/SwiftUI）

**关键模块**（apps/macos/Sources/OpenClaw/）：
- 生命周期：`AppLifecycleSupport.swift`、`AppLaunchPresentationPolicy.swift`、`ApplicationRelocator.swift`
- 状态：`AppState.swift`（主状态机）、`AppState+Talk.swift`、`AppState+Preview.swift`
- 节点能力：`CameraCaptureService.swift`、`CameraDeviceResolver.swift`、`CameraPTZNativeController.swift`、`CanvasManager.swift`、`CanvasWindowController+*.swift`（5 个分类扩展）
- 渠道配置：`ChannelConfigForm.swift`、`ChannelsSettings+*.swift`
- 安装：`CLIInstaller.swift`、`CLIInstallPrompter.swift`
- 事件：`AgentEventStore.swift`、`AgentEventsWindow.swift`
- 权限：`AppleEventPermission.swift`（TCC 权限管理）
- Canvas：`CanvasSchemeHandler.swift`、`CanvasHostedURLResolver.swift`（hosted widget 的 macOS 端加载）

**可二次开发点**：tray 图标行为、node 能力（camera/screen/canvas）的 Swift 实现、TCC 权限申请流程、onboarding 窗口。限制：SwiftUI 组件定制空间有限，App Store 签名约束。

## iOS App（Swift）

**关键模块**：
- Live Activity：`OpenClawLiveActivity.swift`、`OpenClawActivityWidgetBundle.swift`（iOS 16+ 动态岛/锁屏实时活动）
- Share Extension：`ShareViewController.swift`、`ShareComposeView.swift`、`ShareContentExtractor.swift`（系统分享菜单接入 OpenClaw）
- 聊天：`IOSGatewayChatTransport.swift`、`ChatMessageSpeechClient.swift`、`ChatTranscriptShareSheet.swift`
- 节点：`NodeCapabilityRouter.swift`、`CameraController.swift`
- 服务：`CalendarService.swift`、`ContactsService.swift`
- 设计系统：`AgentPro*.swift`（AgentProTab 系列：Overview/GatewayData/Skills/Usage/Cron/Destinations）

**可二次开发点**：Live Activity 交互、Share Extension 内容提取、聊天传输层。限制：App Store 审核严格，后台模式/推送通知权限受苹果控制。

## Android App（Kotlin）

**关键模块**（apps/android/app/src/main/java/ai/openclaw/app/）：
- 聊天：`ChatController.kt`、`ChatModels.kt`、`ChatComposerOwner.kt`、`ChatTranscriptCache.kt`、`ChatQuestion.kt`、`ChatSwarmProgress.kt`
- 网关：`GatewayCustomHeaders.kt`、`DeviceIdentityStore.kt`、`DeviceAuthStore.kt`、`BonjourEscapes.kt`（局域网 Gateway 发现）
- 审批：`ChatSendAck.kt`、`PendingApprovals.kt`（Tauri 后端也有对应）
- 语音：`VoiceNoteRecorderController.kt`、`MessageSpeechController.kt`
- 通知：`ConversationNotifications.kt`
- Cron：`CronJobManagement.kt`、`CronJobDetail.kt`
- 主题：`AppearanceThemeMode.kt`、`AppLanguage.kt`
- 设备：`DeviceNames.kt`

**可二次开发点**：Bonjour 发现、聊天 UI 组件、语音录制、通知。限制：Play 商店分发，后台服务/推送受 Android 系统限制。

## Linux App（Tauri v2）

**关键模块**（apps/linux/src-tauri/src/）：
- CLI：`cli.rs`（Tauri 命令入口）
- 发现：`discovery.rs`（Bonjour/mDNS 本地 Gateway 发现）
- Gateway：`gateway.rs`、`gateway_ws.rs`、`gateway_device_identity.rs`、`gateway_operation_queue.rs`、`gateway_sleep.rs`、`gateway_sleep_logind.rs`、`gateway_sleep_logind_listener.rs`
- 安装：`installer.rs`（CLI 安装/升级）
- 通知：`notify.rs`
- 快速聊天：`quickchat.rs`
- 待审批：`pending_approvals.rs`
- 主入口：`main.rs`

**技术栈亮点**：
- Rust 后端 + Web 前端（WebKit2GTK）
- GStreamer 媒体框架（plugins-good/bad/libav）
- systemd user service 集成（Linux 服务管理）
- Bonjour（Avahi）本地发现

**可二次开发点**：Gateway 服务生命周期（install/start/stop/upgrade）、Bonjour 发现、system tray、快速聊天窗口、审批投递。限制：需 Rust + Web 双技能；GStreamer codec 依赖系统包。

## Windows Hub（独立仓库，WinUI 3）

- 仓库：https://github.com/openclaw/openclaw-windows-node
- 安装：signed x64/arm64 installer，无需管理员
- 功能：tray、首次设置（app-owned WSL Gateway）、连接管理、原生聊天、Command Center、node mode（screen/camera/notifications/system.run/talk）、本地 MCP server
- **源码开放度未知**：当前 monorepo 中无任何 WinUI 源码，需单独访问该仓库确认许可证

## 跨平台共性架构

所有原生 App 共享同一套 Gateway 协议（WebSocket + JSON），以 `role: node` 连接，声明 caps/commands。这意味着：
- 原生 App 的**核心逻辑在 Gateway 侧**（JS/TS），客户端主要是"壳"（tray/窗口/权限/媒体捕获）
- 新增平台客户端的最小可行路径：实现 Gateway WS 连接 + node 配对 + 声明 caps + 基础 UI

---
title: Extensions代表性扩展精读
summary: extensions/codex（246 文件 app-server 桥接：attempt 生命周期/approval-bridge/auth-binding/steering/compact）、extensions/browser（Chrome 扩展 relay/CDP/background/control-auth）
type: 方案
status: 有效
updated: 2026-08-29
---

# 18 Extensions 代表性扩展精读

## extensions/codex（OpenAI Codex 官方插件）

**规模**：246 个 TypeScript 文件（src/app-server/），加上 test 超 300 文件。这是 OpenClaw 生态中最复杂的单一扩展——把 Codex app-server 当作可插拔 agent 运行时。

**核心架构**（extensions/codex/src/app-server/）：

| 模块 | 职责 |
| --- | --- |
| attempt-startup.ts | 启动 Codex 客户端进程，带重试与诊断 |
| attempt-context.ts | 单次 agent 回合的上下文封装 |
| attempt-turn-watches.ts | 回合级监视（超时/心跳/状态变更） |
| attempt-steering.ts | 转向注入（将 OpenClaw 消息注入运行中的 Codex 回合） |
| attempt-terminal.ts | 回合终态处理（正常结束/错误/超时） |
| attempt-results.ts | 回合结果解析与适配 |
| attempt-notifications.ts | 通知状态管理 |
| attempt-client-cleanup.ts | 客户端进程清理 |
| auth-binding.ts / auth-bridge.ts | OAuth 凭据桥接（OpenClaw 凭据 → Codex 客户端） |
| approval-bridge.ts | 审批桥接（OpenClaw 审批系统 ↔ Codex 审批流） |
| app-server-policy.ts | 访问策略（哪些 Codex 能力可被 OpenClaw 调用） |
| app-inventory-cache.ts | Codex 模型目录缓存（本地反射 Codex 可用模型列表） |
| capabilities.ts | 能力声明（Codex 客户端支持哪些功能） |
| command-exec-protocol.ts | 命令执行协议（OpenClaw tool call → Codex 协议） |
| compact.ts | 压缩桥接（OpenClaw compaction ↔ Codex 原生 compaction） |
| computer-use-cache.ts | Computer-use 能力缓存 |

**设计亮点**：
- **attempt 生命周期**：startup → context → turn-watches → steering → terminal → results → cleanup，完整回合生命周期全文件覆盖，每阶段独立可测试
- **auth-binding**：OpenClaw 的 OAuth profiles（`openai:` 前缀）被桥接为 Codex 客户端可用的凭据——运行时所有权契约的认证层落地
- **approval-bridge**：Codex 原生审批通过 bridge 投射为 OpenClaw 审批事件，使 Control UI 的审批卡能处理 Codex 触发的审批
- **steering**：将 OpenClaw 消息注入运行中的 Codex 回合（对应 agent-loop 文档的 steer 模式）——跨运行时转向是最大工程难点
- **compact 桥接**：Codex 原生 compaction 与 OpenClaw compaction 双向同步——OpenClaw 触发 compact 时通知 Codex，Codex 自己 compact 时通知 OpenClaw 维护镜像

**与 40 号 Codex 项目的对照**：extensions/codex 是 OpenClaw 视角的 Codex 集成层；40 号项目是 Codex 自身的源码。两层合在一起构成完整 picture：Codex 提供终端编码 Agent 运行时，OpenClaw 提供渠道/记忆/审批/多 Agent 编排外层。

## extensions/browser（浏览器控制）

**关键模块**：
- `browser-control-auth.ts`：浏览器控制服务的认证生成与校验（`ensureBrowserControlAuth` / `resolveBrowserControlAuth` / `shouldAutoGenerateBrowserAuth`）
- `browser-maintenance.ts`：浏览器配置文件维护（清理/迁移）
- `browser-profiles.ts`：浏览器配置文件管理
- `browser-doctor.ts`：doctor 契约（配置修复）
- `chrome-extension/background.js`：Chrome 扩展 background service worker（CDP relay、目标发现、导航监听）

**Chrome 扩展**（chrome-extension/）：
- background.js：核心 relay，将 OpenClaw Gateway 的 CDP 指令转发到本地 Chrome
- bootstrap-diagnostics：启动诊断（验证 Chrome 远程调试端口可达）
- 支持 Target.getBrowserContexts（Puppeteer 客户端兼容）、DevTools-style `/json/list` 目标描述符

**设计要点**：浏览器控制走 CDP（Chrome DevTools Protocol），Chrome 扩展作为本地 relay——Gateway 不直接连 Chrome，而是通过扩展转发，扩展负责目标发现和权限检查。

## extensions 生态的其他高价值目标

| 扩展 | 价值 | 说明 |
| --- | --- | --- |
| voice-call | 电话流 + TTS | 语音电话 Agent 接入 |
| comfy | ComfyUI 图像生成 | Stable Diffusion 工作流集成 |
| cua-computer | Computer-use Agent | 桌面 GUI 自动化 |
| openai-whisper / sherpa-onnx-tts | 本地语音 | 离线 STT/TTS |
| mcp / bundle-mcp | MCP 运行时 | 模型上下文协议服务端 |
| fleet / worker | 云执行 | 容器化远程执行 |
| crabbox | 云沙箱 | OpenShell 沙箱后端 |

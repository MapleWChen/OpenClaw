---
title: Plugin体系与扩展契约精读
summary: src/plugin-sdk 580 文件能力域、进程内执行模型与信任边界、三层能力分层（core/vendor/channel）、插件清单 openclaw.plugin.json、发现优先级与来源信任
type: 方案
status: 有效
updated: 2026-08-29
---

# 09 Plugin 体系与扩展契约精读

## 规模与结构

- `packages/plugin-sdk` 只是稳定门面（源码 re-export）；真正实现在 `src/plugin-sdk/`——**580 个文件、8.6 万行**，是核心中最大的单一子系统
- 能力域分类（按前缀粗分）：approval-*（审批，16+ 文件）、provider-*（模型供应商：auth/catalog/stream/tools/usage/web-search）、agent-harness-*（外部 agent 接入）、channel 相关（account/access-groups/allow-from）、session-*（会话/transcript/store）、acp/acpx（Agent 控制平面）、browser-bridge/cdp、memory-host、secret-ref、ssrf、gateway-method、cli-runtime、cron-store、delivery-queue、async-lock、dedupe…
- SDK 输出面在 package.json files 里逐文件排除内部 .d.ts——**API 面被显式管理**（发布产物里剔除运行时内部类型）

## 执行模型与信任边界（docs/plugins/architecture.md）

- 原生插件**进程内运行**，与核心代码同级信任：插件 bug 可拖垮 Gateway，恶意原生插件 = 进程内任意代码执行
- bundle 式插件（skills/MCP/配置打包）默认更安全——只是元数据/内容包
- **信任判定从源快照解析**：bundled 插件的信任来自加载时磁盘上的 manifest+代码，而非安装记录——"损坏或被替换的安装记录无法静默放大 bundled 插件的信任面"
- `plugins.allow` 只允许 **plugin id** 加载，**不验证来源出处**，也不决定同 id 多副本谁加载；本地覆盖需显式 `plugins.load.paths`；发现优先级：DEV_SOURCE_ROOT > 受跟踪全局安装 > 普通 bundled
- npm 命名锚定：bundled 包名默认 `@openclaw/<id>`，或审批过的类型化后缀（-provider/-plugin/-speech/-sandbox/-media-understanding）表明窄角色

## 三层能力分层（判断代码归属的心智模型）

| 层 | 职责 | TTS 例 |
| --- | --- | --- |
| Core capability | 共享编排、策略、fallback、配置合并、投递语义、类型化契约 | 回复时 TTS 策略/fallback 顺序/偏好/渠道投递 |
| Vendor plugin | 厂商私有 API、认证、目录 | elevenlabs/google/microsoft/openai 合成实现 |
| Channel/feature plugin | 消费核心能力并呈现到某表面 | voice-call 用电话 TTS runtime helper |

新能力一律按此形状切分。

## 插件清单（openclaw.plugin.json，以 codex 为例）

可声明字段：id/name/description、cliCommands、doctorContract（configRepair/stateMigrations——承接 VISION 的"插件自愈自己的配置"）、sessionRouteStateOwners（声明自己拥有的会话路由状态：providerIds/runtimeIds/authProfilePrefixes）、backupResources（按 scope+disposition 声明可再生资源）。

**亮点**：doctor 契约让每个插件自带配置迁移能力，与核心 `openclaw doctor --fix` 组成分层自愈体系——155 个扩展升级不断裂的机制保障。

## 插件 hooks（与 agent-loop 文档互证）

15+ 个生命周期切点：before_model_resolve / before_prompt_build（可注入 prependContext/systemPrompt/toolsAllow）/ before_agent_reply（可接管回合）/ agent_end / before_tool_call（block 终态）/ tool_result_persist（写 transcript 前同步变换）/ message_received/sending/sent / session_start/end / gateway_start/stop / before_install / before_compaction/after_compaction。

## 借鉴要点

1. **门面包 vs 实现包分离**：plugin-sdk 稳定 API 是 re-export 门面，内部 580 文件随便重构——对外契约冻结与内部演进解耦
2. **信任锚定在源快照而非安装元数据**——防安装记录被篡改后提权
3. **doctor 契约下放**：每个插件负责自己的配置迁移，核心只提供迁移框架
4. 发布产物逐文件排除内部类型 = API 面的机械化管理

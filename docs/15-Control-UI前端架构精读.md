---
title: Control UI前端架构精读
summary: Vite/Lit 单页应用、33 页面路由、hosted widget surface（/board/、/canvas/）、主题系统（7 内置 + tweakcn 导入 + CSS token 安全白名单）、插件管理四标签页、app-root 架构
type: 方案
status: 有效
updated: 2026-08-29
---

# 15 Control UI 前端架构精读

> 源码：ui/（~7.5 万行 TS，不含测试），Vite + Lit，自研 uirouter

## 规模与路由

- **33 个页面路由**，670+ 个页面组件文件：about/activity/agents/approvals/apps/channels/chat/cloud-workers/config/connection/cron/custodian/dashboards/debug/devices/labs/lobsterdex/logs/memory-import/model-providers/model-setup/new-session/plugin/plugins/portals/profile/secrets/sessions/skill-workshop/skills/tasks/usage/workboard/worktrees
- 路由：自研 `@openclaw/uirouter`，`createRouter<RouteId, ApplicationContext>` 泛型化；动态路由支持 `agentRouteFromPath` / `memoryTabFromPath` / `sessionRouteNamespaceFromPath`
- 入口：`ui/src/app/app-root.ts`，`bootstrapApplication` 启动；`ApplicationContext` 通过 `ContextProvider` 注入

## 架构分层

```
ui/src/
├── app/                    # 应用外壳（app-root、bootstrap、context、theme、custom-theme）
├── pages/                  # 33 页面路由（每页面一个 route.ts + 组件）
├── components/             # 共享组件（按域分类：agent/channel/config/cron/desktop/…）
├── api/                    # Gateway WS/HTTP API 绑定
├── lib/                    # 工具库（sessions/terminal/format-error/…）
├── lit/                    # Lit 基类（OpenClawLightDomElement、subscriptions-controller）
├── i18n/                   # 国际化
├── styles/                 # 全局样式
├── e2e/                    # E2E 测试
└── test-helpers/           # 测试工具
```

## Hosted Widget Surface（/__openclaw__/）

Gateway HTTP 服务器在 `/__openclaw__/` 下托管两类表面：

1. **`/__openclaw__/canvas/`**——Canvas 文档渲染器（`chat-display-projection.canvas.ts`）：从消息详情提取 canvas 内容，投影为可渲染文档；支持 tool approval review 截断（最多 16 条审批评审，每条状态/风险等级/授权/理由截断）
2. **`/__openclaw__/a2ui/`**——A2UI renderer assets（轻量渲染资产）
3. **`/__openclaw__/board/`**——Dashboard/Workboard widget（`board-http.ts`）：路径模式 `/__openclaw__/board/<sessionKey>/<name>/index.html`；widget 名模式 `[a-z0-9][a-z0-9._-]{0,63}`；BoardWidgetView 解析授权视图，board-sandbox 生成 CSP

**设计要点**：widget 通过 sessionKey 隔离，名称由插件在 manifest 中声明（`sessionRouteStateOwners`），CSP 由 `buildBoardWidgetContentSecurityPolicy` 动态生成——嵌入式内容的安全边界在服务端强制。

## 主题系统（ui/src/app/theme.ts + custom-theme.ts）

- **7 内置主题**：claw（默认，Instrument Sans）、knot（Geist）、dash（DM Sans + Fraunces 正文）、absolutely（Space Grotesk + Lora）、tide（IBM Plex Sans）、beacon（WCAG AAA 7:1 对比度，Atkinson Hyperlegible Next 低视力专用）、phosphor（JetBrains Mono 全表面）
- 模式：system/light/dark；`prefers-color-scheme` 媒体查询自动切换
- **custom-theme.ts**：tweakcn 导入槽；CSS token 白名单（bg/bg-accent/bg-elevated/bg-hover/bg-muted/bg-content/card/panel/chrome/text 等 ~20 个语义令牌）；**安全限制**：
  - 单 token 值 ≤240 字符
  - 禁止 `url()`/`image()`/`image-set()`/`cross-fade()`/`element()`/`paint()`/`@import`/`expression()`——防主题注入 XSS
  - 字体家族允许的标点集：`, ' " . _ -`
- 主题/模式/强调色保存到 authenticated Gateway profile（跨设备同步）；无 profile 时留在本地浏览器

## 插件管理面板（四标签页）

- **Installed**：本地清单按类别分组，启用/禁用/移除（外部插件）；内联 MCP server 管理
- **Discover**：ClawHub 内联搜索 + 下载量/来源验证徽章
- **Skills**：per-agent skill 状态报告 + 启用/禁用 + API key 输入 + ClawHub 搜索
- **Workshop**：Skill Workshop 提案审查（Find skill ideas 扫描历史会话生成 pending proposals）

## 二次开发入口

| 目标 | 入口 | 说明 |
| --- | --- | --- |
| 新页面 | `ui/src/pages/<name>/route.ts` + `app-routes.ts` 注册 | 需改 ui 源码 |
| 新组件 | `ui/src/components/` 下新建 | 共享组件 |
| 新主题 | tweakcn 导入或 custom-theme.ts 扩展 | 配置驱动，不改代码 |
| hosted widget | 插件 manifest 声明 + Gateway `/__openclaw__/board/` 路由 | 插件侧声明，核心提供 CSP |
| 深层次 UI 行为 | `ui/src/app/app-host.ts` / `app-shell-chrome.ts` | 应用外壳逻辑 |

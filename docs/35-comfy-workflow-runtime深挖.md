---
title: comfy workflow-runtime 深挖
summary: Comfy 扩展 workflow-runtime 954 行深挖：配置解析、workflow 加载与输入注入、本地/云端双模式执行、SSRF 网络策略、轮询与超时控制、输出收集与下载
status: 有效
type: 报告
updated: 2026-08-29
---

# comfy workflow-runtime 深挖

## 概览

`extensions/comfy/workflow-runtime.ts`（954 行）是 ComfyUI 集成的核心运行时，实现了完整的 workflow 执行流程：配置解析 → workflow 加载 → 输入注入 → 提交 → 轮询 → 输出收集 → 下载。支持本地（127.0.0.1:8188）和云端（cloud.comfy.org）两种模式。

## 配置解析

### 配置来源

```typescript
function getComfyConfig(cfg?: OpenClawConfig): ComfyProviderConfig {
  const pluginConfig = cfg?.plugins?.entries?.comfy?.config;
  if (isRecord(pluginConfig)) {
    return pluginConfig;
  }
  const legacyConfig = cfg?.models?.providers?.comfy;
  return isRecord(legacyConfig) ? legacyConfig : {};
}
```

支持两种配置路径：
1. 新路径：`plugins.entries.comfy.config`
2. 旧路径：`models.providers.comfy`

### 能力级配置

```typescript
function getComfyCapabilityConfig(config: ComfyProviderConfig, capability: ComfyCapability): ComfyProviderConfig {
  const shared = stripNestedCapabilityConfig(config);  // 移除 image/video/music
  const nested = config[capability];
  if (!isRecord(nested)) return shared;
  return { ...shared, ...nested };
}
```

**设计要点**：
- 共享配置（baseUrl、apiKey、headers 等）与能力级配置（workflow、promptNodeId 等）合并
- `stripNestedCapabilityConfig` 移除嵌套的能力配置，避免冲突

### API Key 解析

```typescript
function resolveComfyApiKey(config: ComfyProviderConfig, cfg?: OpenClawConfig): ComfyApiKeyResolution {
  // 1. 直接配置：config.apiKey
  // 2. 环境变量引用：config.apiKey = "${COMFY_API_KEY}"
  // 3. 回退到 provider auth store
}
```

三级解析：
1. 直接字符串
2. 环境变量引用（`canResolveEnvSecretRefInReadOnlyPath` 检查）
3. Provider auth store（`resolveApiKeyForProvider`）

## Workflow 加载与输入注入

### Workflow 来源

```typescript
function resolveComfyWorkflowSource(config: ComfyProviderConfig): {
  workflow?: ComfyWorkflow;
  workflowPath?: string;
}
```

两种来源：
1. **内联**：`config.workflow`（JSON 对象）
2. **文件**：`config.workflowPath`（文件路径）

### 输入注入

```typescript
function setWorkflowInput(params: {
  workflow: ComfyWorkflow;
  nodeId: string;
  inputName: string;
  value: unknown;
}): void
```

**设计要点**：
- 直接修改 workflow JSON 对象（引用传递）
- `structuredClone` 用于内联 workflow 的深拷贝
- 支持 prompt、seed、inputImage 三类输入

### Seed 生成

```typescript
const RANDOM_SEED_EXCLUSIVE_MAX = 2 ** 48 - 1;
// randomInt requires a range below 2**48
setWorkflowInput({ workflow, nodeId: seedNodeId, inputName: seedInputName, value: randomInt(RANDOM_SEED_EXCLUSIVE_MAX) });
```

**设计要点**：
- 种子范围 0 到 2^48-1
- JSON 往返精确（避免浮点精度问题）

## 本地/云端双模式执行

### 核心执行流程

```
runComfyWorkflow()
  ├─ 解析配置（mode: local/cloud）
  ├─ 加载 workflow
  ├─ 注入 prompt
  ├─ 注入 seed（如有）
  ├─ 上传输入图像（如有）
  │   └─ POST /upload/image (local) 或 /api/upload/image (cloud)
  ├─ 提交 workflow
  │   └─ POST /prompt (local) 或 /api/prompt (cloud)
  ├─ 等待完成
  │   ├─ 本地：轮询 /history/{prompt_id}
  │   └─ 云端：轮询 /api/job/{prompt_id}/status，完成后 GET /api/history_v2/{prompt_id}
  ├─ 收集输出文件
  │   └─ collectOutputFiles() 按 outputNodeId + outputKinds 过滤
  ├─ 下载输出文件
  │   └─ GET /view?filename=... (local) 或 /api/view?filename=... (cloud)
  └─ 返回 ComfyWorkflowResult
```

### 本地 vs 云端差异

| 方面 | 本地 | 云端 |
|------|------|------|
| baseUrl | http://127.0.0.1:8188 | https://cloud.comfy.org |
| 上传 | POST /upload/image | POST /api/upload/image |
| 提交 | POST /prompt | POST /api/prompt |
| 轮询 | GET /history/{prompt_id} | GET /api/job/{prompt_id}/status |
| 历史 | 直接返回 outputs | 需先等待 completed，再 GET /api/history_v2 |
| 认证 | 无 | X-API-Key header |
| 负载 | `{ prompt: workflow }` | `{ prompt: workflow, extra_data: { api_key_comfy_org } }` |

## SSRF 网络策略

### 网络策略解析

```typescript
function resolveComfyNetworkPolicy(params: {
  baseUrl: string;
  allowPrivateNetwork: boolean;
  explicitAllowPrivateNetwork: boolean;
  mode: ComfyMode;
}): ComfyNetworkPolicy
```

**设计要点**：
- 本地模式：自动信任 loopback/IP 和单标签服务名（如 `comfy`、`localhost`）
- 云端模式：通过 `ssrfPolicyFromHttpBaseUrlAllowedOrigin` 限制出站
- `allowPrivateNetwork` 显式 opt-in 才能访问私有网络
- 单标签服务名正则：`^[a-z0-9_](?:[a-z0-9_-]{0,61}[a-z0-9_])?$`

### SSRF 防护

```typescript
const result = await fetchWithSsrFGuard({
  url: `${baseUrl}/prompt`,
  method: "POST",
  body: json,
  policy: networkPolicy.apiPolicy,
  dispatcherPolicy,
  auditContext: `comfy-${capability}-generate`,
});
```

**设计要点**：
- `fetchWithSsrFGuard` 统一防护
- `auditContext` 用于审计日志
- `dispatcherPolicy` 控制请求分发

## 轮询与超时控制

### 本地轮询

```typescript
async function waitForLocalHistory(params: {
  baseUrl: string;
  promptId: string;
  timeoutMs: number;
  pollIntervalMs: number;
}): Promise<ComfyHistoryEntry> {
  const deadline = Date.now() + params.timeoutMs;
  for (;;) {
    const history = await readJsonResponse<unknown>({ url: `${baseUrl}/history/${promptId}`, ... });
    const entry = extractHistoryEntry(history, promptId);
    if (entry?.outputs && Object.keys(entry.outputs).length > 0) return entry;
    const pollDelayMs = resolveComfyRemainingMs(deadline, params.timeoutMs, params.pollIntervalMs);
    await new Promise(resolve => setTimeout(resolve, pollDelayMs));
  }
}
```

### 超时控制

```typescript
function resolveComfyRemainingMs(deadline: number, timeoutMs: number, defaultTimeoutMs = timeoutMs): number {
  const remainingMs = deadline - Date.now();
  if (remainingMs <= 0) throw new Error(`Comfy workflow did not finish within ${Math.ceil(timeoutMs / 1000)}s`);
  return Math.max(1, Math.min(defaultMs, remainingMs));
}
```

**设计要点**：
- 基于 deadline 的剩余时间计算
- 每次轮询动态调整超时
- 超时抛出明确错误

## 输出收集与下载

### 输出收集

```typescript
function collectOutputFiles(params: {
  history: ComfyHistoryEntry;
  outputNodeId?: string;
  outputKinds: readonly ComfyOutputKind[];
  capability: ComfyCapability;
}): Array<{ nodeId: string; file: ComfyOutputFile }>
```

**设计要点**：
- 按 `outputNodeId` 过滤（未指定则遍历所有节点）
- 按 `outputKinds`（audio/gifs/images/videos）过滤
- 视频能力特殊处理：从 images bucket 过滤 `.mp4`/`.webm` 文件

### 输出下载

```typescript
async function downloadOutputFile(params: {
  baseUrl: string;
  file: ComfyOutputFile;
  maxBytes: number;
}): Promise<{ buffer: Buffer; mimeType: string }>
```

**设计要点**：
- `readResponseWithLimit` 限制下载大小（防止 OOM）
- `mimeType` 从 response header 或文件名推断
- `chunkTimeoutMs` 检测下载停滞

## 可二次开发性

**中**。Comfy workflow-runtime 是典型的 provider 实现：

### 扩展点
1. **新增 capability**：在 `index.ts` 注册新 provider
2. **自定义 workflow**：通过 `config.workflow` 或 `config.workflowPath`
3. **自定义节点映射**：通过 `promptNodeId`、`inputImageNodeId`、`seedNodeId`、`outputNodeId`
4. **网络策略**：通过 `config.allowPrivateNetwork` 和 SSRF 配置

### 限制
- 强依赖 ComfyUI API（/prompt、/history、/view 等）
- Workflow 格式是外部契约
- SSRF 防护是硬编码的
- 954 行 monolithic 结构，拆分需谨慎

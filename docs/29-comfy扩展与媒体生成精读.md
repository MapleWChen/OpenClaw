---
title: comfy 扩展与媒体生成精读
summary: Comfy 扩展模块精读：ComfyUI workflow 媒体生成提供者（图像/音乐/视频）、plugin-sdk provider 注册、workflow-runtime 网络策略、SSRF 防护、API key 管理
status: 有效
type: 报告
updated: 2026-08-29
---

# comfy 扩展与媒体生成精读

## 概览

`extensions/comfy/` 是 OpenClaw 的 ComfyUI 媒体生成提供者插件，约 15 文件、约 1,300 行 TypeScript。它将 ComfyUI workflow 包装为 OpenClaw 的 `ImageGenerationProvider`、`MusicGenerationProvider`、`VideoGenerationProvider`，支持本地（127.0.0.1:8188）和云端（cloud.comfy.org）两种部署模式。

### 文件规模

| 文件 | 行数 | 职责 |
|------|------|------|
| `workflow-runtime.ts` | 954 | ComfyUI workflow 运行时（网络/SSRF/轮询/输出处理） |
| `index.ts` | 47 | 插件入口，注册三个 provider |
| `image-generation-provider.ts` | 78 | 图像生成 provider 适配 |
| `music-generation-provider.ts` | ~80 | 音乐生成 provider 适配 |
| `video-generation-provider.ts` | ~80 | 视频生成 provider 适配 |
| `openclaw.plugin.json` | - | 插件元数据 |

## 插件注册

### index.ts

```typescript
export default definePluginEntry({
  id: PROVIDER_ID,  // "comfy"
  name: "ComfyUI Provider",
  description: "Bundled ComfyUI workflow media generation provider",
  register(api) {
    api.registerProvider({
      id: PROVIDER_ID,
      label: "ComfyUI",
      docsPath: "/providers/comfy",
      envVars: ["COMFY_API_KEY", "COMFY_CLOUD_API_KEY"],
      auth: [
        createProviderApiKeyAuthMethod({
          providerId: PROVIDER_ID,
          methodId: "cloud-api-key",
          label: "Comfy Cloud API key",
          hint: "API key for Comfy Cloud workflow runs",
          optionKey: "comfyApiKey",
          flagName: "--comfy-api-key",
          envVar: "COMFY_API_KEY",
          promptMessage: "Enter Comfy Cloud API key",
          wizard: {
            choiceId: "comfy-cloud-api-key",
            choiceLabel: "Comfy Cloud API key",
            choiceHint: "Required for cloud workflows",
            groupId: "comfy",
            groupLabel: "ComfyUI",
            groupHint: "Local or cloud workflows",
            onboardingScopes: ["image-generation"],
          },
        }),
      ],
    });
    api.registerImageGenerationProvider(buildComfyImageGenerationProvider());
    api.registerMusicGenerationProvider(buildComfyMusicGenerationProvider());
    api.registerVideoGenerationProvider(buildComfyVideoGenerationProvider());
  },
});
```

**设计要点**：
- 同时注册为 Provider（API key 认证）和三个 media generation provider
- `envVars` 声明环境变量依赖
- Auth wizard 集成到 onboarding 流程

## Workflow Runtime

### 核心配置

```typescript
const DEFAULT_COMFY_LOCAL_BASE_URL = "http://127.0.0.1:8188";
const DEFAULT_COMFY_CLOUD_BASE_URL = "https://cloud.comfy.org";
const DEFAULT_PROMPT_INPUT_NAME = "text";
const DEFAULT_INPUT_IMAGE_INPUT_NAME = "image";
const DEFAULT_SEED_INPUT_NAME = "seed";
const DEFAULT_POLL_INTERVAL_MS = 1_500;
const DEFAULT_TIMEOUT_MS = 5 * 60_000;  // 5 分钟
const RANDOM_SEED_EXCLUSIVE_MAX = 2 ** 48 - 1;
```

### SSRF 防护

```typescript
type ComfyNetworkPolicy = {
  apiPolicy?: SsrFPolicy;
};

// 通过 fetchWithSsrFGuard 实现
const result = await fetchWithSsrFGuard({
  url: `${baseUrl}/prompt`,
  method: "POST",
  body: json,
  dispatcherPolicy: config.apiPolicy,
  // ...
});
```

**设计要点**：
- 本地模式默认 `127.0.0.1`，防止 SSRF
- 云端模式通过 `ssrfPolicyFromHttpBaseUrlAllowedOrigin()` 限制出站
- 使用 `fetchWithSsrFGuard` 统一防护

### Workflow 执行流程

```
runComfyWorkflow()
  ├─ 解析配置（local/cloud 模式）
  ├─ 上传输入图像（如有）
  ├─ 构建 workflow payload
  ├─ POST /prompt 提交
  ├─ 轮询 /history/{prompt_id}
  ├─ 解析输出（images/audio/videos）
  ├─ 下载文件
  └─ 返回 GeneratedImageAsset[]
```

### 输出处理

```typescript
type ComfyOutputFile = {
  filename?: string;
  name?: string;
  subfolder?: string;
  type?: string;
};

type ComfyHistoryOutputEntry = Partial<Record<ComfyOutputKind, ComfyOutputFile[]>>;
type ComfyHistoryEntry = {
  outputs?: Record<string, ComfyHistoryOutputEntry>;
};
```

支持四种输出类型：`audio`、`gifs`、`images`、`videos`

### 随机种子

```typescript
const RANDOM_SEED_EXCLUSIVE_MAX = 2 ** 48 - 1;
// randomInt requires a range below 2**48
```

**设计要点**：
- 种子范围 0 到 2^48-1，确保 JSON 往返精确
- 未提供种子时随机生成

## 图像生成 Provider

### 能力声明

```typescript
capabilities: {
  generate: {
    maxCount: 1,
    supportsSize: false,
    supportsAspectRatio: false,
    supportsResolution: false,
  },
  edit: {
    enabled: true,
    maxCount: 1,
    maxInputImages: 1,
    supportsSize: false,
    supportsAspectRatio: false,
    supportsResolution: false,
  },
}
```

**设计要点**：
- 每次最多生成 1 张图
- 编辑模式最多输入 1 张参考图
- 不支持尺寸/宽高比/分辨率控制（由 workflow 决定）

## 可二次开发性

**中**。Comfy 插件是典型的 provider 实现：

### 扩展点
1. **新增 media type**：在 `index.ts` 注册新 provider
2. **自定义 workflow**：修改 `workflow-runtime.ts` 的 payload 构建
3. **本地部署**：通过 `--comfy-base-url` 指向自托管 ComfyUI
4. **云端部署**：通过 `--comfy-api-key` 使用 Comfy Cloud

### 限制
- 强依赖 ComfyUI API（/prompt、/history、/view）
- Workflow 格式是外部契约，升级可能破坏
- SSRF 防护是硬编码的，自定义网络策略需修改 `ssrf-runtime`

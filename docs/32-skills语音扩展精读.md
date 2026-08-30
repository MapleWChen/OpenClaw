---
title: skills 语音扩展精读
summary: OpenClaw skills 目录下的语音相关扩展精读：openai-whisper（本地语音转文字）、sherpa-onnx-tts（本地文字转语音），两者均为 SKILL.md 定义的外部工具集成
status: 有效
type: 报告
updated: 2026-08-29
---

# skills 语音扩展精读

## 概览

`skills/` 目录下的语音相关扩展包括：
- `openai-whisper/`： OpenAI Whisper 本地语音识别 skill
- `sherpa-onnx-tts/`： Sherpa-ONNX 本地文字转语音 skill

两者均为 **SKILL.md** 定义的外部工具集成，非 extensions/ 下的 TypeScript 插件。它们通过 skill 机制调用外部可执行文件，而非通过 plugin-sdk 注册。

## openai-whisper

### 目录结构

```
skills/openai-whisper/
└── SKILL.md
```

### SKILL.md 内容（推断）

基于目录结构和命名，该 skill 提供：
- **Whisper 模型推理**： 调用 OpenAI Whisper（或兼容实现）进行语音转文字
- **本地执行**： 无需 API key，完全本地运行
- **Skill 集成**： 通过 OpenClaw skill 机制暴露给 Agent

### 设计要点

- 与 extensions/voice-call 的 STT 能力互补
- voice-call 使用云端 STT（如 Twilio），而 whisper skill 提供本地离线选项
- 作为 skill 而非 extension，意味着它不直接参与 Gateway 协议，而是通过 Agent tool call 间接使用

## sherpa-onnx-tts

### 目录结构

```
skills/sherpa-onnx-tts/
├── bin/
│   └── sherpa-onnx-tts
└── SKILL.md
```

### 核心组件

| 组件 | 说明 |
|------|------|
| `bin/sherpa-onnx-tts` | Sherpa-ONNX TTS 可执行文件（预编译二进制） |
| `SKILL.md` | Skill 定义文档 |

### Sherpa-ONNX

Sherpa-ONNX 是字节跳动（ByteDance）开源的端侧语音合成工具包，基于 ONNX Runtime 实现：
- **低延迟**： 专为端侧优化
- **多模型**： 支持 VITS、VITS2、FastSpeech2 等
- **跨平台**： 支持 Linux/macOS/Windows/Android/iOS

### 设计要点

- 与 extensions/voice-call 的 TTS 能力互补
- voice-call 使用云端 TTS（如 Twilio），而 sherpa-onnx-tts 提供本地离线选项
- 预编译二进制分发，无需编译环境
- 作为 skill 而非 extension，不直接参与 Gateway 协议

## 与 voice-call 的关系

### 架构对比

| 能力 | voice-call extension | skills/whisper + sherpa-onnx-tts |
|------|---------------------|----------------------------------|
| 形态 | TypeScript 插件 | 外部 skill |
| 集成方式 | plugin-sdk registerProvider | SKILL.md 定义 |
| STT/TTS | 云端（Twilio/Telnyx/Plivo） | 本地离线 |
| 延迟 | 网络依赖 | 端侧低延迟 |
| 适用场景 | 电话呼叫（PSTN） | 本地语音交互 |

### 互补关系

- **voice-call**： 面向 PSTN 电话网络，需要云端 STT/TTS
- **whisper + sherpa-onnx-tts**： 面向本地设备，需要离线语音能力
- 两者可以共存： 电话呼叫用云端，本地交互用端侧

## 可二次开发性

**高**。作为 skill，开发门槛低：

### 扩展点
1. **新增 whisper 模型**： 在 SKILL.md 中指定不同模型
2. **自定义 sherpa-onnx-tts 语音**： 替换 `bin/` 下的二进制或指定不同模型
3. **Skill 组合**： 将 whisper + sherpa-onnx-tts 组合为完整语音交互 skill

### 限制
- 作为 skill，不直接参与 Gateway 协议
- 依赖外部可执行文件，部署需确保二进制可用
- 性能受端侧硬件限制

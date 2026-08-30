---
title: Crabbox Artifacts系统深挖
summary: Crabbox artifacts系统的完整架构：collect（截屏/视频/GIF/doctor/logs/media）、publish（broker/S3/local/PR评论）、list/pull、manifest系统，以及Linux/Windows双平台的桌面视频捕获实现。
type: 方案
status: 有效
updated: 2026-08-29
---

# Crabbox Artifacts系统深挖

## 1. Artifacts系统概览

Artifacts系统负责**运行产物的收集、发布、管理和回传**，是Crabbox与OpenClaw集成的重要枢纽。

### 1.1 核心命令

| 命令 | 作用 |
|------|------|
| `artifacts collect` | 从远程runner收集产物（截屏/视频/GIF/doctor/logs/metadata） |
| `artifacts publish` | 发布产物到broker/S3/local，支持PR评论 |
| `artifacts list` | 列出已发布产物 |
| `artifacts pull` | 拉取已发布产物到本地 |
| `artifacts template` | 生成发布模板（openclaw/mantis） |

## 2. Collect（产物收集）

### 2.1 收集内容

| 产物类型 | 默认 | 说明 |
|----------|------|------|
| metadata | ✅ | 元数据（lease/slug/provider/network/targetOS/runID） |
| screenshot | ✅ | 桌面截屏PNG |
| doctor | ✅ | 桌面doctor诊断输出 |
| webvnc-status | ✅ | WebVNC portal状态 |
| video | ❌ | 桌面视频MP4（ffmpeg/x11grab） |
| contact-sheet | ❌ | 视频接触表PNG（采样帧） |
| gif | ❌ | 修剪GIF（从视频生成） |
| logs | 条件 | 运行日志（需指定--run） |
| run | 条件 | 运行元数据JSON（需指定--run） |

### 2.2 Collect流程

```go
func (a App) artifactsCollect(ctx context.Context, args []string) error {
    // 1. 解析lease目标
    server, target, leaseID, err := a.resolveNetworkLeaseTargetForRepoWithConfig(ctx, &cfg, *id, false, *reclaim)
    
    // 2. 创建产物目录
    dir := defaultArtifactBundleDir(leaseID, serverSlug(server))
    
    // 3. 按flag收集各类产物
    if *screenshot { captureDesktopScreenshot(ctx, cfg, target, path) }
    if *doctor { runSSHOutput(ctx, target, desktopDoctorRemoteCommand(target)) }
    if *video { captureDesktopVideo(ctx, target, path, *duration, *fps) }
    if *gif { createMediaPreview(...) }
    
    // 4. 输出结果
    fmt.Fprintf(a.Stdout, "artifacts: %s\n", dir)
    for _, file := range result.Files {
        fmt.Fprintf(a.Stdout, "%s: %s\n", file.Kind, file.Path)
    }
    fmt.Fprintf(a.Stdout, "publish: crabbox artifacts publish --dir %s --pr <n>\n", dir)
}
```

### 2.3 产物目录结构

```
artifacts/<lease-slug>/
├── metadata.json          # 元数据
├── screenshot.png         # 桌面截屏
├── doctor.txt             # 诊断输出
├── webvnc-status.json     # WebVNC状态
├── logs.txt               # 运行日志
├── run.json               # 运行元数据
├── screen.mp4             # 桌面视频
├── screen.contact.png     # 视频接触表
└── screen.trimmed.gif     # 修剪GIF
```

## 3. 桌面视频捕获

### 3.1 Linux（ffmpeg + x11grab）

```bash
# 远程执行
ffmpeg -hide_banner -loglevel error -y \
  -f x11grab -video_size "$size" -framerate 15 \
  -i "$DISPLAY" -t 10 \
  -pix_fmt yuv420p -an -movflags frag_keyframe+empty_moov \
  -f mp4 -
```

**设计要点**：
- 通过SSH stdout流式传输MP4数据到本地文件
- 自动检测屏幕分辨率（`xdpyinfo`），fallback到1920x1080
- 仅支持X11，Wayland明确拒绝（`rejectWaylandDesktopVideoTarget`）

### 3.2 Windows（PowerShell + ffmpeg）

```powershell
# 1. 创建计划任务（交互式）
schtasks.exe /Create /TN CrabboxVideo-<guid> /SC ONCE /ST <time> \
  /TR "powershell.exe -NoProfile -WindowStyle Hidden -ExecutionPolicy Bypass -File <script>" \
  /RU %USERNAME% /IT /F

# 2. 脚本截图循环
for ($i = 0; $i -lt $frames; $i++) {
    $bitmap = New-Object System.Drawing.Bitmap $bounds.Width, $bounds.Height
    $graphics.CopyFromScreen(...)
    $bitmap.Save($path, [System.Drawing.Imaging.ImageFormat]::Jpeg)
    Start-Sleep -Milliseconds $intervalMS
}

# 3. 压缩为zip流式输出
Compress-Archive -Path frame-*.jpg -DestinationPath $zip -Force
```

**设计要点**：
- 使用Windows计划任务（schtasks）实现交互式桌面捕获
- 帧文件先zip压缩，再通过SSH stdout流式传输
- 本地ffmpeg将帧编码为MP4
- 自动清理临时文件（脚本/帧/zip）

## 4. Publish（产物发布）

### 4.1 发布后端

| Storage | 说明 |
|---------|------|
| broker | 通过Coordinator发布（需要broker auth） |
| s3/r2/cloudflare | 直接发布到对象存储 |
| local | 本地文件系统（需--base-url） |

### 4.2 发布流程

```go
func (a App) publishArtifactDirectory(ctx context.Context, opts artifactPublishOptions) ([]artifactFile, string, string, error) {
    // 1. 确定storage后端
    if opts.Storage == "auto" {
        if coord != nil && coord.hasConfiguredAuth() {
            opts.Storage = "broker"
        } else {
            opts.Storage = "local"
        }
    }
    
    // 2. 扫描产物目录
    files := listArtifactBundleRoot(bundleRoot, opts.Directory)
    
    // 3. 计算hash（非local模式需快照）
    if needsSnapshots {
        publishFiles, cleanupSnapshots, err = snapshotArtifactFiles(bundleRoot, files)
    } else {
        publishFiles, err = hashValidatedArtifactFiles(bundleRoot, files)
    }
    
    // 4. 发布文件
    if opts.Storage == "broker" {
        published, err = publishArtifactFilesBroker(ctx, coord, opts, publishFiles)
    } else {
        published, err = publishArtifactFiles(ctx, opts, publishFiles)
    }
    
    // 5. 生成manifest
    manifestPath, manifestData, err = writeArtifactManifest(bundleRoot, opts, published)
    
    // 6. 发布manifest
    manifestPublished, err = publishArtifactFiles(ctx, opts, manifestFiles)
    
    // 7. 生成markdown
    body := artifactTemplateMarkdown(opts.Template, summary, "", "", published)
    bodyPath := filepath.Join(opts.Directory, "published-artifacts.md")
    
    // 8. PR评论（可选）
    if opts.PR > 0 && !opts.NoComment {
        postGitHubPRComment(ctx, opts, []byte(body))
    }
}
```

### 4.3 Manifest格式

```json
{
  "files": [
    {
      "kind": "screenshot",
      "name": "screenshot.png",
      "size": 102400,
      "sha256": "abc123...",
      "content_type": "image/png",
      "url": "https://..."
    }
  ]
}
```

## 5. 模板系统

### 5.1 支持的模板

| Kind | 用途 |
|------|------|
| openclaw | OpenClaw默认模板 |
| mantis | Mantis项目模板 |

### 5.2 模板变量

- `{{before}}`：前置截图/GIF URL
- `{{after}}`：后置截图/GIF URL
- `{{summary}}`：总结文本
- `{{files}}`：产物文件列表（自动嵌入URL）

## 6. 安全设计

### 6.1 环境变量隔离

```go
func applyTargetChildEnvironment(cmd *exec.Cmd, target SSHTarget) {
    cmd.Env = childEnvironmentWithout(os.Environ(), target.ChildEnvDenylist...)
}
```

**denylist包含**：
- `externalDesktopChildEnvDenylist`：桌面捕获子进程环境变量
- `target.ChildEnvDenylist`：目标特定denylist

### 6.2 凭证边界

```go
type credentialProvenance struct {
    // 跟踪凭证来源（env/file/param）
}
```

- `ValidateProviderCredentialDestination`：防止凭证泄露到非目标provider
- `redactedConfigURL`：输出时脱敏URL中的凭证

### 6.3 文件权限

| 文件/目录 | 权限 |
|-----------|------|
| checkpoint目录 | 0o700 |
| checkpoint.json | 原子写入（writeStateFileAtomic） |
| artifact bundle | 0o755（显式output） / 0o700（自动） |
| 日志文件 | 0o644（公开） / 私有run output |

## 7. 与OpenClaw的集成

### 7.1 数据流

```
OpenClaw (crabbox extension)
    ↓ RunRequest{ArtifactGlobs: ["**/*.png", "**/report.html"]}
Crabbox Runner (远程)
    ↓ artifacts collect --id <lease>
产物目录（screenshot/video/logs/metadata）
    ↓ artifacts publish --dir <dir> --pr <n>
S3/Broker/本地存储
    ↓ postGitHubPRComment
GitHub PR评论（含截图/报告链接）
```

### 7.2 关键集成点

| OpenClaw | Crabbox | 说明 |
|----------|---------|------|
| `RunRequest.ArtifactGlobs` | `artifacts collect` | 声明需要收集的产物模式 |
| `RunRequest.RequiredArtifactGlobs` | 产物验证 | 必须存在的产物模式 |
| `RunRequest.EmitProof` | `artifacts publish` | 生成证明文件 |
| `crabbox extension` | `artifacts publish --pr` | 自动发布并评论PR |

## 8. 核心结论

1. **Artifacts是Crabbox的"证据链"**：从远程runner收集桌面截屏/视频/日志/诊断，发布到可共享的存储
2. **双平台视频捕获**：Linux用ffmpeg+x11grab（SSH流式），Windows用PowerShell+ffmpeg（zip帧+本地编码）
3. **发布后端灵活**：broker（Coordinator托管）/S3/Cloudflare R2/local，自动选择
4. **Manifest系统**：每个产物有sha256校验，支持内容寻址
5. **与OpenClaw深度集成**：通过`ArtifactGlobs`声明需求，自动PR评论

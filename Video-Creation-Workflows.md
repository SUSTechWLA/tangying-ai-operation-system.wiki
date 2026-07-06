# Video Creation Workflows 模块

[开发者入口](Developer-Guide) · [返回首页](Home)

视频创作是躺营 AIOS 的核心业务域。当前系统支持两条主链路：口播 / 知识类视频，以及影视化 / AIGC shot 视频。

## 两种创作 Profile

前端入口定义在 `frontend/src/pages/directorStudioLogic.ts`：

| Profile | projectMode | generationMode | preflightPipeline | 说明 |
|---|---|---|---|---|
| `voice_visual` | `voice_visual` | `provider_api` | `wf-guided-image-text-video` | 口播、知识、教程、图文卡片视频。 |
| `aigc_shot` | `aigc_shot` | `manual_import` | `wf-aigc-shot-video` | 影视化分镜、逐 shot AIGC、外部生成回填。 |

## 主要代码路径

| 路径 | 作用 |
|---|---|
| `frontend/src/pages/directorStudioLogic.ts` | 前端 profile、preflight、产物展示和外部生成包逻辑。 |
| `cloud-backend/internal/agents/video/model/` | VideoProject、CreationProfile、Shot、Voice model。 |
| `cloud-backend/internal/agents/video/service/profile.go` | 视频 profile 服务逻辑。 |
| `cloud-backend/internal/agents/video/service/creation_service.go` | 视频创作服务。 |
| `cloud-backend/internal/agents/video/service/generation_plan.go` | shot asset 和生成策略规划。 |
| `cloud-backend/internal/core/agentruntime/plan_compiler.go` | 将 Agent plan 补齐视频创作阶段和依赖。 |
| `cloud-backend/internal/core/worker/tool/builtin/video_creation_external_tools.go` | 视频创作内置工具 manifest 和执行逻辑。 |
| `cloud-backend/skills/` | skill 定义与阶段说明。 |
| `cloud-backend/configs/pipelines/` | runtime pipeline 配置。 |
| `skill-capabilities/video/` | role agent 和能力包定义。 |

## 口播 / 知识类视频链路

```mermaid
flowchart LR
  Topic["主题"] --> Script["脚本 / 观点"]
  Script --> TimeWindow["时间窗 / 节奏"]
  TimeWindow --> Visual["画面结构 / Prompt"]
  Visual --> Review["人工审核"]
  Review --> HyperFrames["HyperFrames 项目"]
  HyperFrames --> Snapshot["预览快照"]
  Snapshot --> Render["最终渲染"]
  Render --> VisualQA["VIDEO_FRAME_QA<br/>抽帧与 shot 级 QA"]
  VisualQA --> Package["交付包 / 发布文案"]
```

本地工具依赖：

- `HYPERFRAMES_PROJECT_GENERATE`
- `HYPERFRAMES_SNAPSHOT`
- `HYPERFRAMES_RENDER`
- `VIDEO_FRAME_QA`
- `FFMPEG_PROBE`
- `ARTIFACT_PACKAGE`

适合改动：

- 口播脚本质量：看 `video_creation_external_tools.go` 中脚本/知识类工具。
- 画面结构：看 HyperFrames project executor 和前端预览/导出页。
- 成片质量：看 `VIDEO_FRAME_QA` executor、`visual_qa` 审核门和 [视频抽帧 QA](Video-Frame-QA)。
- 发布文案：看 `buildPublishCopies` 和 publish copy artifact。

## 成片视觉 QA / Shot 级返修

动态视频计划会在最终渲染节点后自动补入 `visual_qa`。这个节点调用本地 `VIDEO_FRAME_QA`，对 `final.mp4` 抽帧并结合 `shotList` 汇总每个 shot 的质量状态。

关键输出：

| 字段 | 说明 |
|---|---|
| `frames` | 单帧采样结果，包含时间点、文件路径、局部指标和问题列表。 |
| `contactSheet` | 多帧合成预览图，方便人工快速扫完整条视频。 |
| `metricSummary` | 全片级指标，包含左上文字区、底部三分之一区域和全帧复杂度。 |
| `shotSummaries` | 每个 shot 的帧数、采样时间、分数、问题数量、结论和修复建议。 |
| `repairPlan` | 聚合后的下一步动作：`approve`、`manual_review` 或 `regenerate_shots`。 |
| `needsRegeneration` | 顶层布尔值，下游可据此决定是否进入返修重生成。 |

QA 不是只给一个总分。自动化视频流水线要尽量做到“发现问题 -> 定位 shot -> 给出修复方向 -> 再生成”，因此每个 shot 都需要输出明确结论。典型结论包括：

- 左上文字区过密：减少品牌角标、镜头编号或页面原始文字。
- 底部三分之一区域拥挤：压缩字幕、移开 CTA、减少多层标题。
- 全帧复杂度过高：降低背景文字密度，给主体留出更清晰的视觉层级。

## 影视化 / AIGC Shot 链路

```mermaid
flowchart LR
  Brief["brief"] --> Script["cinematic script"]
  Script --> Continuity["continuity bible"]
  Continuity --> References["reference assets"]
  References --> ShotDesign["shot design"]
  ShotDesign --> TimeWindow["time windows"]
  TimeWindow --> Requests["external generation requests"]
  Requests --> UserOrMCP["用户手动生成或 JiMeng MCP"]
  UserOrMCP --> Upload["LOCAL_FILE_IMPORT / result registration"]
  Upload --> Assemble["probe / package / final assembly"]
```

本地工具依赖：

- `LOCAL_FILE_IMPORT`
- `FFMPEG_PROBE`
- `ARTIFACT_PACKAGE`
- 可选：`mcp_generation_runner` 通过本地 MCP provider 生成素材

关键产物：

- 外部生成请求 JSON
- Prompt / Negative Prompt
- Reference manifest
- Shot asset package
- external generation result
- ffmpeg probe report

### Shot 分层素材包

每个需要外部生成的视频 shot 会在产物页展示三层计划，避免用户看到重复的“画面说明”或无法判断该复制哪段提示词：

| 字段 | 用户看到什么 | 生成边界 |
|---|---|---|
| `aigcPlan` | 可复制、可编辑、可通过锁定的 AIGC 视频层提示词 | 只生成无文字背景、局部动态、角色/道具运动和氛围；必须给文字区域留白，不生成可读汉字、字幕、Logo 或 UI 文案，避免乱码。 |
| `hyperframesPlan` | 本地 HyperFrames 文字 / 图形层说明 | 精确中文标题、字幕、流程标签、关键帧、UI 卡片和图形强调都由本地渲染。 |
| `ffmpegFusionPlan` | 合成说明 | 用户上传 AIGC 素材后，系统统一规格、裁剪、叠加 HyperFrames 层，并输出完整 shot。 |

产物页的默认操作顺序是：先看主题和概要，再展开生成步骤与依赖关系；用户可编辑提示词和参考图，必要时按要求重新生成提示词；点击通过后内容锁定。视频依赖参考图、故事板或前一素材时，页面会显示依赖关系，支持预览图片和视频。

## Preflight

前端通过 `/api/video/preflight?pipeline=...` 检查：

- local runner 是否在线
- HyperFrames runtime 是否可用
- 本地工具命令是否注册
- profile 所需能力是否满足

云端入口：

- `cloud-backend/internal/core/localrunner/preflight.go`
- `cloud-backend/internal/core/localrunner/preflight_test.go`

前端展示：

- `buildEnvironmentChecklist`
- `EnvironmentChecklistItem`
- `OverviewPage`

## 常见改动入口

| 需求 | 修改位置 | 测试 |
|---|---|---|
| 增加新视频类型 | `directorStudioLogic.ts`、云端 profile / pipeline | `npm run test:director`、`go test ./...` |
| 调整 shot 生成策略 | `generation_plan.go`、`render_strategy.go` | `go test ./internal/agents/video/service` |
| 调整 PlanCompiler 注入阶段 | `plan_compiler.go` | `go test ./internal/core/agentruntime` |
| 调整外部生成请求格式 | `video_creation_external_tools.go`、前端生成包 helper | 前后端对应测试 |
| 调整成片视觉 QA / shot 返修策略 | `video_frame_qa.go`、`plan_compiler.go`、`video_creation_external_tools.go` | `go test ./internal/localtool ./internal/core/agentruntime ./internal/core/worker/tool/builtin` |
| 调整预检规则 | `preflight.go`、`buildEnvironmentChecklist` | `go test ./internal/core/localrunner`、`npm run test:director` |

## 验证命令

```bash
cd frontend
npm run test:director

cd ../cloud-backend
go test ./internal/agents/video/...
go test ./internal/core/agentruntime
go test ./internal/core/localrunner
go test ./internal/core/worker/tool/builtin

cd ../local-backend
go test ./internal/localtool
```

## 继续阅读

- [Frontend Desktop](Frontend-Desktop)
- [Cloud Backend Agent Runtime](Cloud-Backend-Agent-Runtime)
- [Data Artifacts Review Gates](Data-Artifacts-Review-Gates)
- [视频抽帧 QA](Video-Frame-QA)

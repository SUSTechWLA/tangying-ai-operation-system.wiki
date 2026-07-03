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
  Render --> Package["交付包 / 发布文案"]
```

本地工具依赖：

- `HYPERFRAMES_PROJECT_GENERATE`
- `HYPERFRAMES_SNAPSHOT`
- `HYPERFRAMES_RENDER`
- `FFMPEG_PROBE`
- `ARTIFACT_PACKAGE`

适合改动：

- 口播脚本质量：看 `video_creation_external_tools.go` 中脚本/知识类工具。
- 画面结构：看 HyperFrames project executor 和前端预览/导出页。
- 发布文案：看 `buildPublishCopies` 和 publish copy artifact。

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
```

## 继续阅读

- [Frontend Desktop](Frontend-Desktop)
- [Cloud Backend Agent Runtime](Cloud-Backend-Agent-Runtime)
- [Data Artifacts Review Gates](Data-Artifacts-Review-Gates)

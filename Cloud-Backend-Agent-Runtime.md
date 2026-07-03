# Cloud Backend Agent Runtime 模块

[开发者入口](Developer-Guide) · [返回首页](Home)

`cloud-backend/` 是躺营 AIOS 的云端编排核心。它负责用户、项目、Agent plan、DAG、审核门、工具 manifest、local runner 调度和项目产物索引。

## 模块职责

- 提供云端 REST API：auth、video projects、agent runs、reviews、artifacts、local runners。
- 把用户的一句话需求编译成可执行、可审核、可追踪的阶段计划。
- 维护工具注册表和 tool manifest，让 Agent plan 可以选择云端工具或本地工具。
- 通过 local runner service 把本地工具任务下发给用户端。
- 把审核门、decision log、checkpoint、artifact 状态同步到项目。

## 主入口

| 路径 | 作用 |
|---|---|
| `cloud-backend/cmd/tangying-ai-os/main.go` | 云端服务总装配入口，注册所有 handler、service、tool、consumer。 |
| `cloud-backend/internal/core/config/config.go` | 环境变量和默认配置。 |
| `cloud-backend/internal/core/database/database.go` | Postgres migrations。 |
| `cloud-backend/internal/core/auth/` | 登录、注册、JWT、认证中间件。 |
| `cloud-backend/internal/core/apispec/` | OpenAPI/Markdown/TS 类型生成。 |

## Agent Runtime

| 路径 | 作用 |
|---|---|
| `cloud-backend/internal/core/agentruntime/handler.go` | `/api/agent/runs`、reviews、trace 等 API。 |
| `cloud-backend/internal/core/agentruntime/runner.go` | Agent run 生命周期，调用 planner、guard、compiler。 |
| `cloud-backend/internal/core/agentruntime/planner.go` | Planner 接口。 |
| `cloud-backend/internal/core/agentruntime/llm_planner.go` | LLM planner。 |
| `cloud-backend/internal/core/agentruntime/plan_guard.go` | 计划校验和可执行性检查。 |
| `cloud-backend/internal/core/agentruntime/plan_compiler.go` | 把 Agent plan 编译成 DAG 节点和依赖。 |
| `cloud-backend/internal/core/agentruntime/local_capability_validator.go` | 检查 local runner 能力是否满足计划。 |
| `cloud-backend/internal/core/agentruntime/artifact_review.go` | 审核门和 artifact review 辅助逻辑。 |

## Orchestrator 与 Worker

| 路径 | 作用 |
|---|---|
| `cloud-backend/internal/core/orchestrator/service/` | DAG 状态机、依赖检查、调度器、任务控制。 |
| `cloud-backend/internal/core/worker/service/executor.go` | 节点执行器，决定 direct/sandbox/local runner。 |
| `cloud-backend/internal/core/worker/tool/` | Tool interface、registry、manifest service。 |
| `cloud-backend/internal/core/worker/tool/builtin/video_creation_external_tools.go` | 视频创作内置工具和外部工具 manifest。 |
| `cloud-backend/internal/core/localrunner/` | 云端 local runner 注册、preflight、job dispatch。 |

## 请求流

```mermaid
sequenceDiagram
  participant UI as Frontend
  participant API as AgentRuntime Handler
  participant Runner as Agent Runner
  participant Compiler as PlanCompiler
  participant Orch as Orchestrator
  participant Worker as Worker Executor
  participant Local as Local Runner

  UI->>API: POST /api/agent/runs
  API->>Runner: Start run
  Runner->>Runner: Planner + PlanGuard
  Runner->>Compiler: Compile AgentPlan to DAG
  Compiler->>Orch: Create task and nodes
  Orch->>Worker: node ready event
  Worker->>Local: dispatch local job if tool is local
  Local-->>Worker: job result
  Worker-->>Orch: node result
  API-->>UI: reviews / trace / artifacts
```

## 视频项目装配

`main.go` 中 video creation feature gate 会装配：

- `videoRepo.NewProjectRepository`
- `videoSvc.NewProjectService`
- `videoHandler.NewProjectHandler`
- `videoHandler.NewCreationHandler`
- `videoAssistant.NewHandler`
- `workflow.NewRunService`
- `workflow.NewStageApprovalService`
- `artifact.NewService`
- `videoAssets.NewHandler`
- `artifact.NewHandler`

这些服务共同支撑：

- `/api/video-projects`
- `/api/video/preflight`
- `/api/video-projects/:id/artifacts`
- `/api/video-projects/:id/external-generation-results`
- `/api/agent/runs/:id/reviews`
- `/api/agent/runs/:id/trace`

## 本地 runner 调度

云端通过 `cloud-backend/internal/core/localrunner/` 维护 runner session 和 pending job。PlanCompiler 或工具 manifest 生成本地工具节点后，worker 会把任务下发给在线 runner。

典型本地命令包括：

- `HYPERFRAMES_PROJECT_GENERATE`
- `HYPERFRAMES_SNAPSHOT`
- `HYPERFRAMES_RENDER`
- `LOCAL_FILE_IMPORT`
- `mcp_generation_runner`
- `FFMPEG_PROBE`
- `VIDEO_FRAME_QA`
- `ARTIFACT_PACKAGE`

## 常见改动入口

| 需求 | 修改位置 | 测试 |
|---|---|---|
| 增加 Agent 编译规则 | `internal/core/agentruntime/plan_compiler.go` | `go test ./internal/core/agentruntime` |
| 增加工具 manifest | `internal/core/worker/tool/builtin/video_creation_external_tools.go` | `go test ./internal/core/worker/tool/builtin` |
| 调整 render 后视觉 QA 或 shot 返修输出 | `plan_compiler.go`、`video_creation_external_tools.go` | `go test ./internal/core/agentruntime ./internal/core/worker/tool/builtin` |
| 调整本地 runner preflight | `internal/core/localrunner/preflight.go` | `go test ./internal/core/localrunner` |
| 改审核门行为 | `internal/core/agentruntime/handler_review_test.go`、`internal/core/workflow/stage_approval.go` | 相关 package tests |
| 改 video project API | `internal/agents/video/handler/`、`internal/agents/video/service/` | `go test ./internal/agents/video/...` |

## 验证命令

```bash
cd cloud-backend
go test ./...

# 聚焦 Agent Runtime
go test ./internal/core/agentruntime

# 聚焦视频工具
go test ./internal/core/worker/tool/builtin
```

## 继续阅读

- [Video Creation Workflows](Video-Creation-Workflows)
- [视频抽帧 QA](Video-Frame-QA)
- [Local Backend Runner MCP](Local-Backend-Runner-MCP)
- [Data Artifacts Review Gates](Data-Artifacts-Review-Gates)

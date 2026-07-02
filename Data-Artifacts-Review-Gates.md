# Data, Artifacts, Review Gates 模块

[开发者入口](Developer-Guide) · [返回首页](Home)

这个模块解释视频项目运行时最重要的状态对象：`VideoProject`、`AgentRun`、`Artifact`、`Review`、`Trace` 和外部生成结果。

## 核心对象

| 对象 | 代码路径 | 说明 |
|---|---|---|
| `VideoProject` | `cloud-backend/internal/agents/video/model/project.go`、`frontend/src/utils/types.ts` | 用户的视频项目，记录 mode、workflow、generationMode、currentRunId。 |
| `AgentRun` | `cloud-backend/internal/core/agentruntime/plan.go`、`frontend/src/utils/types.ts` | 一次动态 Agent 运行。 |
| `WorkflowRun` | `cloud-backend/internal/core/workflow/run_model.go` | 工作流运行状态和 stage status。 |
| `Artifact` | `cloud-backend/internal/core/artifact/model.go`、`frontend/src/utils/types.ts` | 项目产物，包括脚本、Prompt、视频、包、报告等。 |
| `Review` | `cloud-backend/internal/core/agentruntime/artifact_review.go` | 审核门记录。 |
| `Trace` | `cloud-backend/internal/agents/publish/handler/trace_handler.go`、`agentruntime/handler.go` | 执行节点、输入输出、错误和时长。 |
| `ExternalGenerationResult` | `cloud-backend/internal/agents/video/assets/handler.go` | 用户或 JiMeng 生成后回填的图片/视频结果。 |

## 项目创建到产物流

```mermaid
sequenceDiagram
  participant UI as Frontend
  participant Project as VideoProject API
  participant Agent as Agent Runtime
  participant Artifact as Artifact Service
  participant Review as Review Gate

  UI->>Project: POST /api/video-projects
  Project-->>UI: VideoProject
  UI->>Agent: POST /api/agent/runs with projectId
  Agent->>Artifact: create intermediate artifacts
  Agent->>Review: create review items
  UI->>Agent: GET /reviews /trace
  UI->>Artifact: GET /video-projects/:id/artifacts
  UI->>Review: approve / reject / edit / regenerate
```

## Artifact 规则

重要字段：

- `id`
- `projectId`
- `workflowRunId`
- `stageName`
- `unitId`
- `kind`
- `name`
- `version`
- `storageType`
- `storageRef`
- `inlineJson`
- `metadata`

前端会把 artifact 转成导演台可读结构：

- `buildDirectorArtifacts`
- `buildShotReviewGroups`
- `buildExportDeliveryItems`
- `getArtifactViewerSelection`
- `localArtifactIdFromStorageRef`

## Review Gate

审核门让用户在下游继续前确认产物。前端支持：

- 通过
- 驳回
- 修改提交
- 重新生成

云端对应 API 在 Agent Runtime handler 中处理，并写入 decision log / stage status / artifact stale 状态。

## 外部生成结果回填

影视化 shot 视频会产生外部生成请求。用户生成素材后，前端通过本地 agent 上传文件，再向云端登记：

```mermaid
sequenceDiagram
  participant UI as Frontend
  participant Local as local-agent
  participant Cloud as cloud-backend
  participant Artifact as Artifact Service

  UI->>Local: POST /api/local/artifacts with file
  Local-->>UI: local://projects/... storageRef
  UI->>Cloud: POST /api/video-projects/:id/external-generation-results
  Cloud->>Artifact: Create artifact metadata
  Cloud-->>UI: registered artifact
```

关键路径：

- 前端上传：`uploadAndRegisterShotAsset`、`registerExternalGenerationResult`
- 本地文件：`local-backend/internal/localagent/server.go` 中的 `handleArtifacts` / `handleArtifactByID`
- 云端登记：`cloud-backend/internal/agents/video/assets/handler.go`
- artifact service：`cloud-backend/internal/core/artifact/service.go`

## Trace 与错误定位

前端“追踪”页依赖：

- `getAgentRunTrace`
- `buildDirectorTraceNodes`
- `traceNodeHasError`
- `normalizeDirectorErrorMessage`

云端 trace 能显示：

- node id / name / type
- status
- tool
- input/output summary
- error / errorMessage
- duration
- created/started/completed timestamps

真实用户排障时，优先看 trace 页而不是日志。

## 常见改动入口

| 需求 | 修改位置 | 测试 |
|---|---|---|
| 新增 artifact 类型展示 | `DirectorStudioPage.tsx`、`directorStudioLogic.ts` | `npm run test:director` |
| 改 artifact 存储/读取 | `cloud-backend/internal/core/artifact/` | `go test ./internal/core/artifact` |
| 改外部生成结果登记 | `cloud-backend/internal/agents/video/assets/handler.go` | `go test ./internal/agents/video/assets` |
| 改审核门流程 | `cloud-backend/internal/core/agentruntime/handler.go`、`workflow/stage_approval.go` | `go test ./internal/core/agentruntime ./internal/core/workflow` |
| 改 trace 展示 | `buildDirectorTraceNodes` | `npm run test:director` |

## 验证命令

```bash
cd frontend
npm run test:director

cd ../cloud-backend
go test ./internal/core/artifact
go test ./internal/core/agentruntime
go test ./internal/agents/video/assets
go test ./internal/core/workflow
```

## 继续阅读

- [Frontend Desktop](Frontend-Desktop)
- [Cloud Backend Agent Runtime](Cloud-Backend-Agent-Runtime)
- [Video Creation Workflows](Video-Creation-Workflows)

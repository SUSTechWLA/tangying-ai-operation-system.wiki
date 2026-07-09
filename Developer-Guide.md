# 开发者快速上手

[返回首页](Home) · [English Home](English)

这页给第一次接触躺营 AIOS 的开发者使用。建议先读这页，再按模块进入细节页。Wiki 中的代码路径以 `develop_go` 当前结构为准，核心上线代码仍以 `release` 为准。

## 先理解一句话

躺营 AIOS 是“云端编排 + 本地执行”的视频创作系统：

- 云端负责账号、项目、Agent plan、DAG、审核门、工具 manifest 和状态持久化。
- 本地端负责用户机器上的文件、模型配置、本地 runner、HyperFrames/FFmpeg 工具、MCP provider 和即梦 CLI。
- 前端负责把这套链路包装成创作者能操作的导演台。

```mermaid
flowchart LR
  UI["frontend<br/>React + Electron"] --> Cloud["cloud-backend<br/>API + Agent Runtime"]
  Cloud --> Runner["local runner<br/>cloud job dispatcher"]
  UI --> Local["local-backend<br/>settings + artifacts + MCP"]
  Runner --> LocalTools["local tools<br/>HyperFrames / FFmpeg / MCP"]
  LocalTools --> Artifacts["artifacts<br/>local://projects/..."]
  Artifacts --> UI
```

## 推荐阅读顺序

1. [Frontend Desktop](Frontend-Desktop)：先看用户端如何启动项目、展示审核、回填素材。
2. [Cloud Backend Agent Runtime](Cloud-Backend-Agent-Runtime)：理解云端怎么把用户需求变成可执行计划。
3. [Local Backend Runner MCP](Local-Backend-Runner-MCP)：理解本地 runner、local tools 和 MCP provider。
4. [Video Creation Workflows](Video-Creation-Workflows)：理解两种视频类型和 profile/preflight。
5. [工具边界](Tool-Boundary)：理解 Agent Core、Cloud Native Tool、Local Native Tool、MCP Provider Tool、HTTP / Queue / Legacy 的职责边界。
6. [Fresh Knowledge Policy](Fresh-Knowledge-Policy)：理解新闻搜索和 fresh knowledge 如何被 `KnowledgePolicy`、`HybridToolRetriever`、`PlanGuard` 三层控制。
7. [Local Native Tool vs MCP Provider](Local-Tool-vs-MCP-Provider)：理解新增 CLI / AIGC provider 为什么必须走标准 MCP。
8. [视频抽帧 QA](Video-Frame-QA)：理解成片抽帧、shot 级指标和返修计划。
9. [JiMeng MCP Integration](JiMeng-MCP-Integration)：理解即梦 CLI 如何被包装成标准 MCP provider。
10. [Data Artifacts Review Gates](Data-Artifacts-Review-Gates)：理解项目、产物、审核门和 trace 的状态流。
11. [版本管理与发布规范](Version-Management)：理解 develop_go、release、README 和 tag 的协作规则。

## 仓库结构

```text
frontend/                       React + Electron 桌面用户端
frontend/src/pages/             导演台、系统设置页、前端业务逻辑
frontend/src/services/          cloud API / local agent API client
frontend/electron/              Electron 主进程和本地 agent 启动逻辑

cloud-backend/                  Go 云端核心服务
cloud-backend/cmd/tangying-ai-os/main.go
cloud-backend/internal/core/    Agent runtime、orchestrator、artifact、auth、localrunner
cloud-backend/internal/agents/video/
cloud-backend/skills/           视频创作 skill 定义
cloud-backend/configs/          pipeline 配置

local-backend/                  Go 本地 agent 和 runner
local-backend/cmd/local-agent/  本地 agent 入口
local-backend/internal/localtool/
local-backend/internal/localmcp/

mcp/                            标准 MCP 服务目录
mcp/jimeng/                     JiMeng / Dreamina CLI stdio MCP server

skill-capabilities/             能力包和 role agent 定义
hyperframes-render-service/     可选 HyperFrames 渲染服务
```

## 本地启动

从仓库根目录启动：

```bash
# 云端 backend，会拉起 docker compose 依赖
bash scripts/start-cloud-backend.sh

# 本地 agent / runner
bash scripts/start-local-backend.sh

# 前端开发页
bash scripts/start-frontend.sh
```

常用地址：

```text
Cloud backend: http://localhost:8080
Cloud API docs: http://localhost:8080/docs
Local agent:   http://127.0.0.1:18080
Local docs:    http://127.0.0.1:18080/api/local/docs
Frontend dev:  http://127.0.0.1:5173
```

## 验证命令

```bash
cd frontend
npm run test:director
npm run lint
npm run build

cd ../cloud-backend
go test ./...

cd ../local-backend
go test ./...
```

## 常见开发任务入口

| 想改什么 | 先看哪里 |
|---|---|
| 导演台 UI、审核页、产物页、即梦设置 | [Frontend Desktop](Frontend-Desktop) |
| Agent plan、审核门、工具选择、PlanCompiler | [Cloud Backend Agent Runtime](Cloud-Backend-Agent-Runtime) |
| 本地工具、runner、文件上传、local:// artifact | [Local Backend Runner MCP](Local-Backend-Runner-MCP) |
| 两种视频类型、profile、preflight、skill/workflow | [Video Creation Workflows](Video-Creation-Workflows) |
| ToolManifest、Agent Core、Native/MCP/HTTP/Queue/Legacy 边界 | [工具边界](Tool-Boundary) |
| 新闻搜索误触发、fresh knowledge 策略、no-web policy | [Fresh Knowledge Policy](Fresh-Knowledge-Policy) |
| 新 CLI / AIGC provider、本地原生工具和 MCP provider 边界 | [Local Native Tool vs MCP Provider](Local-Tool-vs-MCP-Provider) |
| 成片抽帧 QA、shot 级指标、返修计划 | [视频抽帧 QA](Video-Frame-QA) |
| 即梦 CLI、标准 MCP provider、新 CLI 能力接入 | [JiMeng MCP Integration](JiMeng-MCP-Integration) |
| 分支、tag、release README 更新 | [版本管理与发布规范](Version-Management) |
| Artifact、Review、Trace、外部生成结果登记 | [Data Artifacts Review Gates](Data-Artifacts-Review-Gates) |

## 分支约定

- `develop_go`：开发者分支。后续需求、修复和实验都先在这里开发和验证；文档中有时口语写作 `developgo`，均指这个实际分支。
- `release`：发布分支。只有通过验证、准备公开展示的核心代码才能合入；合入 release 时必须同步更新 README 的 `Release 更新`。
- `main`：保留为稳定入口或后续保护分支，不直接承接日常需求。
- `tag`：每次 release 合入后必须打版本 tag，例如 `v0.1.3`。
- 当前发布基线：`v0.1.3`，包含 shot 级视频 QA 和返修计划。
- Wiki：维护项目说明、模块说明和版本管理规则；重大架构或发布规则变化必须同步更新。

详细规则见 [版本管理与发布规范](Version-Management)。

## 继续阅读

- [Frontend Desktop](Frontend-Desktop)
- [Cloud Backend Agent Runtime](Cloud-Backend-Agent-Runtime)
- [Local Backend Runner MCP](Local-Backend-Runner-MCP)
- [Video Creation Workflows](Video-Creation-Workflows)
- [工具边界](Tool-Boundary)
- [Fresh Knowledge Policy](Fresh-Knowledge-Policy)
- [Local Native Tool vs MCP Provider](Local-Tool-vs-MCP-Provider)
- [视频抽帧 QA](Video-Frame-QA)
- [JiMeng MCP Integration](JiMeng-MCP-Integration)
- [Data Artifacts Review Gates](Data-Artifacts-Review-Gates)
- [版本管理与发布规范](Version-Management)

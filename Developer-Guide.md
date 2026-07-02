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
5. [JiMeng MCP Integration](JiMeng-MCP-Integration)：理解即梦 CLI 如何被包装成本地 MCP。
6. [Data Artifacts Review Gates](Data-Artifacts-Review-Gates)：理解项目、产物、审核门和 trace 的状态流。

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
local-backend/cmd/jimeng-mcp/   JiMeng MCP HTTP server 入口
local-backend/internal/localtool/
local-backend/internal/localmcp/
local-backend/internal/jimengmcp/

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
| 即梦 CLI、MCP server、LOCAL_MCP_TOOL_CALL | [JiMeng MCP Integration](JiMeng-MCP-Integration) |
| Artifact、Review、Trace、外部生成结果登记 | [Data Artifacts Review Gates](Data-Artifacts-Review-Gates) |

## 分支约定

- `release`：只放可上线核心代码和面向访客的 README。
- `develop_go`：合入最新 release 后继续开发、验证和维护文档。
- Wiki：用于项目介绍、开发者参考和模块拆解，不反向污染 release。

## 继续阅读

- [Frontend Desktop](Frontend-Desktop)
- [Cloud Backend Agent Runtime](Cloud-Backend-Agent-Runtime)
- [Local Backend Runner MCP](Local-Backend-Runner-MCP)
- [Video Creation Workflows](Video-Creation-Workflows)
- [JiMeng MCP Integration](JiMeng-MCP-Integration)
- [Data Artifacts Review Gates](Data-Artifacts-Review-Gates)


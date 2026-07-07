# Local Backend Runner MCP 模块

[开发者入口](Developer-Guide) · [返回首页](Home)

`local-backend/` 是用户机器上的本地 agent。它负责本地目录、本地模型配置、文件 artifacts、本地 runner、工具执行器和 MCP provider 管理。

## 模块职责

- 提供本地 HTTP API：健康检查、路径、日志、模型 provider、artifact、MCP provider、JiMeng setup。
- 按用户 token/device id 注册 cloud local runner。
- 拉取云端下发的本地任务，并调用本地工具 registry 执行。
- 维护本地文件和 `local://projects/...` 引用。
- 读取/调用已注册 MCP provider，例如 JiMeng MCP；内置视频 QA 也通过标准 stdio MCP server 执行。
- 执行本地 IP 数字人口播渲染：加载角色资产、分析口播音频、生成口型和动作时间轴、渲染角色层并通过 FFmpeg 合成。

## 主入口

| 路径 | 作用 |
|---|---|
| `local-backend/cmd/local-agent/main.go` | 本地 agent 入口；启动 HTTP server，按条件启动 runner loop。 |
| `local-backend/internal/localagent/server.go` | 本地 HTTP server、路由和目录初始化。 |
| `local-backend/internal/localrunner/client.go` | 云端 runner API client。 |
| `local-backend/internal/localrunner/loop.go` | runner loop：注册能力、拉取任务、执行、回报结果。 |
| `local-backend/internal/localtool/registry.go` | 本地工具命令白名单和 executor registry。 |
| `local-backend/internal/localtool/bootstrap.go` | 注册默认本地 executor。 |

## 本地 API

`localagent.Server.routes()` 暴露：

```text
GET  /api/local/health
GET  /api/local/paths
GET  /api/local/logs
GET  /api/local/model-providers
POST /api/local/model-providers
GET  /api/local/mcp-providers
POST /api/local/mcp-providers
GET  /api/local/mcp-providers/status
GET  /api/local/jimeng/setup/status
POST /api/local/jimeng/setup/install-cli
POST /api/local/jimeng/setup/register-mcp
POST /api/local/jimeng/setup/login-headless
POST /api/local/jimeng/setup/check-login
GET/POST /api/local/artifacts
GET /api/local/docs
```

## Runner 启动条件

`local-agent` 只有同时拿到这些参数才会启动 runner loop：

- `TANGYING_CLOUD_API_BASE` 或 `--cloud-api-base`
- `TANGYING_USER_TOKEN` 或 `--user-token`
- `TANGYING_DEVICE_ID` 或 `--device-id`

桌面端登录后会把用户 token 和 device id 同步给 Electron 主进程，再用于启动本地 agent/runner。

## 本地工具命令

`localtool/registry.go` 中的白名单包含：

```text
HYPERFRAMES_PROJECT_GENERATE
HYPERFRAMES_RENDER
HYPERFRAMES_LINT
HYPERFRAMES_SNAPSHOT
FFMPEG_PROBE
VIDEO_FRAME_QA
LOCAL_IP_TALKING_AVATAR_RENDER
ARTIFACT_PACKAGE
LOCAL_FILE_IMPORT
LOCAL_MCP_TOOL_CALL
FINAL_REVIEW
```

`LOCAL_MCP_TOOL_CALL` 是本地 Agent 内部的通用 MCP provider 桥接命令，不是给某个 CLI 单独注册的专用 tool。后续新增 CLI 能力时，应先在 `mcp/` 下实现标准 MCP server，再通过 provider 配置接入。

常见 executor：

| Executor | 路径 | 作用 |
|---|---|---|
| HyperFrames project | `internal/localtool/hyperframes_project.go` | 生成本地 HTML/asset 项目。 |
| HyperFrames render/snapshot | `internal/localtool/hyperframes_render.go`、`hyperframes_snapshot.go` | 调用渲染服务生成预览或 MP4。 |
| Local file import | `internal/localtool/local_file_import.go` | 把用户上传文件登记成 local artifact。 |
| MCP tool call | `internal/localtool/mcp_tool_call.go` | 调用本机 MCP provider。 |
| FFmpeg probe | `internal/localtool/ffmpeg_probe.go` | 检测视频文件。 |
| Video frame QA | `internal/localtool/video_frame_qa.go` + `mcp/video_qa/server.py` | Go executor 做路径校验和 MCP 调用，Python MCP server 对最终视频抽帧，输出 contact sheet、逐帧指标、shot 级结论和返修计划。 |
| Local IP talking avatar | `internal/localtool/ip_talking_avatar.go` | 使用已有 IP 角色资产、口播音频、字幕和背景，本地生成卡通数字人口播视频。 |
| Artifact package | `internal/localtool/artifact_package.go` | 打包交付物。 |

## MCP provider 管理

| 路径 | 作用 |
|---|---|
| `local-backend/internal/localmcp/client.go` | JSON-RPC MCP client，支持 `tools/list` 和 `tools/call`。 |
| `local-backend/internal/localmcp/types.go` | ProviderConfig、Tool、CallResult 类型。 |
| `local-backend/internal/localagent/mcp_providers.go` | 保存 provider 配置、检查状态、JiMeng setup API。 |
| `local-backend/internal/localtool/mcp_tool_call.go` | 通用 MCP provider 调用 executor。 |

MCP provider 配置存储在本地 agent config 目录，云端只通过 runner 下发 providerId/toolName/payload，不保存用户的 MCP 凭据。

## 数据流

```mermaid
sequenceDiagram
  participant Cloud as cloud-backend
  participant Runner as localrunner.Loop
  participant Registry as localtool.Registry
  participant MCP as localmcp.Client
  participant Tool as External MCP Server

  Runner->>Cloud: register capabilities
  Cloud-->>Runner: pending local job
  Runner->>Registry: Execute(job.command)
  alt MCP provider bridge
    Registry->>MCP: CallTool(providerId, toolName, payload)
    MCP->>Tool: JSON-RPC tools/call
    Tool-->>MCP: MCP result
  else other local tool
    Registry->>Registry: run executor
  end
  Registry-->>Runner: local result
  Runner-->>Cloud: report success/failure
```

## 常见改动入口

| 需求 | 修改位置 | 测试 |
|---|---|---|
| 新增本地命令 | `localtool/registry.go`、`localtool/bootstrap.go` | `go test ./internal/localtool` |
| 调整 IP 数字人口播渲染 | `localtool/ip_talking_avatar*.go`、`assets/characters/*` | `go test ./internal/localtool ./internal/localrunner` |
| 调整视频 QA 指标或返修计划 | `mcp/video_qa/server.py`，必要时同步 `localtool/video_frame_qa.go` 的桥接参数 | `python3 mcp/video_qa/test_server.py`；`RUN_VIDEO_QA_MCP_E2E=1 go test ./internal/localtool -run TestVideoFrameQAExecutorRunsDefaultVideoQAMCPServer -count=1` |
| 新增本地 API | `localagent/server.go` | `go test ./internal/localagent` |
| 改 runner 协议 | `localrunner/client.go`、`localrunner/loop.go` | `go test ./internal/localrunner` |
| 改 MCP provider 配置 | `localagent/mcp_providers.go`、`localmcp/client.go` | `go test ./internal/localagent ./internal/localmcp` |
| 改 artifact 本地存储 | `localagent/server.go` 中的 `handleArtifacts` / `handleArtifactByID` | `go test ./internal/localagent` |

## 验证命令

```bash
cd local-backend
go test ./...

# 验证内置 Video QA MCP
cd ..
python3 mcp/video_qa/test_server.py
cd local-backend
RUN_PYTHON_MCP_INTEGRATION=1 go test ./internal/localmcp -run TestClientListsToolsFromVideoQAPythonMCPServer -count=1
RUN_VIDEO_QA_MCP_E2E=1 go test ./internal/localtool -run TestVideoFrameQAExecutorRunsDefaultVideoQAMCPServer -count=1

# 启动本地 agent
go run ./cmd/local-agent --addr 127.0.0.1:18080
```

## 继续阅读

- [Local IP Talking Avatar Render](Local-IP-Talking-Avatar-Render)
- [视频抽帧 QA](Video-Frame-QA)
- [JiMeng MCP Integration](JiMeng-MCP-Integration)
- [Cloud Backend Agent Runtime](Cloud-Backend-Agent-Runtime)
- [Data Artifacts Review Gates](Data-Artifacts-Review-Gates)

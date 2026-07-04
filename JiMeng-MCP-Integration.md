# JiMeng MCP Integration 模块

[开发者入口](Developer-Guide) · [返回首页](Home)

JiMeng / Dreamina 集成的目标是：把用户本机的 Dreamina CLI 包装成标准 MCP 服务，让云端编排可以在需要 AIGC 图片或视频素材时，通过本地 runner 调用用户自己的即梦账号。

## 设计边界

- 用户显式点击后才安装或更新 Dreamina CLI。
- Dreamina OAuth、积分、任务历史和日志留在用户本机。
- 云端不保存 Dreamina 凭据，也不直接调用 Dreamina API。
- 未启用 JiMeng MCP 时，系统继续展示可复制生成包和手动上传流程。
- 后续所有 CLI 模式接入都走同一类 MCP provider，不再为单个 CLI 写专用直连 tool。

## 主要代码路径

| 路径 | 作用 |
|---|---|
| `frontend/src/pages/DirectorStudioPage.tsx` | `JiMengSetupPanel`，负责安装、注册、登录、启用开关。 |
| `frontend/src/services/localAgent.ts` | JiMeng setup API client。 |
| `local-backend/internal/localagent/mcp_providers.go` | 本地 MCP provider 配置、状态检测、JiMeng setup routes。 |
| `local-backend/internal/localmcp/client.go` | MCP JSON-RPC client。 |
| `local-backend/internal/localtool/mcp_tool_call.go` | 通用 MCP provider 调用 executor。 |
| `cloud-backend/internal/core/worker/tool/builtin/video_creation_external_tools.go` | 云端 `mcp_generation_runner` manifest。 |
| `mcp/jimeng/server.py` | JiMeng / Dreamina CLI stdio MCP server，暴露 `tools/list` 和 `tools/call`。 |

## 工具列表

`mcp/jimeng/server.py` 暴露：

```text
jimeng.check_status
jimeng.inspect_command
jimeng.login_headless
jimeng.check_login
jimeng.generate_image
jimeng.generate_video
jimeng.query_result
jimeng.list_task
```

## 安装和注册流程

```mermaid
sequenceDiagram
  participant UI as Frontend
  participant Local as local-agent
  participant CLI as Dreamina CLI
  participant MCP as mcp/jimeng/server.py

  UI->>Local: GET /api/local/jimeng/setup/status
  UI->>Local: POST /api/local/jimeng/setup/install-cli
  Local->>CLI: curl -fsSL https://jimeng.jianying.com/cli | bash
  UI->>Local: POST /api/local/jimeng/setup/register-mcp
  Local->>Local: save provider id=jimeng command=python3 args=mcp/jimeng/server.py
  UI->>Local: POST /api/local/jimeng/setup/login-headless
  Local->>MCP: tools/call jimeng.login_headless
  MCP->>CLI: dreamina login --headless
  UI->>Local: POST /api/local/jimeng/setup/check-login
```

## 生成调用链

```mermaid
sequenceDiagram
  participant Cloud as cloud-backend
  participant Runner as local runner
  participant Tool as MCP provider executor
  participant MCP as mcp/jimeng/server.py
  participant CLI as dreamina

  Cloud->>Runner: local job runner=mcp_generation_runner
  Runner->>Tool: providerId=jimeng toolName=jimeng.generate_video
  Tool->>MCP: JSON-RPC tools/call
  MCP->>CLI: dreamina text2video/image2video...
  CLI-->>MCP: submit_id / result
  MCP-->>Tool: MCPToolCallResult
  Tool-->>Runner: local job result
  Runner-->>Cloud: node output
```

## 前端启用条件

`isJiMengReady(status)` 要求：

- `dreaminaAvailable === true`
- provider `id === "jimeng"` reachable
- tools 中包含 `jimeng.generate_video`

只有 ready 后，用户才能开启“自动调用即梦生成素材”。开启后，新项目启动 context 会带上：

```text
aigcProvider: "jimeng_mcp"
```

## 常见改动入口

| 需求 | 修改位置 | 测试 |
|---|---|---|
| 增加 Dreamina CLI 命令参数 | `mcp/jimeng/server.py` | `python3 -m py_compile mcp/jimeng/server.py` |
| 增加 MCP tool | `mcp/jimeng/server.py` | `RUN_PYTHON_MCP_INTEGRATION=1 go test ./internal/localmcp -run TestClientListsToolsFromPythonMCPServer -count=1` |
| 改本地 MCP provider 保存逻辑 | `localagent/mcp_providers.go` | `go test ./internal/localagent` |
| 改云端调用 JiMeng 的 manifest | `video_creation_external_tools.go` | `go test ./internal/core/worker/tool/builtin` |
| 改前端安装/登录流程 | `DirectorStudioPage.tsx`、`localAgent.ts` | `npm run test:director && npm run build` |

## 手工验证

```bash
python3 mcp/jimeng/server.py

# 另一个终端
curl -s http://127.0.0.1:18080/api/local/jimeng/setup/status
```

自动化验证：

```bash
cd local-backend
RUN_PYTHON_MCP_INTEGRATION=1 go test ./internal/localmcp -run TestClientListsToolsFromPythonMCPServer -count=1
go test ./internal/localmcp ./internal/localagent ./internal/localtool

cd ../cloud-backend
go test ./internal/core/worker/tool/builtin
```

## 继续阅读

- [Closed Beta Runbook](Closed-Beta-Runbook)
- [MCP Provider Integration](MCP-Provider-Integration)
- [Local Backend Runner MCP](Local-Backend-Runner-MCP)
- [Video Creation Workflows](Video-Creation-Workflows)
- [Frontend Desktop](Frontend-Desktop)

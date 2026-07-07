# Frontend Desktop 模块

[开发者入口](Developer-Guide) · [返回首页](Home)

`frontend/` 是用户真正看到的桌面创作台。它用 React + Vite 构建页面，用 Electron 包装桌面端，并通过两个 service 层分别访问云端 API 和本地 agent。

## 模块职责

- 登录、注册、恢复登录态。
- 展示“躺营导演台”：项目创建、视频类型选择、审核、追踪、产物、角色、导出、系统设置。
- 管理本地模型 provider 设置，确保 API Key 只保存在本地。
- 展示 JiMeng / Dreamina CLI 的一键安装、MCP 注册、登录授权和启用开关。
- 把外部生成请求包装成可复制生成包，降低用户到第三方模型网站操作的成本。
- 把 shot 产物从技术 artifact 列表整理成 1-6 步创作工作台，直接展示脚本/口播、参考图、AIGC/HyperFrames 提示词、字幕时间轴、上传回填和完整视频预览。

## 主要代码路径

| 路径 | 作用 |
|---|---|
| `frontend/src/App.tsx` | 登录态恢复、本地服务健康检查、进入 `DirectorStudioPage`。 |
| `frontend/src/components/AuthScreen.tsx` | 登录/注册页，说明云端账号和本地 API Key 的边界。 |
| `frontend/src/pages/DirectorStudioPage.tsx` | 导演台主页面，包含概览、审核、追踪、产物、导出和 JiMeng 设置面板。 |
| `frontend/src/pages/directorStudioLogic.ts` | 纯逻辑 helper：profile、preflight checklist、stage/artifact/trace 展示、外部生成包。 |
| `frontend/src/pages/DesktopPage.tsx` | 本地服务状态和基础模型 provider 设置。 |
| `frontend/src/services/api.ts` | 云端 API client，自动带 auth token。 |
| `frontend/src/services/localAgent.ts` | 本地 agent API client，包含 model provider、artifact、JiMeng setup。 |
| `frontend/src/services/auth.ts` | auth session、refresh token、device id、本地 runner session 同步。 |
| `frontend/electron/main.cjs` | Electron 主进程，启动本地 agent 并传用户 token/device id。 |
| `frontend/electron/preload.cjs` | 暴露安全的 `window.electronAPI`。 |

## 页面数据流

```mermaid
sequenceDiagram
  participant U as User
  participant UI as DirectorStudioPage
  participant Cloud as cloud-backend
  participant Local as local-agent

  U->>UI: 登录并输入视频主题
  UI->>Local: GET /api/local/health
  UI->>Cloud: GET /api/video/preflight
  UI->>Cloud: POST /api/video-projects
  UI->>Cloud: POST /api/agent/runs
  Cloud-->>UI: runId / taskId / stages
  UI->>Cloud: GET reviews / trace / artifacts
  UI->>Local: 上传本地素材或读取 local artifact
  UI->>Cloud: 登记外部生成结果
```

## 视频类型入口

视频 profile 在 `frontend/src/pages/directorStudioLogic.ts` 中定义：

- `voice_visual`：口播 / 知识类视频，依赖 `HYPERFRAMES_PROJECT_GENERATE`、`HYPERFRAMES_SNAPSHOT`、`HYPERFRAMES_RENDER`、`FFMPEG_PROBE`、`ARTIFACT_PACKAGE`。
- `aigc_shot`：影视化 / AIGC shot 视频，依赖 `LOCAL_FILE_IMPORT`、`FFMPEG_PROBE`、`ARTIFACT_PACKAGE`。

切换 profile 会改变：

- 云端 preflight pipeline：`wf-guided-image-text-video` 或 `wf-aigc-shot-video`
- 创建项目 payload：`mode`、`generationMode`、`workflowName`
- 启动 agent run 的 context
- 用户下一步提示

## JiMeng 设置面板

`DirectorStudioPage.tsx` 中的 `JiMengSetupPanel` 负责：

- 读取 `/api/local/jimeng/setup/status`
- 点击安装/更新 Dreamina CLI
- 注册 JiMeng MCP provider
- 获取 Dreamina 登录码
- 检查登录状态
- 判断 `jimeng.generate_video` 是否可用
- 在新项目 context 中写入 `aigcProvider: "jimeng_mcp"`

前端只展示和转发用户动作，不保存 Dreamina 凭据。

## 外部生成交付体验

关键 helper 在 `directorStudioLogic.ts`：

- `buildExternalGenerationTaskPackage`
- `externalGenerationReferenceCopyText`
- `externalGenerationGuideSteps`

页面入口在 `DirectorStudioPage.tsx`：

- `ShotExternalRequestCard`
- `ExternalGenerationRequestPanel`
- `ExternalReferenceCard`

这些组件把 Prompt、Negative Prompt、参数、参考图、锁定要求和上传位置组合成用户可复制内容。

## Shot 产物工作台

`DirectorStudioPage.tsx` 中的 shot workspace 负责把 `DirectorShotReviewGroup` 展示为创作者能逐步校对的页面：

- 自动按 `voice_visual` 或 `aigc_shot` profile 展示不同主线。口播类强调口播稿、HyperFrames 时间线和 AIGC 插入素材；影视类强调剧本、跨 shot 一致性、角色/场景/道具参考、故事板和 AIGC 主画面。
- 步骤按 1-6 线性排列。上传、回填、复制提示词、图片查看、字幕校对和完整 shot 预览都放在相关步骤内。
- `ShotArtifactPreview` 直接展示图片、视频、字幕和文本内容。图片支持点击放大并生成返工提示词；视频支持内嵌播放和大弹窗播放。
- 页面隐藏正常成功态的技术噪音，例如 raw `local://` 引用、`已登记`、`预览已就绪` 和正常 `valid` 徽标；失败、缺失、上传中、可复制、可回填等需要用户处理的状态仍会显示。
- `localArtifactRawUrl` 和 Vite `/api/local` proxy 让浏览器开发环境也能直接预览本地视频，避免 local artifact raw fetch 被跨域或错误 base URL 阻断。

## 常见改动入口

| 需求 | 修改位置 | 需要同步测试 |
|---|---|---|
| 增加视频类型 | `directorStudioLogic.ts` 的 `videoCreationProfileList` | `frontend/scripts/director-studio-logic-check.mjs` |
| 改导演台信息架构 | `DirectorStudioPage.tsx`、`DirectorNavKey` | `npm run test:director` |
| 改即梦安装/登录 UI | `JiMengSetupPanel`、`localAgent.ts` | `local-backend/internal/localagent/server_test.go` |
| 改外部生成包文案 | `buildExternalGenerationTaskPackage` | `director-studio-logic-check.mjs` |
| 改本地模型设置 | `DesktopPage.tsx`、`localAgent.ts` | `npm run lint && npm run build` |

## 验证命令

```bash
cd frontend
npm run test:director
npm run lint
npm run build
```

## 继续阅读

- [Cloud Backend Agent Runtime](Cloud-Backend-Agent-Runtime)
- [Local Backend Runner MCP](Local-Backend-Runner-MCP)
- [JiMeng MCP Integration](JiMeng-MCP-Integration)

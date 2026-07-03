# 版本管理与发布规范

[开发者入口](Developer-Guide) · [返回首页](Home)

这页是项目后续开发和发布的固定规则。目标是让开源后的访客能从 README 看到最新 release 内容，让开发者能从 Wiki 明确分支职责，并用 tag 追踪每次可用版本。

## 分支职责

| 分支 | 职责 | 规则 |
|---|---|---|
| `develop_go` | 开发者分支 | 后续需求、修复、实验和联调都先进入这里。文档中口语写作 `developgo` 时，也指这个实际分支。 |
| `release` | 发布分支 | 只合入通过验证、准备公开展示的核心代码。每次合入必须同步更新 README 的 `Release 更新`。 |
| `main` | 稳定入口 | 保留为后续稳定入口或保护分支，不承接日常需求。 |

禁止把临时验证目录、一次性 demo、个人脚本和未清理产物合入 `release`。当前仓库里类似 `tmp/`、`test/`、`promo/` 的本地临时目录不属于 release 内容，除非后续明确产品化。

## 发布流程

1. 在 `develop_go` 完成需求开发、代码评审和自动化验证。
2. 将通过验证的核心代码合入 `release`。
3. 更新 `README.md` 的 `Release 更新`，说明本次版本面向用户和开发者的核心变化。
4. 更新 Wiki 中受影响的模块说明，尤其是架构、启动、MCP、版本管理规则。
5. 在 `release` 上创建语义化版本 tag。
6. 推送 `release` 和 tag 到远端。

## README 更新要求

每次合入 `release`，README 必须包含：

- 当前版本号，例如 `v0.1.4`。
- 具体日期。
- 用户能感知的能力变化。
- 开发者需要知道的架构变化。
- 已删除、迁移或弃用的旧入口。

README 面向首次访问仓库的人，写法要聚焦“这个版本能做什么”和“为什么可信”，不要只写内部提交细节。

## Tag 规则

使用语义化版本：

- `v0.x.y`：内测期或接口仍可能调整的版本。
- `v1.x.y`：公开稳定版本。
- `x` 增加：新增较大能力或架构边界变化。
- `y` 增加：修复、兼容性增强、小功能补充。

推荐命令：

```bash
git checkout release
git pull --ff-only
git tag -a v0.1.4 -m "release: v0.1.4"
git push origin release
git push origin v0.1.4
```

如果版本号已经发布，不要移动 tag；修复问题应发布下一个 patch 版本。

## MCP 扩展规则

后续所有 CLI 模式接入都使用标准 MCP 协议：

- CLI 能力放在仓库根目录 `mcp/` 下，允许 Python、Go、Node 或其他语言实现。
- 每个 MCP 服务自己负责包装第三方 CLI、登录态和参数转换。
- 本系统只关心 MCP provider 注册、`tools/list`、`tools/call` 和结果归档。
- 不再为某个 CLI 在云端或本地写专用直连 tool。

当前基线：JiMeng / Dreamina CLI 已迁移到 `mcp/jimeng/server.py`，Video QA 已迁移到 `mcp/video_qa/server.py`；云端使用 `mcp_generation_runner` 或稳定本地命令触发，具体 CLI / 媒体能力由本地 Agent 通过标准 MCP provider 或内置 stdio MCP 桥接调用。

## 当前发布基线

### v0.1.4 - 2026-07-03

- 视频抽帧 QA 拆成标准 Python MCP 服务：`mcp/video_qa/server.py` 暴露 `video_qa.analyze_video`。
- 本地 `VIDEO_FRAME_QA` 只保留路径校验、`local://` 解析和 MCP 调用，重媒体 QA 算法不再写死在 Go runner 中。
- 成片 QA 输出稳定升级为 `SHOT_QA_REPORT` 和 `SHOT_REPAIR_PLAN`，前端审核面板优先展示 shot 级结论、量化指标和返修建议。
- 新增 Python MCP server 自测、Go stdio MCP 集成测试和 `VIDEO_FRAME_QA` MCP E2E 测试。
- 已在 `release` 分支重新跑通 42 秒 16:9 视频宣传片完整链路：脚本、质量门、预览、渲染、Video QA MCP、发布文案全部成功；QA 结果 `score=100`，6 个 shot 全部 `PASS`。

### v0.1.3 - 2026-07-03

- 自动化视频流水线新增 shot 级成片视觉 QA。
- `VIDEO_FRAME_QA` 在最终渲染后输出抽帧图片、contact sheet、JSON 报告、`shotSummaries` 和 `repairPlan`。
- 每个 shot 都有 `metricSummary`、`score`、`passed`、`needsRegeneration`、`conclusion` 和 `recommendations`。
- QA 结论统一为 `approve`、`manual_review` 或 `regenerate_shots`，便于后续自动返修和人工复看。
- 已通过系统完整生成 30 秒 16:9 “视频 Agent”宣传视频，QA 得分 100，`repairPlan.nextAction=approve`。

### v0.1.2 - 2026-07-03

- 动态视频计划在 render 后自动插入 `visual_qa`。
- 本地 `VIDEO_FRAME_QA` 输出 JSON 报告、抽帧图片和 contact sheet。
- QA 审核门阻断 publish，人工确认后才继续发布文案。
- 本地 artifact 的 `localPath` 可被下游本地工具解析为真实视频路径。

### v0.1.1 - 2026-07-03

- 跑通影视化 / AIGC shot 视频从页面启动、审核门确认、JiMeng MCP 提交、素材下载、本地渲染到最终 artifact 的完整闭环。
- JiMeng MCP 真实生成 16:9 AIGC 视频素材，最终宣传片可混合 MCP 素材、系统页面演示、字幕和音频。
- 修复成功任务被旧失败状态覆盖、本地 runner 被 stale job 阻塞、最终 artifact 反复回退和产物页“待回填素材”误提示问题。
- README 已更新到 `v0.1.1`，并补充 `develop_go` / `release` / tag 的发布规则。
- 统一 CLI 能力走标准 MCP provider 接入，并为 JiMeng / Dreamina CLI 保留本地凭据和本地调用边界。

### v0.1.0 - 2026-07-03

- 标准 MCP provider 架构成为 CLI 扩展统一入口。
- JiMeng / Dreamina CLI 迁移到 `mcp/jimeng/server.py`。
- 删除 Go 版即梦直连 MCP server。
- README 已展示 release 更新内容。
- Wiki 已补充版本管理与发布规范。

## 验证要求

合入 release 前至少运行：

```bash
cd local-backend && go test ./...
cd ../cloud-backend && go test ./...
cd ../frontend && npm run build && npm run test:director
cd .. && python3 -m py_compile mcp/jimeng/server.py
cd local-backend && RUN_PYTHON_MCP_INTEGRATION=1 go test ./internal/localmcp -run TestClientListsToolsFromPythonMCPServer -count=1
cd .. && python3 mcp/video_qa/test_server.py && python3 -m py_compile mcp/video_qa/server.py
cd local-backend && RUN_VIDEO_QA_MCP_E2E=1 go test ./internal/localtool -run TestVideoFrameQAExecutorRunsDefaultVideoQAMCPServer -count=1
```

若某项验证因环境原因无法执行，必须在 release 说明或 PR 说明中写明原因和风险。

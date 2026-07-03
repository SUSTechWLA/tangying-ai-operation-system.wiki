# 视频抽帧 QA 与 Shot 级返修

[开发者入口](Developer-Guide) · [Video Creation Workflows](Video-Creation-Workflows) · [返回首页](Home)

本文对应 v0.1.3 的成片视觉 QA 能力。目标不是替代人工审片，而是在自动化视频流水线里提前发现文字遮挡、底部字幕拥挤和画面复杂度风险，并把问题定位到具体 shot，给出可执行的返修建议。

## 流程位置

`visual_qa` 位于本地渲染之后、发布文案和交付包之前：

```mermaid
flowchart LR
  A["脚本 / 分镜 / 提示词"] --> B["预览审核"]
  B --> C["本地渲染 final.mp4"]
  C --> D["VIDEO_FRAME_QA 抽帧"]
  D --> E["视觉 QA 审核门"]
  E --> F["发布文案 / 交付包"]
```

`visual_qa` 由 PlanCompiler 自动插入。用户不需要在提示词里额外要求 QA，只要走动态视频创作链路，render 成功后就会进入抽帧检查。

## 本地产物

`VIDEO_FRAME_QA` 会写入本地项目目录，并通过 `local://projects/...` 返回给云端和前端：

| 产物 | 路径 | 用途 |
|---|---|---|
| JSON 报告 | `local://projects/<projectId>/reports/video_frame_qa/video_frame_qa.json` | 结构化分数、问题、shot 摘要和返修计划 |
| Contact sheet | `local://projects/<projectId>/reports/video_frame_qa/contact_sheet.jpg` | 人工快速浏览所有采样帧 |
| 单帧图片 | `local://projects/<projectId>/reports/video_frame_qa/frames/frame_*.png` | 定位具体问题帧 |

contact sheet 会根据抽帧数量动态选择 tile，例如 8 张抽帧使用 `4x2`，避免固定 `4x4` 产生大块空黑区域。

## 量化输出

全片级输出包括：

| 字段 | 说明 |
|---|---|
| `passed` | 全片是否通过 QA |
| `score` | 全片 0-100 分质量分 |
| `frameCount` | 采样帧数量 |
| `metricSummary` | 左上文字区、底部三分之一区域、全帧复杂度的平均值和最大值 |
| `issues` | 全片问题列表，含阻断和警告 |
| `shotSummaries` | 按 shot 聚合的质量摘要 |
| `repairPlan` | 下一步动作和需要复看或返修的 shot |
| `needsRegeneration` | 是否建议进入返修重生成 |

每个 shot 都会输出：

| 字段 | 说明 |
|---|---|
| `shotId` / `shotTitle` | 对应分镜 |
| `frameCount` | 当前 shot 被采样到的帧数 |
| `sampledTimesSec` | 当前 shot 的采样时间点 |
| `metricSummary` | 左上文字区、底部三分之一区域、全帧复杂度的平均值和最大值 |
| `blockingIssueCount` / `warningIssueCount` | 阻断问题和警告数量 |
| `score` | 当前 shot 的 0-100 分质量分 |
| `passed` | 当前 shot 是否通过 |
| `needsRegeneration` | 是否建议重生成该 shot |
| `conclusion` | 给审核者看的明确结论 |
| `recommendations` | 可执行修复建议 |
| `representativeIssues` | 代表性问题，便于定位画面风险 |

## 返修计划

顶层 `repairPlan.nextAction` 只有三类结论：

| nextAction | 含义 |
|---|---|
| `approve` | 所有 shot 通过，可以继续发布。 |
| `manual_review` | 没有阻断问题，但有 shot 存在警告，需要人工复看。 |
| `regenerate_shots` | 存在阻断问题，应先重生成指定 shot。 |

`repairPlan` 还会给出：

- `regenerateShotIds`：建议返修重生成的 shot。
- `manualReviewShotIds`：建议人工复看的 shot。
- `passedShotCount` / `warningShotCount` / `blockingShotCount`。
- `conclusion`：全片结论。
- `globalRecommendations`：跨 shot 的整体优化建议。

自动化视频流水线后续可以根据 `repairPlan` 做更细的闭环：只返修失败 shot，而不是重跑整条视频。

## 检查维度

当前 QA 是确定性本地检查，不依赖云端视觉模型：

| 维度 | 目的 | 典型问题 |
|---|---|---|
| 左上文字安全区 | 防止品牌、镜头编号、网页原始文字互相挤压 | logo 和标题叠在一起 |
| 底部三分之一区域 | 防止主标题、字幕、原片字幕重复覆盖 | 口播字幕压住按钮或页面文字 |
| 全帧复杂度 | 发现过度复杂的伪 UI、背景、密集文字 | 短视频用户一眼看不清主体 |

阻断问题会让 `passed=false`，并阻断发布文案节点。警告问题允许进入人工复看，但不应该直接忽略。

## 人工审查建议

QA 审核门中优先看三件事：

1. 首帧是否一眼能看懂项目卖点。
2. 每个 shot 的主标题是否和背景、字幕分离。
3. contact sheet 中是否存在转场期间的文字重影、过暗或过乱画面。

如果发现问题，优先回到脚本、分镜或模板层压缩文字，而不是只调低 QA 阈值。

## v0.1.3 验证记录

已用系统完整生成一条 30 秒、16:9 的“视频 Agent”开源上线宣传视频：

| 项 | 值 |
|---|---|
| project | `vp-f894df0c` |
| run | `agent_run_d3bcf6fb-46d7-46d6-bd0d-7e1821fc61d7` |
| task | `20260703200752-f8f8f8f8` |
| output | `final.mp4` |
| duration | `30.000000` 秒 |
| QA | `passed=true`，`score=100`，`shotCount=6`，`frameCount=8` |
| repair | `repairPlan.nextAction=approve` |

这条链路覆盖了脚本审核、提示词审核、预览审核、渲染前审核、成片抽帧 QA 审核和发布文案审核。

## 代码入口

| 路径 | 作用 |
|---|---|
| `cloud-backend/internal/core/agentruntime/plan_compiler.go` | 在 render 后注入 `visual_qa`，声明 `shotSummaries`、`repairPlan` 等输出。 |
| `cloud-backend/internal/core/worker/tool/builtin/video_creation_external_tools.go` | 声明 `VIDEO_FRAME_QA` 工具 manifest 和执行参数。 |
| `local-backend/internal/localtool/video_frame_qa.go` | 本地抽帧、指标计算、shot 聚合和 repair plan 生成。 |
| `local-backend/internal/localtool/video_frame_qa_test.go` | 本地 QA 逻辑测试。 |
| `docs/video-frame-qa.md` | 仓库内 wiki 源文档。 |

## 验证命令

```bash
cd cloud-backend
go test ./internal/core/agentruntime ./internal/core/worker/tool/builtin -count=1

cd ../local-backend
go test ./internal/localtool -count=1

cd ../frontend
npm run test:director
npm run build
```

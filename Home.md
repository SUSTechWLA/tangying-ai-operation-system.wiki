# 躺营 AI 视频创作助手

**语言 / Language:** 中文 | [English](English)

> 一个云端编排、本地执行的 AI 视频创作助手，面向需要完整生产流程而不只是“一句话生成视频”的创作者。

躺营 AI 视频创作助手（Tangying AI Video Creation Assistant，内部简称 Tangying AIOS）是一个面向视频创作者的 AI 视频创作工具。它把“一句话视频需求”拆成可审核、可回填、可追踪、可导出的视频项目：云端负责 Agent 编排和创作计划，本地客户端负责素材、文件、渲染和最终交付。

当前 release 版本为 [v0.2.0](https://github.com/SUSTechWLA/tangying-ai-operation-system/releases/tag/v0.2.0)，定位为 Creator Studio、持久化 Shot 审核、分层视频生产和默认 3D 树懒 A-roll 的 closed beta 桌面发布版。当前可用性、真实创作者内测门槛和 fallback 判断见 [Release Status](Release-Status)；安装和排障见 [Closed Beta Runbook](Closed-Beta-Runbook)；完整版本历史见 [CHANGELOG](https://github.com/SUSTechWLA/tangying-ai-operation-system/blob/release/CHANGELOG.md)。

v0.2.0 将六步 Creator Studio、semantic shot split、candidate QA、repair loop、accepted-shot assembly、全局音频/字幕、final QA、provenance 和 diagnostics 固化为统一发布基线。Shot 生产按 AIGC、HyperFrames 和 FFmpeg 分层；默认口播资产固化为唯一 Blender 树懒母版、共享暖色演播室、运行时 GLB、统一资产清单和参考声音。macOS Apple Silicon 与 Intel 安装包都使用英文文件名并由 GitHub Release 发布。真实 AIGC 创作者试用前，仍必须在已启动 local agent、HyperFrames、真实 AIGC MCP provider 和模型 provider 的环境中运行 readiness gate 并得到 `GO`。

![躺营登录入口](assets/auth-screen.png)

*真实浏览器截图：用户登录后项目和运行记录按账号隔离，本机模型 API Key 仍只保存在桌面端。*

![躺营 AI 视频创作助手产品总览](assets/product-overview.png)

*真实浏览器截图：创作台展示云端编排状态、本地执行状态、多阶段角色和已持久化的内测项目。*

---

## 为什么关注这个项目

很多 AI 视频工具停留在“输入提示词，然后等待结果”。躺营 AI 视频创作助手更关注提示词之外的生产流程：

- **可人工审核的阶段**：方案、脚本、分镜、预览、渲染和打包都可以在进入下游前检查。
- **两类视频创作能力**：口播 / 知识类短视频，以及影视化 AIGC shot 视频。
- **云端 + 本地边界清晰**：云端负责任务编排，本地保留文件、产物、渲染和诊断能力。
- **支持外部模型交付**：用户可以复制提示词和参考信息到第三方模型网站，再把生成结果回传到项目。
- **即梦 MCP 可选自动化**：安装并登录 Dreamina CLI 后，用户可以开启本地 JiMeng MCP，让编排层调用用户自己的即梦能力生成素材。
- **本地 IP 数字人口播**：波波、阿斯特等品牌 IP 可以通过本地口播音频、字幕、背景和角色资产生成 A-roll，不依赖 AIGC 视频生成。
- **默认 3D 树懒 A-roll**：发布树固定使用一份角色 Blender 母版和一份无外部贴图、无 demo 音轨的暖色演播室，全部资产路径使用英文命名。详情见 [Default IP A-roll Assets](Default-IP-Aroll-Assets)。
- **Shot 级视频 QA**：成片渲染后通过标准 Video QA MCP 自动抽帧，每个 shot 输出量化指标、风险结论和返修建议，降低文字重叠、字幕遮挡和画面混乱风险。
- **产物可追踪**：每个输出都绑定项目、shot、阶段和审核状态。
- **产物可感知**：shot 页面直接展示图片、视频、字幕时间轴和提示词，隐藏 raw `local://` 路径、已登记、预览已就绪等非创作信息。

如果你关注 AI 原生创作者工具、本地优先媒体工作流、HyperFrames 视频渲染或人工参与的内容自动化，这个项目值得跟进。

---

## 能创作什么

### 1. 口播 / 知识类视频

适合评论、科普、观点表达和平台短视频：

- 主题与观点澄清
- 中文口播稿生成
- 视觉节奏和卡片式画面规划
- HyperFrames 项目生成
- 本地 IP 数字人 A-roll，可选择波波 / 阿斯特承接口播
- 本地预览和 MP4 渲染
- 标题、简介、标签和发布素材打包

适用场景：知识类视频、观点视频、创作者解说、平台发布草稿。

### 1.1 本地 IP 数字人口播

适合不想真人出镜、但又希望口播层更有互动感的创作者：

- 使用已有 IP 多视角图、参考图、透明 cutout 或分层资产
- 根据口播音频生成本地口型时间轴
- 自动生成眨眼、呼吸、句尾点头、关键词手势、左右手展示、脚步弹跳和重心变化
- 输出 `avatar_layer.webm`、`final.mp4`、`avatar_scene.json`、`narration_prosody_plan.json` 和 `render_report.json`
- 与 HyperFrames 的字幕、卡片、图表和 FFmpeg 合成流程衔接

当前内置 `bobo` 和 `aster` 两个角色。波波偏年轻、生动、活泼；阿斯特偏沉稳、严谨、逻辑性强。详细资产协议和验证命令见 [Local IP Talking Avatar Render](Local-IP-Talking-Avatar-Render)。

### 2. 影视化 / AIGC Shot 视频

适合故事驱动或按镜头拆解的 AIGC 视频生产：

- brief 和脚本开发
- 角色、场景和道具规划
- shot 拆解和时间窗口规划
- 关键帧提示词和视频提示词
- `aigcPlan`、`hyperframesPlan` 和 `ffmpegFusionPlan` 分层素材包
- 按 1-6 步线性展示的 shot 工作台，支持图片放大、视频放大播放、字幕时间轴和步骤内上传回填
- 参考资产包
- 外部图像 / 视频生成请求交付
- 用户上传的 shot 结果回填到项目

适用场景：风格化短片、影视概念片、逐镜头 AI 视频实验。

### 3. JiMeng / Dreamina MCP 素材生成

适合希望把即梦图片 / 视频生成接入自动化流程，但又不希望把即梦账号凭据交给云端的用户：

- 客户端提供显式授权的一键安装 / 更新 Dreamina CLI 入口
- 本地注册 JiMeng MCP provider，默认使用 `mcp/jimeng/server.py` stdio MCP server
- 支持即梦登录码获取和登录完成检查
- 编排层通过 `mcp_generation_runner` 下发 providerId / toolName / payload，由本地 Agent 调用标准 MCP provider
- 视频生成调用优先使用 AIGC 层提示词（`aigcPrompt` / `aigcVideoPrompt` / `aigcPlan.prompt`），不会把 HyperFrames 字幕/文字层提示词误投给 Dreamina/JiMeng 视频模型
- 已暴露 `jimeng.generate_image`、`jimeng.generate_video`、`jimeng.query_result`、`jimeng.list_task` 等 MCP 工具
- Dreamina OAuth、积分、任务历史和日志留在用户本机

如果用户不启用 JiMeng MCP，影视化流程仍会展示完整生成包：Prompt、Negative Prompt、参数、参考图、锁定要求和上传位置都可以直接复制。

![外部模型交付工作台](assets/external-handoff.png)

*真实浏览器截图：每个 shot 都有可复制提示词、参考图 / 故事板槽位、上传动作和已登记的外部生成结果。*

---

## 系统如何工作

```mermaid
flowchart LR
  User["创作者 / 运营者"] --> Frontend["React + Electron 客户端"]
  Frontend --> Cloud["Cloud Backend<br/>动态 Agent Runtime"]
  Cloud --> Planner["Planner / Plan Guard / Compiler"]
  Planner --> Reviews["审核门<br/>通过 / 驳回 / 编辑 / 重生成"]
  Reviews --> LocalRunner["Local Agent + Runner"]
  LocalRunner --> Tools["HyperFrames / FFmpeg / 产物工具"]
  LocalRunner --> JiMeng["JiMeng MCP<br/>用户本机即梦 CLI"]
  JiMeng --> Artifacts
  Tools --> Artifacts["项目产物<br/>预览 / 视频 / 交付包"]
  Artifacts --> Frontend
  Reviews --> External["外部模型网站<br/>可选提示词交付"]
  External --> Upload["用户上传生成媒体"]
  Upload --> Artifacts
```

系统刻意把编排和执行分开：

- `cloud-backend/` 负责 API 集成、动态 Agent 计划、编排、持久化和云端诊断。
- `local-backend/` 负责本地文件、产物读写、runner 能力注册、本地工具、MCP provider 和桌面执行。
- `frontend/` 负责创作者工作台：项目启动、审核门、shot 资产、产物预览、上传、导出和即梦安装向导。
- `hyperframes-render-service/` 提供可选的本地渲染支持。

---

## 创作者流程

```mermaid
sequenceDiagram
  participant U as 用户
  participant C as 客户端
  participant O as 云端编排器
  participant L as 本地 Runner
  participant E as 外部模型网站

  U->>C: 输入视频主题和时长
  C->>O: 启动视频项目
  O->>O: 规划阶段并编译 DAG
  O->>C: 返回可审核产物
  U->>C: 通过、编辑、驳回或重生成
  alt 本地渲染路径
    O->>L: 下发本地渲染 / 工具任务
    L->>C: 返回本地产物和预览
  else 外部生成路径
    C->>U: 复制提示词、负向词和参考信息
    U->>E: 在外部网站生成图片 / 视频
    U->>C: 上传结果到对应 shot
  end
  C->>O: 登记最终产物
  U->>C: 预览并导出交付包
```

目标不是替代用户做创作决策，而是让每个决策可见、可审、可恢复。

![审核门工作台](assets/review-export.png)

*真实浏览器截图：审核门展示阶段状态、审核历史、审核重点和下游影响，确认后下一个角色才继续。*

---

## 核心概念

| 概念 | 含义 |
| --- | --- |
| **动态 Agent Runtime** | 把视频需求转成带工具、审核门和产物的阶段化执行计划。 |
| **审核门** | 下游生成或渲染继续前的人类确认点。 |
| **Local Runner** | 桌面端执行器，注册能力并运行本地媒体工具。 |
| **产物** | 脚本、提示词包、预览图、视频片段、渲染报告、交付包等项目输出。 |
| **外部生成请求** | 给第三方模型网站使用的可复制提示词和参考信息包。 |
| **JiMeng MCP** | 对接用户本机 Dreamina CLI 的本地 MCP 服务，供编排层生成 AIGC 图片或视频素材。 |
| **Local IP Talking Avatar** | 使用已有 IP 资产、口播音频、字幕和背景，在本机确定性渲染卡通数字人口播 A-roll。 |
| **Shot 级视觉 QA** | 对最终视频抽帧并按 shot 聚合指标，输出 `SHOT_QA_REPORT` 和 `SHOT_REPAIR_PLAN` 指导通过、复看或返修重生成。 |
| **HyperFrames** | 用于结构化视频场景和视觉包装的本地合成 / 渲染路径。 |

---

## 用户端边界

真实用户拿到客户端时，系统遵循这几个边界：

- 基础模型 API Key 由用户在本机设置，只保存在本地 agent 配置中，不上传云端。
- 即梦 CLI 需要用户显式点击确认安装或更新，系统不会静默安装外部工具。
- 即梦登录通过 Dreamina CLI 的 OAuth / headless 登录完成，云端不保存即梦凭据。
- 大媒体文件优先保留在用户本机，云端记录 `local://projects/...` 引用和依赖关系。
- 当模型、即梦或本地工具不可用时，页面会给出预检状态、生成包复制和手动上传兜底。

---

## 与普通 AI 视频工具的区别

### 工作流优先

躺营 AI 视频创作助手把视频当成包含阶段、资产、依赖和审批的项目，而不是一次模型响应。

### 适配真实创作者约束

很多用户不想在产品里配置模型 API Key。因此系统支持外部提示词交付：复制精确提示词和参考列表，到浏览器中生成，再把结果上传回对应 shot。

### 本地执行留在本地

渲染、本地产物、大媒体文件、日志和诊断由桌面 / 本地端处理，更适合大文件媒体工作流和内测排障。

### 为迭代而设计

脚本驳回、预览异常、shot 结果缺失或下游产物过期，都应该可见且可恢复。这是产品方向。

---

## 当前 release 状态

v0.2.0 当前摘要：

- Release 分支已作为六步 Creator Studio、持久化 Shot 审核、fail-closed 交付和桌面端 local runner 的 closed beta 基线发布。
- GitHub 最新 Release 已更新为 [v0.2.0](https://github.com/SUSTechWLA/tangying-ai-operation-system/releases/tag/v0.2.0)，提供 Apple Silicon arm64 与 Intel x64 两个 macOS DMG。
- 默认 A-roll 固化为唯一 3D 树懒角色母版与共享暖色演播室；重复角色、旧预览、外部演播室贴图和低质量生成视频不进入 release。
- Closed beta 视频流水线已具备 semantic shot split、candidate QA、repair loop、accepted candidate gate、FFmpeg final assembly、global audio/subtitle、final QA、diagnostics 和 provenance。
- Shot 产物页已按 AIGC 视频层、HyperFrames 文字/图形层、FFmpeg 融合层展示提示词、依赖和上传入口，支持用户编辑提示词和参考图并通过后锁定。
- Shot 产物页已刷新为线性 1-6 步创作者工作台，自动区分口播/知识类和影视/AIGC shot 视频，并直接展示可读、可看、可放大的图片/视频/字幕产物。
- 本地 IP A-roll 路径可从规范树懒母版输出 1080p CFR 30fps 视频、口型与动作计划、绑定/渲染报告和媒体 QA 证据，不依赖 AIGC 视频调用。
- JiMeng/Dreamina 视频调用已对齐 AIGC 层提示词，避免将 HyperFrames 文字层或完整工程说明发送给视频模型。
- 已安装桌面端修复 local runner 登录态切换问题；本地 agent 可以释放 `18080` 并重启为带用户会话的 runner。
- 即梦 CLI / MCP 登录配置已放到设置页，与文生图片、文生视频 Provider 同类管理；项目页只负责说明和跳转。
- 项目页启动体检默认自动运行，只展示需要处理的问题；具体本地工具命令留在设置、追踪和诊断信息中。
- 真实创作者内测必须先运行 `BETA_READINESS_REQUIRE_AIGC=1 bash scripts/beta-readiness-check.sh` 并得到 `GO`。
- `CONDITIONAL` 只代表 fallback 预览和工程链路可验证，不代表真实 AIGC 高质量成片已就绪。
- 完整版本历史不再维护在 Wiki 首页，统一查看仓库 [CHANGELOG](https://github.com/SUSTechWLA/tangying-ai-operation-system/blob/release/CHANGELOG.md)。

适合的内测用户：

- 测试 AI 辅助视频生产的个人创作者
- 想沉淀可复用短视频流程的内容团队
- 探索云端 / 本地 Agent 编排的开发者
- 研究 human-in-the-loop 媒体生成的人

---

## 仓库结构

```text
frontend/                       React + Electron 创作者工作台
local-backend/                  本地 agent、runner、产物和桌面工具
cloud-backend/                  AIOS core 后端、编排和 Agent Runtime
cloud-backend/skills/           视频创作技能和阶段说明
cloud-backend/configs/          Runtime pipeline 配置
mcp/                            标准 MCP 服务目录，统一承载 CLI 能力接入
skill-capabilities/             能力级 director 和工具包定义
hyperframes-render-service/     可选本地渲染支持
```

---

## 开发者快速入口

如果你要接手开发，建议从 [开发者快速上手](Developer-Guide) 开始，然后按模块阅读：

| 模块 | 说明 |
| --- | --- |
| [Release Status](Release-Status) | 当前版本是否可内测、readiness gate、真实 AIGC 与 fallback 判断。 |
| [Closed Beta Runbook](Closed-Beta-Runbook) | 受控内测启动、自检、诊断包、readiness gate 和 fallback/真实 AIGC 判断。 |
| [Frontend Desktop](Frontend-Desktop) | React + Electron 导演台、审核、产物、即梦设置和前端 API client。 |
| [Cloud Backend Agent Runtime](Cloud-Backend-Agent-Runtime) | 云端 API、Agent Runtime、PlanCompiler、审核门和 local runner 调度。 |
| [Local Backend Runner MCP](Local-Backend-Runner-MCP) | 本地 agent、runner loop、本地工具、artifact 文件和 MCP provider。 |
| [Video Creation Workflows](Video-Creation-Workflows) | 口播/知识类与影视/AIGC shot 两条视频创作链路。 |
| [Local IP Talking Avatar Render](Local-IP-Talking-Avatar-Render) | 本地 IP 数字人口播工具、角色资产协议、口型/动作时间轴和验证命令。 |
| [工具边界](Tool-Boundary) | Agent Core、Cloud Native Tool、Local Native Tool、MCP Provider Tool、HTTP / Queue / Legacy 边界。 |
| [Fresh Knowledge Policy](Fresh-Knowledge-Policy) | 新闻搜索 / fresh knowledge 的正负向触发、Retriever 过滤和 Guard 拦截策略。 |
| [Local Native Tool vs MCP Provider](Local-Tool-vs-MCP-Provider) | 本地原生工具与标准 MCP Provider 的边界，以及新增 CLI / AIGC provider 的接入方式。 |
| [MCP Provider Integration](MCP-Provider-Integration) | 标准 MCP provider 配置、preflight、AIGC 生成结果和 provenance 规则。 |
| [JiMeng MCP Integration](JiMeng-MCP-Integration) | `mcp/jimeng/server.py`、Dreamina CLI adapter、标准 MCP provider 调用链。 |
| [Data Artifacts Review Gates](Data-Artifacts-Review-Gates) | VideoProject、Artifact、Review、Trace 和外部生成结果状态流。 |
| [版本管理与发布规范](Version-Management) | develop_go / release / tag / README 更新规则。 |

---

## 快速开始

本地开发命令见仓库 README：

- Cloud backend: `scripts/start-cloud-backend.sh`
- Local backend: `scripts/start-local-backend.sh`
- Frontend desktop client: `scripts/start-frontend.sh`
- Desktop build: `scripts/build-local-desktop.sh`

项目 README：[Tangying AI Video Creation Assistant](https://github.com/SUSTechWLA/tangying-ai-operation-system#readme)

核心项目介绍：

- [中文项目介绍](https://github.com/SUSTechWLA/tangying-ai-operation-system/blob/develop_go/docs/PROJECT_INTRODUCTION.md)
- [English project introduction](https://github.com/SUSTechWLA/tangying-ai-operation-system/blob/develop_go/docs/PROJECT_INTRODUCTION_EN.md)

---

## 路线图

近期方向：

- 降低非技术创作者的内测上手成本
- 增强外部生成交付包
- 丰富 shot 级资产预览和校验
- 提升本地 IP 数字人 A-roll 的动作自然度和 Live2D 接入能力
- 更好的素材库复用和影视镜头学习
- 批量项目工作流
- 导出后的发布数据和反馈闭环

长期方向：

- 创作者专属工作流模板
- 更多本地媒体工具
- 更深的模型提供商抽象
- 协作审核流程
- 内容团队生产指标

---

## 参与项目

如果这个方向对你有价值：

- star 仓库，关注进展
- 通过 issue 提交内测痛点或工作流想法
- watch 项目，跟进 AI 视频运营、本地优先媒体工具和 human-in-the-loop 内容生成

仓库：[SUSTechWLA/tangying-ai-operation-system](https://github.com/SUSTechWLA/tangying-ai-operation-system)

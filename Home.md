# 躺营 AI Operation System

**语言 / Language:** 中文 | [English](English)

> 一个云端编排、本地执行的 AI 视频创作系统，面向需要完整生产流程而不只是“一句话生成视频”的创作者。

Tangying AI Operation System（躺营 AIOS）是一个面向视频创作者的 AI 创作操作系统。它把“一句话视频需求”拆成可审核、可回填、可追踪、可导出的视频项目：云端负责 Agent 编排和创作计划，本地客户端负责素材、文件、渲染和最终交付。

当前项目处于 v1.0 内测阶段，适合创作者、内容团队和开发者验证可控的视频生产流程。

![躺营 AIOS 产品总览](assets/product-overview.png)

*真实浏览器截图：创作台展示云端编排状态、本地执行状态、多阶段角色和已持久化的内测项目。*

---

## 为什么关注这个项目

很多 AI 视频工具停留在“输入提示词，然后等待结果”。躺营 AIOS 更关注提示词之外的生产流程：

- **可人工审核的阶段**：方案、脚本、分镜、预览、渲染和打包都可以在进入下游前检查。
- **两类视频创作能力**：口播 / 知识类短视频，以及影视化 AIGC shot 视频。
- **云端 + 本地边界清晰**：云端负责任务编排，本地保留文件、产物、渲染和诊断能力。
- **支持外部模型交付**：用户可以复制提示词和参考信息到第三方模型网站，再把生成结果回传到项目。
- **产物可追踪**：每个输出都绑定项目、shot、阶段和审核状态。

如果你关注 AI 原生创作者工具、本地优先媒体工作流、HyperFrames 视频渲染或人工参与的内容自动化，这个项目值得跟进。

---

## 能创作什么

### 1. 口播 / 知识类视频

适合评论、科普、观点表达和平台短视频：

- 主题与观点澄清
- 中文口播稿生成
- 视觉节奏和卡片式画面规划
- HyperFrames 项目生成
- 本地预览和 MP4 渲染
- 标题、简介、标签和发布素材打包

适用场景：知识类视频、观点视频、创作者解说、平台发布草稿。

### 2. 影视化 / AIGC Shot 视频

适合故事驱动或按镜头拆解的 AIGC 视频生产：

- brief 和脚本开发
- 角色、场景和道具规划
- shot 拆解和时间窗口规划
- 关键帧提示词和视频提示词
- 参考资产包
- 外部图像 / 视频生成请求交付
- 用户上传的 shot 结果回填到项目

适用场景：风格化短片、影视概念片、逐镜头 AI 视频实验。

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
  Tools --> Artifacts["项目产物<br/>预览 / 视频 / 交付包"]
  Artifacts --> Frontend
  Reviews --> External["外部模型网站<br/>可选提示词交付"]
  External --> Upload["用户上传生成媒体"]
  Upload --> Artifacts
```

系统刻意把编排和执行分开：

- `cloud-backend/` 负责 API 集成、动态 Agent 计划、编排、持久化和云端诊断。
- `local-backend/` 负责本地文件、产物读写、runner 能力注册、本地工具和桌面执行。
- `frontend/` 负责创作者工作台：项目启动、审核门、shot 资产、产物预览、上传和导出。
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
| **HyperFrames** | 用于结构化视频场景和视觉包装的本地合成 / 渲染路径。 |

---

## 与普通 AI 视频工具的区别

### 工作流优先

躺营 AIOS 把视频当成包含阶段、资产、依赖和审批的项目，而不是一次模型响应。

### 适配真实创作者约束

很多用户不想在产品里配置模型 API Key。因此系统支持外部提示词交付：复制精确提示词和参考列表，到浏览器中生成，再把结果上传回对应 shot。

### 本地执行留在本地

渲染、本地产物、大媒体文件、日志和诊断由桌面 / 本地端处理，更适合大文件媒体工作流和内测排障。

### 为迭代而设计

脚本驳回、预览异常、shot 结果缺失或下游产物过期，都应该可见且可恢复。这是产品方向。

---

## 当前内测状态

v1.0 内测重点：

- 图文 / 口播类视频工作流
- 影视化 AIGC shot 视频工作流
- 视频 profile 云端预检
- local runner 能力注册
- HyperFrames 预览和渲染交付
- 项目产物、审核门和最终导出
- 外部生成包复制与上传登记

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
skill-capabilities/             能力级 director 和工具包定义
hyperframes-render-service/     可选本地渲染支持
```

---

## 快速开始

本地开发命令见仓库 README：

- Cloud backend: `scripts/start-cloud-backend.sh`
- Local backend: `scripts/start-local-backend.sh`
- Frontend desktop client: `scripts/start-frontend.sh`
- Desktop build: `scripts/build-local-desktop.sh`

项目 README：[Tangying AI Operation System](https://github.com/SUSTechWLA/tangying-ai-operation-system#readme)

---

## 路线图

近期方向：

- 降低非技术创作者的内测上手成本
- 增强外部生成交付包
- 丰富 shot 级资产预览和校验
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

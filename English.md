# Tangying AI Video Creation Assistant

**Language / 语言:** [中文](Home) | English

> A cloud-orchestrated, locally executed AI video creation assistant for creators who need more than a one-shot "generate video" prompt.

Tangying AI Video Creation Assistant is an AI video creation tool for creators. It turns a one-line video idea into a reviewable, refillable, traceable, and exportable video project: the cloud handles agent orchestration and creative planning, while the local client handles assets, files, rendering, and final delivery. The internal shorthand Tangying AIOS is kept for technical naming compatibility.

The current release is [v0.2.0](https://github.com/SUSTechWLA/tangying-ai-operation-system/releases/tag/v0.2.0), a closed-beta desktop release for Creator Studio, durable Shot review, layered video production, and the canonical 3D sloth A-roll. Current launch criteria live in [Release Status](Release-Status), setup and troubleshooting live in [Closed Beta Runbook](Closed-Beta-Runbook), and detailed release history lives in the repository [CHANGELOG](https://github.com/SUSTechWLA/tangying-ai-operation-system/blob/release/CHANGELOG.md).

v0.2.0 consolidates the six-step Creator Studio, semantic shot split, candidate QA, scoped repair loops, accepted-shot assembly, global audio/subtitle handling, final QA, diagnostics, and provenance into one release baseline. Shot production is separated into AIGC, HyperFrames, and FFmpeg layers. The default narration asset is one canonical Blender sloth master, one shared warm studio, one runtime GLB, one asset manifest, and one reference voice. Apple Silicon and Intel macOS installers use English filenames and are published through GitHub Releases. Real AIGC creator trials still require a readiness `GO` in the target provider environment.

![Tangying sign-in screen](assets/auth-screen.png)

*Real browser screenshot: user projects and run history are isolated by account; model API keys remain stored on the desktop/local side.*

![Tangying AI Video Creation Assistant product overview](assets/product-overview.png)

*Real browser screenshot: the creator workspace shows cloud orchestration state, local execution status, staged roles, and a persisted beta project.*

---

## Why Watch This Project

Most AI video tools stop at "send a prompt and wait." Tangying AI Video Creation Assistant focuses on the production workflow around the prompt:

- **Human-reviewable stages**: proposal, script, storyboard, preview, render, and packaging can be checked before moving downstream.
- **Two creation profiles**: short-form talking-head / knowledge videos and cinematic AIGC shot videos.
- **Cloud + local boundary**: cloud services orchestrate the run; local tools keep files, artifacts, renders, and diagnostics on the user machine.
- **External model handoff**: users can copy prompts and reference information to third-party model websites, then upload generated results back into the project.
- **Optional JiMeng MCP automation**: once Dreamina CLI is installed and logged in, users can enable local JiMeng MCP so the orchestration layer can generate AIGC assets through their own Dreamina account.
- **Local IP talking avatars**: Bobo, Aster, and future brand IP characters can generate deterministic A-roll from local character assets, narration audio, subtitles, and backgrounds without AIGC video generation.
- **Canonical 3D sloth A-roll**: the release tree pins one Blender character master and one texture-free, demo-audio-free warm studio under English-only asset paths. See [Default IP A-roll Assets](Default-IP-Aroll-Assets).
- **Shot-level video QA**: rendered videos are sampled through a standard Video QA MCP service, measured, and summarized per shot to catch text overlap, crowded lower-thirds, and visually confusing frames before delivery.
- **Traceable artifacts**: each output is tied to a project, shot, stage, and review state.
- **Readable shot workspace**: shot pages show actual images, videos, subtitle timelines, prompts, and upload slots instead of raw `local://` paths or registration-only status messages.

If you are interested in AI-native creator tooling, local-first media workflows, HyperFrames-style video rendering, or human-in-the-loop content automation, this repository is worth following.

---

## What It Can Create

### 1. Talking-Head / Knowledge Videos

For commentary, educational, or platform-native short videos:

- topic and viewpoint clarification
- Chinese speaking script generation
- visual beat and card-style composition
- HyperFrames project generation
- local IP avatar A-roll with Bobo or Aster for narration-led videos
- local preview and MP4 rendering
- publish package with title, description, tags, and delivery assets

Best fit: knowledge videos, opinion videos, creator explainers, platform publishing drafts.

### 1.1 Local IP Talking Avatar A-roll

For creators who do not want to appear on camera but still need a more expressive narration layer:

- use existing multi-view IP references, transparent cutouts, or layered character assets
- generate a local lip-sync timeline from narration audio
- add automatic blinking, breathing, sentence-end nods, keyword gestures, left/right arm presentation, foot bounce, and body weight shift
- output `avatar_layer.webm`, `final.mp4`, `avatar_scene.json`, `narration_prosody_plan.json`, and `render_report.json`
- compose cleanly with HyperFrames subtitles, cards, charts, and FFmpeg backgrounds

The current built-in characters are `bobo` and `aster`. Bobo is younger, livelier, and more playful; Aster is calmer, more rigorous, and more logic-driven. See [Local IP Talking Avatar Render](Local-IP-Talking-Avatar-Render) for the asset protocol and validation commands.

### 2. Cinematic / AIGC Shot Videos

For story-driven or shot-based AIGC production:

- brief and script development
- character, scene, and prop planning
- shot breakdown and time-window planning
- keyframe prompts and video prompts
- layered `aigcPlan`, `hyperframesPlan`, and `ffmpegFusionPlan` material packages
- linear shot workspace with image enlargement, large video playback, subtitle timelines, and step-local upload/backfill actions
- reference asset packages
- external image/video generation request handoff
- uploaded shot results linked back into the project

Best fit: stylized short films, cinematic concept videos, shot-by-shot AI video experiments.

### 3. JiMeng / Dreamina MCP Asset Generation

For users who want Dreamina image/video generation inside an automated workflow without handing Dreamina credentials to the cloud:

- the desktop client provides an explicit opt-in install/update flow for Dreamina CLI
- the local agent registers a JiMeng MCP provider backed by `mcp/jimeng/server.py`
- the UI can request a Dreamina login code and check login completion
- the orchestration layer dispatches `mcp_generation_runner` jobs through the local runner
- video generation dispatch uses the AIGC layer prompt (`aigcPrompt`, `aigcVideoPrompt`, or `aigcPlan.prompt`) before falling back to legacy prompt fields
- MCP tools include `jimeng.generate_image`, `jimeng.generate_video`, `jimeng.query_result`, and `jimeng.list_task`
- Dreamina OAuth state, credits, task history, and logs stay on the user's machine

If JiMeng MCP is not enabled, cinematic workflows still present a complete generation package: prompt, negative prompt, parameters, references, lock constraints, and the exact upload slot.

![External generation handoff workspace](assets/external-handoff.png)

*Real browser screenshot: each shot exposes copyable prompts, reference/storyboard slots, upload actions, and registered external generation results.*

---

## How The System Works

```mermaid
flowchart LR
  User["Creator / Operator"] --> Frontend["React + Electron Client"]
  Frontend --> Cloud["Cloud Backend<br/>Dynamic Agent Runtime"]
  Cloud --> Planner["Planner / Plan Guard / Compiler"]
  Planner --> Reviews["Review Gates<br/>approve / reject / edit / regenerate"]
  Reviews --> LocalRunner["Local Agent + Runner"]
  LocalRunner --> Tools["HyperFrames / FFmpeg / Artifact Tools"]
  LocalRunner --> JiMeng["JiMeng MCP<br/>User-side Dreamina CLI"]
  JiMeng --> Artifacts
  Tools --> Artifacts["Project Artifacts<br/>preview / video / package"]
  Artifacts --> Frontend
  Reviews --> External["External Model Websites<br/>optional prompt handoff"]
  External --> Upload["User Uploads Generated Media"]
  Upload --> Artifacts
```

The architecture intentionally separates orchestration from execution:

- `cloud-backend/` owns API integration, dynamic agent planning, orchestration, persistence, and cloud-side diagnostics.
- `local-backend/` owns local files, artifact upload/readback, runner capability registration, local tools, MCP providers, and desktop execution.
- `frontend/` owns the creator workspace: project start, review gates, shot assets, artifact preview, upload, export, and JiMeng setup.
- `hyperframes-render-service/` provides optional local render support.

---

## Creator Workflow

```mermaid
sequenceDiagram
  participant U as User
  participant C as Client
  participant O as Cloud Orchestrator
  participant L as Local Runner
  participant E as External Model Website

  U->>C: Enter video idea and duration
  C->>O: Start video project
  O->>O: Plan stages and compile DAG
  O->>C: Return reviewable artifacts
  U->>C: Approve, edit, reject, or regenerate
  alt local rendering path
    O->>L: Dispatch local render/tool jobs
    L->>C: Return local artifacts and preview
  else external generation path
    C->>U: Copy prompt + negative prompt + references
    U->>E: Generate image/video externally
    U->>C: Upload result to the shot slot
  end
  C->>O: Register final artifacts
  U->>C: Preview and export package
```

The goal is not to remove creative decisions from the user. The goal is to make each decision visible, reviewable, and easy to recover from.

![Review gate workspace](assets/review-export.png)

*Real browser screenshot: review gates show stage state, approval history, review focus, and downstream impact before the next role continues.*

---

## Key Concepts

| Concept | Meaning |
| --- | --- |
| **Dynamic Agent Runtime** | Turns a video request into a staged execution plan with tools, gates, and artifacts. |
| **Review Gate** | A human approval point before downstream generation or rendering continues. |
| **Local Runner** | Desktop-side executor that registers capabilities and runs local media tools. |
| **Artifact** | A project output such as a script, prompt package, preview image, video clip, render report, or final package. |
| **External Generation Request** | A copyable prompt/reference package for users who generate images or videos on third-party model websites. |
| **JiMeng MCP** | A local MCP service wrapping the user's Dreamina CLI so orchestration can request AIGC image/video assets. |
| **Local IP Talking Avatar** | A deterministic local A-roll renderer that uses existing IP assets, narration audio, subtitles, and backgrounds to create cartoon talking-avatar videos. |
| **Shot-Level Visual QA** | A rendered-video QA step that aggregates sampled frames by shot and emits `SHOT_QA_REPORT` plus `SHOT_REPAIR_PLAN` for approval, review, or regeneration. |
| **HyperFrames** | The local composition/render path for structured video scenes and visual packaging. |

---

## User-Side Boundaries

For real users, the system keeps these boundaries explicit:

- Base model API keys are configured by the user and stored in local agent settings, not uploaded to the cloud.
- Dreamina CLI installation or update requires explicit user confirmation; the app does not silently install external tools.
- Dreamina login uses the CLI OAuth/headless flow. The cloud does not store Dreamina credentials.
- Large media files primarily stay on the user's machine; the cloud stores `local://projects/...` references and dependency metadata.
- When a model provider, JiMeng, or local tool is unavailable, the UI presents preflight status, copyable task packages, and manual upload fallback.

---

## What Makes It Different

### It is workflow-first

Tangying AI Video Creation Assistant treats a video as a project with stages, assets, dependencies, and approvals, not a single response from a model.

### It supports real creator constraints

Users may not want to configure model API keys. The system therefore supports external prompt handoff: copy the exact prompt and reference list, generate in the browser, then upload results back to the correct shot.

### It keeps local execution local

Rendering, local artifacts, large media files, logs, and diagnostics are handled by the desktop/local side. This makes the system friendlier for large media workflows and easier to reason about during beta testing.

### It is built for iteration

A rejected script, broken preview, missing shot result, or stale downstream artifact should be visible and recoverable. That is the product direction.

---

## Current Release Status

v0.2.0 summary:

- The release branch is now the closed-beta baseline for the six-step Creator Studio, durable Shot review, fail-closed delivery, and the packaged desktop local runner.
- The latest GitHub Release is [v0.2.0](https://github.com/SUSTechWLA/tangying-ai-operation-system/releases/tag/v0.2.0), with separate macOS DMGs for Apple Silicon arm64 and Intel x64.
- The default A-roll is one canonical 3D sloth master and one shared warm studio; duplicate characters, obsolete previews, external studio textures, and low-quality generated video assets are excluded from release.
- The video pipeline now has semantic shot splitting, 3-15 second duration gates, candidate-level shot QA, scoped repair loops, accepted-candidate final assembly gates, FFmpeg final assembly, global audio/subtitle handling, final QA, diagnostics, and provenance.
- Shot asset pages now show AIGC video layer, HyperFrames text/graphics layer, and FFmpeg fusion plan with editable prompts, reference dependencies, upload slots, and approval locks.
- Shot pages now auto-select the voice/knowledge or cinematic/AIGC flow, then present each shot as a top-to-bottom 1-6 workflow with direct image/video/subtitle previews and reduced storage-status noise.
- The local IP A-roll path can render 1080p CFR 30fps output, viseme and motion plans, rig/render reports, and media QA evidence from the canonical sloth master without AIGC video calls.
- JiMeng/Dreamina video generation now receives the AIGC layer prompt rather than HyperFrames overlay text or full engineering descriptions.
- The installed desktop app now handles local runner session handoff cleanly, releasing `18080` and restarting the bundled runner with the logged-in user session.
- JiMeng CLI / MCP login setup now lives in Settings with text-to-image and text-to-video provider configuration; project pages only explain and link to Settings.
- Project startup checks run automatically and only show unresolved or warning items; command-level local tool details stay in Settings, Trace, and diagnostics.
- Real creator trials require `BETA_READINESS_REQUIRE_AIGC=1 bash scripts/beta-readiness-check.sh` and a `GO` result.
- `CONDITIONAL` means the fallback preview and engineering loop are verifiable; it does not mean real AIGC quality is ready.
- Historical release notes are no longer maintained on the Wiki home page. Use the repository [CHANGELOG](https://github.com/SUSTechWLA/tangying-ai-operation-system/blob/release/CHANGELOG.md).

Expected beta users:

- solo creators testing AI-assisted video production
- content teams building repeatable short-video workflows
- developers exploring cloud/local agent orchestration
- researchers interested in human-in-the-loop media generation

---

## Repository Map

```text
frontend/                       React + Electron creator workspace
local-backend/                  Local agent, runner, artifacts, desktop tools
cloud-backend/                  AIOS core backend, orchestration, agent runtime
cloud-backend/skills/           Video creation skills and staged instructions
cloud-backend/configs/          Runtime pipeline configuration
mcp/                            Standard MCP services for CLI integrations
skill-capabilities/             Capability-level director and package definitions
hyperframes-render-service/     Optional local rendering support
```

---

## Developer Reference

The detailed developer reference is currently maintained in Chinese with exact English technical names and code paths preserved. Start here: [Developer Guide](Developer-Guide).

Module pages:

- [Release Status](Release-Status)
- [Closed Beta Runbook](Closed-Beta-Runbook)
- [Frontend Desktop](Frontend-Desktop)
- [Cloud Backend Agent Runtime](Cloud-Backend-Agent-Runtime)
- [Local Backend Runner MCP](Local-Backend-Runner-MCP)
- [Video Creation Workflows](Video-Creation-Workflows)
- [Local IP Talking Avatar Render](Local-IP-Talking-Avatar-Render)
- [Tool Boundary](Tool-Boundary)
- [Fresh Knowledge Policy](Fresh-Knowledge-Policy)
- [Local Native Tool vs MCP Provider](Local-Tool-vs-MCP-Provider)
- [MCP Provider Integration](MCP-Provider-Integration)
- [JiMeng MCP Integration](JiMeng-MCP-Integration)
- [Data Artifacts Review Gates](Data-Artifacts-Review-Gates)

---

## Quick Start

Start with the repository README for local development commands:

- Cloud backend: `scripts/start-cloud-backend.sh`
- Local backend: `scripts/start-local-backend.sh`
- Frontend desktop client: `scripts/start-frontend.sh`
- Desktop build: `scripts/build-local-desktop.sh`

Project README: [Tangying AI Video Creation Assistant](https://github.com/SUSTechWLA/tangying-ai-operation-system#readme)

Core project introduction:

- [Chinese project introduction](https://github.com/SUSTechWLA/tangying-ai-operation-system/blob/develop_go/docs/PROJECT_INTRODUCTION.md)
- [English project introduction](https://github.com/SUSTechWLA/tangying-ai-operation-system/blob/develop_go/docs/PROJECT_INTRODUCTION_EN.md)

---

## Roadmap

Near-term direction:

- smoother beta onboarding for non-technical creators
- stronger external generation handoff packages
- richer shot-level asset previews and validation
- more natural local IP avatar A-roll and future Live2D integration
- better material library reuse and film-shot learning
- batch project workflows for repeatable creator operations
- publish analytics and feedback loops after export

Longer-term direction:

- creator-specific workflow templates
- more local media tools
- deeper model provider abstraction
- collaborative review flows
- production metrics for content teams

---

## Get Involved

If this direction is useful to you:

- star the repository to follow progress
- open issues for beta pain points or workflow ideas
- watch the project if you care about AI video operations, local-first media tooling, or human-in-the-loop content generation

Repository: [SUSTechWLA/tangying-ai-operation-system](https://github.com/SUSTechWLA/tangying-ai-operation-system)

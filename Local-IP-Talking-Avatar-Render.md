# Local IP Talking Avatar Render

[开发者入口](Developer-Guide) · [Video Creation Workflows](Video-Creation-Workflows) · [Local Backend Runner MCP](Local-Backend-Runner-MCP)

`LocalIpTalkingAvatarRenderTool` 是躺营 AIOS 的本地 IP 数字人口播渲染工具。它面向口播 / 知识类视频中的 A-roll 角色层：用户已有 IP 角色资产、口播音频、字幕和背景，系统在本机确定性生成卡通数字人口播视频。

这个工具不做文生视频、图生视频、真人脸口型或换脸。它不调用 Seedance、Stable Diffusion、Dreamina/JiMeng 视频生成或其他 AIGC 视频模型。它的边界是：用本地角色资产和时间轴，把波波、阿斯特这类品牌 IP 做成可控的口播角色层，再和 HyperFrames 字幕、卡片、图表以及 FFmpeg 背景合成衔接。

## 使用定位

| 场景 | 是否适用 | 说明 |
|---|---:|---|
| 口播 / 知识类 A-roll | 是 | 用 IP 数字人承接口播正文，减少真人拍摄、场地搭建和出镜成本。 |
| 品牌角色讲解 | 是 | 支持 `bobo` 和 `aster`，分别绑定更活泼或更沉稳的人设语气。 |
| HyperFrames 可控文字层 | 是 | 角色层可以和本地字幕、标题、卡片、图表合成。 |
| AIGC 背景或 B-roll | 配合使用 | AIGC 层负责背景和氛围；角色、字幕和可读文字由本地渲染控制。 |
| 真实人脸数字人 | 否 | 不做人脸生成、真人口型、换脸或细节修复。 |
| 纯文生视频 | 否 | 该工具只使用已有本地角色资产。 |

## 当前渲染模式

推荐模式是 `svg2d`：

- 主视觉使用 `ip形象/` 参考图生成的高保真透明 cutout 纹理。
- 局部动画由时间轴控制，包括口型、眨眼、呼吸、点头、轻微漂浮、左右手、双手展示、脚步弹跳、重心变化、手势反馈和发光。
- `avatar_scene.json` 输出 HyperGen / HyperFrames 可读的角色部件、运动通道和绑定建议。
- `voice_profile.json` 输出角色声音画像，`narration_prosody_plan.json` 输出分段语速、停顿、轻重音和预览 TTS 计划。

`sprite2d` 是最小兼容模式，适合占位资产或简单分层 PNG。`live2d` 已在协议中预留，但没有 Cubism 模型时不会作为可执行模式。

## 角色资产协议

角色目录位于：

```text
assets/characters/{characterId}/
```

当前内置：

```text
assets/characters/bobo/
assets/characters/aster/
assets/characters/demo_ip_001/
```

核心文件：

```text
character.json
renderer/rig.json
renderer/{character}_puppet.svg
renderer/front_cutout.png
```

`front_cutout.png` 来自 `ip形象/波波/front.png` 或 `ip形象/阿斯特/front.png` 的本地透明 cutout，用于保持参考图的材质、比例、服饰和视觉细节。`rig.json` 描述可控制部件和运动通道，`puppet.svg` 提供稳定部件 ID 的矢量参考。

## 输入 JSON

最小输入：

```json
{
  "characterId": "bobo",
  "script": "大家好，我是波波。今天介绍这个开源 AI 视频创作项目。",
  "outputDir": "tmp/ip_talking_avatar_bobo_promo",
  "renderMode": "svg2d",
  "resolution": { "width": 1280, "height": 720 },
  "fps": 24
}
```

生产建议传入真实口播音频：

```json
{
  "characterId": "aster",
  "script": "第一，系统把脚本、分镜、素材和合成串成可回溯流程。",
  "audioPath": "local://projects/.../narration.wav",
  "subtitlePath": "local://projects/.../subtitle.srt",
  "backgroundPath": "local://projects/.../background.png",
  "outputDir": "local://projects/.../ip_avatar_shot_01",
  "renderMode": "svg2d",
  "interactionLevel": "expressive",
  "motionPolicy": {
    "autoBlink": true,
    "autoBreath": true,
    "sentenceNod": true,
    "keywordGesture": true
  }
}
```

如果没有 `audioPath` 但有 `script`，本地会用 macOS `say` 按分段 prosody 计划生成预览口播音频：每段有不同语速、音量和停顿，能减少机械匀速朗读感。该音频只用于口型和动作预览，`voice_profile.json` 会标记 `previewOnly=true`。正式成片仍建议上传更自然、符合 IP 人设的口播音频，或后续接入专用 TTS provider。

## 输出产物

输出目录包含：

```text
audio_analysis.json
lip_sync_timeline.json
motion_timeline.json
avatar_timeline.json
avatar_scene.json
voice_profile.json
narration_prosody_plan.json
avatar_layer.webm
final.mp4
render_report.json
```

| 文件 | 用途 |
|---|---|
| `final.mp4` | 合成后的完整 IP 口播视频。 |
| `avatar_layer.webm` | 透明角色层，可用于后续合成。 |
| `avatar_scene.json` | HyperGen 控制 schema，包含角色资产、运动通道、口型和动作绑定建议。 |
| `voice_profile.json` | 声音画像。波波偏年轻活泼，阿斯特偏沉稳严谨。 |
| `narration_prosody_plan.json` | 本地预览声音的分段朗读计划，包含每段文字、语速、音量、停顿和强调方式。 |
| `render_report.json` | QA 结果，检查音频、时间轴、rig、参考 SVG、角色层和最终视频。 |

## 执行顺序

```mermaid
flowchart LR
  Input["输入角色、脚本、音频、字幕、背景"] --> Asset["加载 character.json 和 renderer 资产"]
  Asset --> Prosody["生成 narration_prosody_plan.json"]
  Prosody --> Audio["分析音频 RMS 和时长"]
  Audio --> Lip["生成 lip_sync_timeline.json"]
  Lip --> Motion["生成 motion_timeline.json"]
  Motion --> Scene["生成 avatar_scene.json"]
  Scene --> Layer["渲染 avatar_layer.webm"]
  Layer --> Compose["FFmpeg 合成 final.mp4"]
  Compose --> QA["输出 render_report.json"]
```

## Live2D 路线

Live2D 可以用于更自然的 IP 动画，但它需要真正的 Cubism 资产包，不是几张 PNG 参考图就能直接生成。

接入条件：

- 分层美术或 PSD 已整理成 Cubism 模型。
- 存在 `.model3.json`、纹理、物理、表情和 `motion3.json`。
- 模型参数包含 `ParamMouthOpenY`、眼睛开合、头部角度、身体角度等。
- 本地 renderer bridge 能读取同一份 `avatar_scene.json`，输出 `avatar_layer.webm` 或 `avatar_layer.mp4`。

当前 `live2d` 只是协议预留。没有 Cubism 模型时，应该使用 `svg2d` 先获得更稳定的视觉还原、口型、眨眼、呼吸、点头、左右手、脚步弹跳和重心变化控制。

## 验证命令

```bash
go test -C local-backend ./internal/localtool ./internal/localrunner
go test -C cloud-backend ./internal/core/worker/tool/builtin ./internal/core/localrunner
```

生成波波 demo：

```bash
TANGYING_RUN_IP_AVATAR_PROMO_DEMO=1 \
TANGYING_IP_AVATAR_PROMO_OUTPUT_DIR=tmp/ip_talking_avatar_bobo_promo \
go test -C local-backend -count=1 ./internal/localtool -run TestLocalIpTalkingAvatarProjectPromoDemo -v
```

生成阿斯特 demo：

```bash
TANGYING_RUN_IP_AVATAR_PROMO_DEMO=1 \
TANGYING_IP_AVATAR_PROMO_CHARACTER=aster \
TANGYING_IP_AVATAR_PROMO_RENDER_MODE=svg2d \
TANGYING_IP_AVATAR_PROMO_OUTPUT_DIR=tmp/ip_talking_avatar_aster_demo \
go test -C local-backend -count=1 ./internal/localtool -run TestLocalIpTalkingAvatarProjectPromoDemo -v
```

## 常见问题

- 角色看起来像贴图：确认使用的是 `frontTexture` 和 `renderMode=svg2d`，不要回退到早期几何 fallback。
- 声音不够自然：本地 `say` 已做分段 prosody 预览，但仍不是生产级真人配音；正式口播需要上传匹配 IP 的高质量音频，或后续接入专用 TTS provider。
- 字幕没有烧录：本机 FFmpeg 可能缺少 `subtitles/libass` 滤镜；工具会生成无烧录字幕的视频，并保留 SRT 给前端预览。
- 想要更自然的身体动作：需要 Live2D Cubism 或其他分层骨骼资产。当前 `svg2d` 已提供左右手、双手展示、脚步弹跳和重心变化的可控覆盖层，但不是逐像素骨骼绑定。

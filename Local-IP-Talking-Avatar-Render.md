# Local IP Talking Avatar Render

[开发者入口](Developer-Guide) · [Video Creation Workflows](Video-Creation-Workflows) · [Default IP A-roll Assets](Default-IP-Aroll-Assets)

当前默认 A-roll 使用本地 Blender 3D 角色与演播室确定性渲染，不调用外部 3D 生成服务，也不依赖 AIGC 视频生成。调用方省略 `characterProfilePath` 和 `modelPath` 时，`ip_avatar_3d` 自动加载：

```text
ip-assets/main-ip/character-profile.json
```

## 正式资产

```text
ip-assets/main-ip/models/main-ip-aroll-master-20260720.blend
ip-assets/main-ip/models/main-ip-rigged.glb
ip-assets/main-ip/scenes/warm-sloth-studio-20260720.blend
ip-assets/main-ip/manifests/default-aroll-assets.json
ip-assets/main-ip/voice/reference/main_ip_voice_ref_v1.wav
```

- Blender 母版是唯一正式角色来源；GLB 仅用于运行时兼容。
- 演播室不内置角色，渲染时只导入一套正式角色和一套 Armature。
- 演播室不含外部或打包 PNG 贴图，也不含 demo 音轨。
- 角色 PBR 图片已打包在角色母版中。
- 当前发布工作室验证的默认形态是 `standing`。

## 默认合同

| 项目 | 值 |
|---|---|
| Character | `main_ip_sloth` |
| Camera | `front_talking` |
| Presentation | `standing` |
| Resolution | 1920x1080 |
| FPS | 30 |
| Engine | Eevee + AgX |
| Production voice | `main_ip_warm_knowledge_host_v1` |

`wide`、`medium`、`close`、`three_quarter`、`transition` 与 `auto` 都使用同一角色和同一工作室，不创建镜头专用角色。坐姿必须显式提供通过双形态校准的场景。

## MCP 调用

```bash
python3 mcp/ip_avatar_3d/server.py
```

最小渲染输入：

```json
{
  "script": "今天我们用一个主题，走完整条 AI 视频创作流水线。",
  "presentationMode": "standing",
  "cameraPreset": "front_talking",
  "durationSec": 15,
  "fps": 30,
  "width": 1920,
  "height": 1080
}
```

输出通常包含 `ip_layer.mp4`、`preview_frame.png`、`motion_plan.json`、`subtitle.srt`、`rig_report.json` 和 `render_report.json`。这些均是生成产物，只能写入 `tmp/`、`outputs/` 或项目目录，不得提交到正式资产目录。

## 发布门禁

- 模型、场景、声音和输出 SHA 可追踪。
- 角色母版保持 Armature、Shape Keys、UV、顶点顺序、Drivers 和 Actions 合同。
- 演播室依赖审计必须为 0 张图片、0 条声音、0 个缺失外部文件。
- 仓库发布树不得包含中文/非英文文件路径、turnaround、静态背景、预览、烟测渲染或重复母版。

```bash
bash scripts/release-tree-check.sh
python3 -m unittest mcp.ip_avatar_3d.test_default_aroll_assets
python3 -m unittest mcp.ip_avatar_3d.test_warm_studio_contract
```

历史 2D cutout/sprite 工具仍可加载用户自备角色包，但它们不再代表仓库默认 A-roll 资产。删除的旧演示资产可从 Git 历史或 `archive/legacy-assets-2026-07` 恢复。

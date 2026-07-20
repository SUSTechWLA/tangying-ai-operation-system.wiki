# Default IP A-roll Assets

[Home](Home) · [English Home](English) · [Local IP Talking Avatar Render](Local-IP-Talking-Avatar-Render)

Tangying ships one canonical 3D sloth character source and one canonical warm-studio source:

```text
ip-assets/main-ip/models/main-ip-aroll-master-20260720.blend
ip-assets/main-ip/scenes/warm-sloth-studio-20260720.blend
ip-assets/main-ip/character-profile.json
ip-assets/main-ip/manifests/default-aroll-assets.json
```

`main-ip-aroll-master-20260720.blend` is the only formal character source. `main-ip-rigged.glb` is a derived runtime compatibility export, not a second editable character. The studio stays character-free and is combined with that same master at render time.

## Texture and generated-media policy

- The character's four PBR images are packed inside the character master.
- The studio contains zero image dependencies and zero sound dependencies.
- The old PNG brand plane and demo voice strip were removed; the studio keeps native geometry, built-in-font copy, cameras, lights, furniture, and placement markers.
- Static backgrounds, turnarounds, previews, smoke renders, videos, temporary audio, Blender backups, and duplicate masters are not release assets.
- Generated QA evidence belongs in ignored `tmp/` or `outputs/` directories.
- Every tracked path must use English ASCII names.

## Integrity contract

The manifest pins the character and studio SHA-256 values. Any canonical `.blend` change must update its Blender audit report and manifest hash in the same pull request. The release gate rejects non-English tracked paths and obsolete asset directories.

```bash
bash scripts/release-tree-check.sh
python3 -m unittest mcp.ip_avatar_3d.test_default_aroll_assets
python3 -m unittest mcp.ip_avatar_3d.test_warm_studio_contract
```

Blender-side dependency checks use `ip-assets/main-ip/scripts/audit_blend_dependencies.py`. A release studio must report no dependencies. Character image dependencies must be packed and must not appear in `missingExternal`.

Removed legacy assets remain recoverable from Git history and `archive/legacy-assets-2026-07`; they are intentionally absent from the release tree.

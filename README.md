# Mayank Investigation Board Reels

An installable Codex skill for original, high-retention Hindi and Hinglish explainers in a cinematic evidence-board style.

- `SKILL.md` — primary instructions.
- `GUIDE.md` — user-facing workflow.
- `scripts/` — timing, cutout, GPU environment detection, rendering and QC helpers.
- `templates/` — beat sheet, asset prompt, progress and starter project templates.
- `references/` — investigation-board camera/style, caption, audio and GPU guidance.
- `assets/` — fonts, sound effects, texture and reusable image library.
- `examples/chai_v4/` — implementation/API example only; its topic and visual treatment are not defaults.

Start with `SKILL.md`. Before a GPU render, run `python scripts/check_local_env.py` from the reel project and follow `references/gpu_3d_pipeline.md`. Keep project source, local dependencies and generated assets with the reel.

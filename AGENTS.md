# Agent instructions

This folder is the `mayank-investigation-board-reels` skill. When the user asks for an investigation-board style reel, read `SKILL.md` and `references/investigation_board_style.md` first; follow other linked resources as needed. Paths are relative to this folder.

Preserve the existing narration timing, asset, audio, and render workflow. Use the investigation-board visual system: layered original evidence props, warm tactile board, purposeful camera moves, and a separate Hinglish caption layer. Prefer Three.js/WebGL2 or Blender GPU rendering on the RTX 4050 for 3D and final frames; verify the active backend. Use FFmpeg NVENC when available. Never silently switch final export to CPU rendering. Keep local project dependencies with the reel and do not install unrelated software or download large models without authorization.

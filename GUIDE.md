# Mayank Investigation Board Reels

This skill creates original vertical explainers in a cinematic investigation-board style: warm textured board, layered photos/maps/case papers, purposeful camera moves, and a separate Hinglish caption layer.

## What to provide

- A topic, script or recorded voice-over.
- Any must-use facts and their sources.
- Optional channel name, music, board/evidence references or visual preferences.
- For generated images, use the exact filenames and complete prompts the skill provides. Save every generated asset in the project folder it gives you, usually `<project>/assets/images_in/`.

## How the reel is built

The skill aligns narration, plans short evidence beats, maps camera moves, lists the assets needed, and gives image prompts together in one code block. After assets arrive, it checks them, builds scenes, shares a preview and finishes the export after preview approval.

Three.js/WebGL2 in JavaScript is preferred for code-created 3D board scenes, camera animation, lighting and layered graphics. Blender is available for modeling, lighting, compositing and GPU rendering. The RTX 4050 is the preferred GPU for final frames; verify the active renderer and use NVENC for encoding when available. If GPU rendering cannot be confirmed, explain the blocker before switching to a CPU-rendered final.

The supplied reference guides composition, evidence layering, texture, text treatment and camera movement. Its footage, artwork, identities and case-specific content are not reused.

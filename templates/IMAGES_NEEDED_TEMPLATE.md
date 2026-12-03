# <Topic> — image assets and generation prompts

Project folder: `<project>`

Save each generated asset in this exact folder: `<project>/assets/images_in/`. After verification, processed runtime assets go to `<project>/assets/img/`.

Plan only topic-relevant assets. For a 60–75 second reel, a useful starting range is 10–16 distinct evidence/subject assets and 2–4 board/scene plates. Adjust for duration and story complexity. Check the bundled library first. Keep photographs/cards consistent in lighting, grain, crop and evidence-board perspective. Do not repeat the exact same hero evidence image in more than two scenes.

## Asset inventory

| ID | Exact file name | Role / beat | File format | Background / alpha | Dimensions / camera angle | Generation or source |
|---|---|---|---|---|---|---|
| B1 | `B1_board_master.jpg` | board background plate | JPEG | full texture, no transparency | portrait 9:16, 1080×1920 minimum, near-overhead | <generate / library> |
| P1 | `P1_evidence_photo.png` | isolated evidence photo/card | PNG RGBA | transparent alpha | 4:5 or 3:4, straight-on or specified oblique | <generate / source> |

## Prompt handoff

Give the user all prompts together in one fenced code block. Use one paragraph per asset with a blank line between paragraphs. Each paragraph starts with the exact `FILE:` name and includes role, extension/format, dimensions, transparency/background, camera angle/crop, material, lighting, palette and a complete generation prompt. Keep each filename exactly identical to this inventory. State the exact destination folder before the block.

Do not ask an image model to render meaningful writing. Request blank forms, empty label areas or faint unreadable lines; add the approved text later in code. If a person is meant to depict a real individual, use a user-provided authorized image or a suitable sourced image rather than generating a likeness.

```text
FILE: B1_board_master.jpg | ROLE: full-frame investigation-board background plate | FORMAT: JPEG, RGB, opaque | SIZE: portrait 9:16, 1080x1920 minimum | CAMERA: near-overhead looking square at the board, slight lens depth but no edge distortion | PROMPT: Create an original, photorealistic warm dark-brown cork/fiberboard surface with subtle natural pores and pin marks. A localized soft amber practical light falls across the center-left, with restrained walnut shadows toward the corners. Keep the center area mostly uncluttered for composited evidence and reserve a quiet dark lower lane for captions. No people, no objects, no readable words, no case names, no photos, no logos, no watermark. Fine believable surface texture, matte, cinematic but still visible at phone brightness. Export exactly as B1_board_master.jpg, JPEG.

FILE: P1_evidence_photo.png | ROLE: one isolated evidence photograph/card | FORMAT: transparent RGBA PNG | SIZE: portrait 4:5, 1024px tall minimum | CAMERA: straight-on photo plane unless the shot specifies a 10-degree board perspective | PROMPT: Create one original archival-style printed photograph card relevant to <specific topic clue>. Warm neutral photo paper border, subtle matte fiber and faint toner grain, realistic edge wear kept minimal, natural photographic lighting, muted warm palette consistent with the board. Leave a clean blank caption strip under the image; do not render letters, names, dates, badges, logos or watermark. Show the entire card, crisp silhouette, transparent background, no extra objects and no shadow beyond the card edge. Export exactly as P1_evidence_photo.png, transparent RGBA PNG.

FILE: P2_case_sheet.jpg | ROLE: close-up case-sheet texture plate or card face | FORMAT: JPEG RGB if treated as a photographed board plate; use PNG RGBA if isolated | SIZE: portrait 3:4, 1200px tall minimum | CAMERA: near-front-facing with mild 5-degree perspective | PROMPT: Create one warm ivory, lightly fibrous printed case-sheet surface with understated charcoal rules, a clean blank heading area and several empty unreadable body-line placeholders. No legible letters, numbers, names, claims, seals, logos or watermark. Real paper and subtle ink texture; softly directional amber light from upper left. Keep sufficient blank space for exact code-set text to be composited later. Export as <exact_filename>.<jpg-or-png> in <JPEG or transparent RGBA PNG> format.
```

## Bundled assets checked and reused

| Role | Library path | Why it fits |
|---|---|---|
| <role> | `<assets/library/...>` | <topic match> |

## Assets to create in code

| Element | Method | Reason |
|---|---|---|
| <report heading/date/label> | <Three.js text/Canvas/SVG using local font> | <must be legible and factually exact> |
| <connector, timeline, highlight, transition> | <JavaScript / Three.js geometry and animation> | <code gives precise timing and keeps text editable> |

Use Three.js/JavaScript for typography, labels, connectors, timelines, pin highlights, controlled 2D/3D transitions and camera motion. Use detailed photographic/raster assets for realistic people, physical paper, maps and evidence photography. Never bake gibberish or generated claims into an image.

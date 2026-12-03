# Investigation board motion vocabulary

Use the bundled `scripts/mm_engine.py` and example projects as implementation/API references. The example subject's art direction is not the default; build the current user's investigation board as described in `SKILL.md` and `references/investigation_board_style.md`.

The camera moves should reveal relationships on one stable board plane. Board-space cards and photos remain anchored while the camera changes framing. Specify the target, timing and landing for every move in the beat sheet.

## Camera moves

| Move | Use | Motion |
|---|---|---|
| Overhead master | Establish the evidence board and restore context after close-ups | Camera near normal to board, roll 0°, steady pull-back to a readable full layout |
| Clue push | Focus a spoken name/date/photograph | Physical dolly toward the clue, ease out, hold for legibility |
| Lateral/diagonal glide | Follow a relation between neighboring cards | Smooth screen-direction track along a clear path; stop at the next card |
| Oblique reveal | Show layered paper edges, pins and depth | Small orbit/pitch change (about 20–35° from normal); avoid full-board rotation |
| Macro skim | Reveal paper grain, pin or pencil detail | Low angle (about 10–20° from normal), shallow focus, brief duration |
| Pull-out | Connect a clue back to the case | Reverse dolly or pull back, allowing supporting evidence to enter the frame |
| Rack focus | Transfer attention between foreground note and background photograph | Keep camera nearly still; shift focus only on the named clue |
| Whip reframe | Jump to a new evidence cluster | Rare, short directional pan with controlled blur; land stable and readable |
| Soft hold | Give weight to a result or portrait | Camera still or near-imperceptible drift; no unrelated particle activity |

## Evidence actions

- **Pin/drop:** evidence card enters, rotates a few degrees, contacts the board and settles with a subtle paper/pin sound.
- **Slide/reveal:** a report or map fragment slides from behind an existing sheet, then stops without covering its clue.
- **Circle/underline:** code-drawn graphite or muted rust mark appears only when narration calls attention to the detail.
- **Connector:** a single fine line draws from A to B after the causal relation is spoken. Avoid a default web of strings.
- **Photo swap/state:** use a real state change only when the story explains the change; keep framing aligned.
- **Map focus:** reveal the location with a translucent rust/amber wash and a precise small marker. Avoid neon glow.
- **Timeline build:** add dates/events one at a time, with readable labels; never invent event dates.
- **Magnifier/spotlight:** subtle localized light or lens mask may guide attention; do not create a game UI or scanline overload.
- **Paper lift/turn:** use only when the hidden face contains a real planned clue; animate thickness/shadow consistently.

## Timing and movement

Start a move shortly before the word it illustrates. Short pushes/reframes usually last 0.35–0.8 s; long board travel or pull-out 0.6–1.2 s. Hold on a text clue for at least 0.5 s and longer if the viewer must read more than a heading. A slow camera drift is not a new beat; pair each longer hold with an evidence-state change.

Choose easing with smooth acceleration and deceleration. Avoid springy overshoot for serious dossier objects; a small settle is enough. Keep screen direction consistent and use camera paths with enough board overscan. Vary moves instead of repeating a push-in three times in a row.

## 2D/3D and sound

Use Three.js/WebGL2 JavaScript for scene hierarchy, camera pose, depth planes, lights, code-set board text, connector strokes, reveal masks, timelines and hybrid 2D/3D transitions. Use high-quality image textures for photographs and physical evidence. Use Blender for assets, lighting or simulation when it provides a clear gain. Keep contact shadows soft, material roughness believable and depth separation modest.

Pair physical actions with restrained paper slide, pin click, pencil stroke or low transition sound. Do not add a sound to every small motion. Keep ambience subtle under narration.

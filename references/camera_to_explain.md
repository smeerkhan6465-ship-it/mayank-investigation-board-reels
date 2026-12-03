# Camera that investigates

Camera is the viewer's attention. Every move must land on a clue named by the voice, then hold long enough to read it. Read `investigation_board_style.md` for reference-specific framing. The board is one stable 3D plane; treat evidence items as objects with fixed board-space coordinates unless the beat explicitly pins, turns or removes one.

## Plan each beat with an explicit camera path

Record in `BEAT_SHEET.md`: board target/coordinates, start and end framing, camera position, target/look-at, pitch/yaw/roll, lens/FOV, move duration/easing, focus target, caption bounds and hold duration. Use project-specific coordinate units consistently. If an engine helper uses normalized values, document the equivalent camera pose so the shot can be reproduced.

| Spoken action | Camera behavior | Board action |
|---|---|---|
| Name a clue | Push or dolly toward that exact card/photo; settle on its readable area | Briefly brighten or sharpen the named clue |
| Explain cause → effect | Track laterally/diagonally from evidence A to evidence B along the board | Draw one restrained connector as the narration establishes the relationship |
| Reveal where / when | Travel to the map/date strip, then rack focus onto its label | Circle/highlight only the relevant region or date |
| Compare two items | Keep similar scale and angle; reframe left clue, hold, then move to right clue | Reveal each in sequence; preserve spatial orientation |
| Show a pattern | Begin on one example, pull back to a row/group, then land on the strongest contrast | Add or illuminate items only when the words justify them |
| Introduce a new lead | Start shallow/partially occluded, slide or focus through foreground evidence, settle on new card | Pin/slide the card into its stable board-space location |
| Summarize / resolve | Smooth pull-back to near-overhead or oblique master | Make the key connections visible; clear temporary graphic marks |
| Emotional pause | Slow, restrained drift on a portrait/object; avoid forced facial close-ups | Keep the board quiet, with no new label or busy particles |

## 3D orientation and lens guidance

- Coordinate convention: board lies in XY, +Z points toward the camera; +X is screen-right and +Y is up. Camera's first establishing pose is nearly normal to the board with roll ≈ 0°. For a top-down shot, target the board plane and avoid perspective distortion.
- Use an oblique view with a modest 20–35° camera angle away from the board normal to reveal card thickness and contact shadows. Use a lower 10–20° skim only for deliberate macro relief shots; make sure document text remains readable.
- Keep roll within roughly ±3° for normal readable shots. A card may be rotated on the board; do not rotate the entire world to simulate card angle. Yaw/orbit around a clue is small and motivated, generally under 10° per move.
- Prefer a moderate lens (about 35–55 mm equivalent, or matching 40–55° vertical FOV depending on renderer). Avoid wide-angle edge stretch. Use physical dolly for push/pull whenever possible; a slight focal adjustment may support the dolly but should not look like a digital zoom.
- Depth separation should be subtle but real: board surface, paper, photo, pin head, string/annotation, and near foreground. Use parallax to distinguish layers; keep the important text plane close to front-facing at its landing.
- Rack focus has a clear start and destination. Do not blur the spoken clue, caption or source detail. Re-open depth of field before moving to another artifact.

## Timing and continuity

- Begin a move 0.1–0.2 s before the stressed word; land on it. A push/reframe usually takes 0.35–0.8 s; a wider board travel/pull-out 0.6–1.2 s. Hold the target at least 0.5 s, longer for meaningful text.
- Keep movement directional continuity. If the next clue is to the right, pan right. Avoid arbitrary return whips; reset with an intentional pull-back or short cut to the master.
- Vary push, slide, diagonal travel, pull-back, shallow orbit, focus pull and static hold. Do not repeat the same push three times in a row. Camera motion does not replace an evidence change.
- Keep the caption inside a stable lower safe region. A camera move may recompose the board behind it, but the caption overlay stays screen-locked and must not drift with the evidence.
- Do not cross through opaque papers or pass the camera through the board. Do not show scene edges or expose blank/unlit geometry. Provide sufficient board overscan for travel.

## Beat sheet notation example

`Start: near-overhead master, target (0.0, 0.2, 0), 45° vFOV | Move: dolly + small orbit 6° toward map card over 0.65s | Land: card fills center, roll 0°, focus map label | Hold 0.75s | caption screen-locked lower lane`

The coordinates are illustrative; use the actual scene's scale and card layout.

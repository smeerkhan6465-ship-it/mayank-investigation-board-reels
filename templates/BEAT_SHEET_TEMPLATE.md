# <Topic> — evidence beat sheet (skill: mayank-investigation-board-reels)

Voice file: `<project>/assets/audio/voiceover.<ext>` (<duration>s). Use `scripts/align_voice.py`, then listen and refine exact word timings.
Canvas: 1080 × 1920, 30 fps. Board-space coordinates are project units; screen-space boxes are pixels in the final canvas. Record camera pose and lens/FOV so moves are reproducible.

| Beat | Timecode | Exact Spoken Phrase | Board State / Evidence Added | Board-Space Target (x,y,z) | Camera Start → Move → Landing (position/target, pitch/yaw/roll, lens/FOV) | Focus Target | Hinglish Caption (exact) | Caption bounds (x,y,w,h) | Evidence Text / Code Overlay | Action / SFX | Active Screen Bounds |
|---|---|---|---|---|---|---|---|---|---|---|---|
| H1 | 0.00–1.70 | <exact aligned words> | <board reveal / clue> | <target> | <start pose → move + duration/ease → land pose> | <named clue> | <caption> | <bounds> | <artifact heading; code-rendered> | <reveal + cue> | <evidence boxes> |
| H2 | 1.70–3.60 | <exact aligned words> | <new evidence/action> | <target> | <camera path> | <named clue> | <caption> | <bounds> | <label/source card> | <action + cue> | <evidence boxes> |
| H3 | 3.60–5.70 | <exact aligned words> | <relation/contrast> | <target> | <camera path> | <named clue> | <caption> | <bounds> | <text> | <action + cue> | <evidence boxes> |
| … | … | … | … | … | … | … | … | … | … | … | … |

## Hook check (0.0–6.0 seconds)

- [ ] At least three distinct evidence reveals, camera landings or scene changes by 6.0s.
- [ ] The opening poses a specific question or contradiction; it does not show a static full board for the whole hook.
- [ ] Each visual beat supports the exact spoken phrase and introduces a clue to resolve later.
- [ ] Captions follow the spoken Hinglish phrase, remain distinct from board text and fit the lower safe zone.

## Full-reel checks

- [ ] Every narration phrase is covered with exact phrase/word timing.
- [ ] A meaningful evidence action or camera landing happens every 1.5–2.5s; slow drift alone does not count.
- [ ] Every concrete noun, action, number and cause/effect claim has a literal visual match at the spoken moment.
- [ ] Every camera move has a named target, pose/path, duration and landing hold. Board geography and screen direction stay stable.
- [ ] Important board text is code-rendered and readable during its close-up; no generated gibberish is visible.
- [ ] Captions are natural Hinglish, phrase-synced, screen-locked and legible at phone size.
- [ ] Captions clear key evidence, source cards, faces and labels; all text stays within safe zones.
- [ ] Each active layer has a time span and screen-space bounds for 0.25s layout QC.
- [ ] Portraits/people are not fabricated to represent a real person; evidence is sourced and topic-matched.
- [ ] Factual numbers/claims have a verified source; no invented source card or evidence.
- [ ] Camera does not clip the board, expose unlit edges or blur the clue during its hold.

## Fact sources

| On-screen claim | Exact source | Source-card wording | Source card needed? |
|---|---|---|---|
| <claim> | <publisher, title, date, URL/page if available> | <short exact code-rendered text> | <yes/no> |

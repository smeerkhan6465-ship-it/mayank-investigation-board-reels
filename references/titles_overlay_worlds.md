# Investigation board titles, evidence text and captions

The image layer and the caption layer do different jobs. Keep that distinction in every scene.

## Diegetic board text

- Board text belongs on physical objects: report headings, photo labels, map names, dates, evidence IDs, short sticky-note annotations and source cards.
- Keep each artifact to one clear hierarchy: one short bold heading, a few readable lines or one simple diagram. Only ask viewers to read it during a close-up or stable hold. At wide scale, it should read as a plausible paper artifact rather than pretend to carry legible microcopy.
- Add all meaningful text in the renderer using real fonts and layout. Image generation should create blank paper, lines, boxes or non-readable print texture only. Never use generated gibberish as evidence.
- Use a restrained document system: off-white stock, charcoal type, occasional faded ochre label, small rust-red stamp/mark. Avoid bright UI cards and neon glow. Keep factual/source citations accurate and distinct from fictional example props.

## Hinglish narration captions

- Captions are a separate screen-locked overlay, not printed on the board. Use natural Hinglish that matches the voice-over (Roman or Devanagari according to the narration). Preserve the spoken meaning and phrase breaks.
- Default position: lower third, approximately 70–82% of frame height, centered within a 7% horizontal safe margin and above platform UI. Shift slightly if the hero clue occupies the lane, keeping a consistent lane through the shot.
- Use a clean medium-heavy sans-serif with clear Hindi glyph support; warm off-white text, subtle dark outline/shadow and a restrained translucent charcoal strip only when board detail lowers contrast. Keep line breaks short (ideally one line; at most two). Avoid all-caps Romanization by default.
- Reveal the phrase in sync with speech. Highlight at most one stressed word in muted rust/amber. Do not put a word-by-word karaoke effect on every syllable. Remove the caption after the phrase and before the next one when the narration pauses.
- Keep captions separated from evidence labels, report text, source cards and face/name areas. If there is a collision, recompose the board/camera or backing area; do not make the caption too small.
- Caption bounds, exact wording, entry/exit and emphasized word belong in the beat sheet. Check contrast and safe area over every board lighting state.

## Color and legibility

- Board base: warm dark walnut/cork (`#39271C` through `#21170F`), with localized amber light, not a flat gradient fill.
- Paper: warm neutral ivory (`#E9DFC9`); body copy deep brown/charcoal (`#29231D`); pencil/ink graphite (`#3C352E`). Sticky labels: faded ochre (`#C9B77C`). Evidence accent: muted rust/oxblood (`#A44738` or similar). Use accent only to identify a relationship, circle or urgent detail.
- Captions: warm ivory (`#F6F0E4`) with dark separation. Use an amber or rust highlight sparingly. Do not borrow the original skill's notebook crease, binder-hole frame, mustard studio, upper title stack or glowing neon text.
- Keep grain fine and texture scale believable at 1080×1920. Vignette is a subtle lens/light falloff, not a black border or permanent effect that obscures board details.

## Text fit and scene checks

- Use `scripts/fit_titles.py` for title/caption fit where compatible with the renderer. For custom JavaScript/Three.js captions, measure actual font metrics after font load, wrap by phrase, and inspect at final phone size.
- The board's key clue must remain readable during its hold. Captions must not cover that clue. Avoid long captions; split at natural spoken phrase boundaries.
- Inspect sample frames at first entrance, mid-hold, camera travel, transition, and exit. Verify text isn't clipped, warped by perspective, occluded by a pin/card, or competing with small print.

# Typography

Type carries information, hierarchy and voice. It is the single loudest signal of
whether a design was authored or assembled — make the type treatment a memorable
part of the design, not a neutral delivery vehicle for the content.

## By visitor mode

- **Persuade / Experience** — display type may carry the voice. Decisive contrast,
  responsive scale where the composition benefits.
- **Operate / Read** — stability, scanability and measure come first. A single
  well-tuned family with a fixed role scale is often exactly right.

## Choose the faces

- Pair the display and body faces deliberately — not the families you would reach
  for on any other project. A characterful display face used with restraint, a
  complementary body face, and a utility face for captions or data only if a role
  genuinely needs it.
- Check that every face covers the copy's script — Cyrillic, Greek, extended Latin —
  in each weight you use, on the real text. Many characterful faces are Latin-only,
  and a missing glyph falls back silently and breaks the pairing.
- One to three families, no more. Never introduce a second family without naming
  the role it alone can perform.
- Give every face a real fallback stack, and check what the fallback looks like —
  in some export paths it is what actually ships.
- None of the default faces listed under Red flags in `SKILL.md`.

## Set the scale

Before editing, state: the roles the interface needs, the intended contrast
*between* those roles, the reading measure and density, which faces are
authoritative, and any performance or localization constraints.

Use the fewest roles and families that make the hierarchy unmistakable. Combine
size, weight, space and tone deliberately instead of asking size alone to do all
the work. Name roles by purpose, never by value.

- Adjacent sizes or weights that are too close cannot carry different jobs. Make
  the steps obvious.
- Repeated roles stay identical across screens and states.
- Display type maxes out around 6rem; tracking floor -0.04em on large sizes.
- Balance headings (`text-wrap: balance`) and prevent widows; use `text-wrap:
  pretty` on body copy.

## Set the body

- 1rem / 16px is the ordinary web body floor unless a dense role or platform
  convention justifies otherwise. 12pt is the print floor.
- Keep prose at 45–75 *characters* per line. In CSS that is about 50–60ch, not 75ch:
  `ch` is the width of "0", wider than an average letter, so 75ch really holds
  80–100 characters. Count a rendered line when it matters.
- Line height grows with measure: wider lines need more leading, narrow ones less.
- Tune line height to the face, width, language and contrast, not a universal ratio.
- Light text on dark surfaces usually wants slightly more line height and a touch
  more tracking. Weight can go either way — some faces thin out, others glow and
  look heavier — so judge it on the render.
- Use paragraph spacing **or** first-line indentation as the paragraph rhythm.
  Both together double-marks the boundary.
- Use curly quotes, a real ellipsis character (…), non-breaking spaces in
  measurements and keyboard commands.
- Numbers compared down a column are right-aligned, share the same number of
  decimals, and use `font-variant-numeric: tabular-nums`. Their header aligns right
  with them.
- Use numeric, code and label OpenType features when the content benefits.

## Stress-test it

Answer each with a rendered result, not a guess:

- What happens to long headings, localization expansion, 200% zoom, narrow
  containers, missing weights, and font fallback?
- Are primary, secondary, body and metadata roles recognizable without reading the
  copy?
- Does loading create invisible text or disruptive reflow? Preload critical faces
  with `font-display: swap`; load only the weights actually used.
- Does browser zoom, the user's font setting and platform text scaling still work?

## Do not

- Make type decorative at the expense of comprehension.
- Use gradient text for emphasis — that is what weight and size are for.
- Use monospace as a costume for "technical" rather than for code, data or
  measurement.

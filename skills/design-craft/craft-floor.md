# Craft floor

Load this immediately before writing markup — not during planning. Build without
announcing the checklist. A pinned brief or a committed visual world overrides
anything here; your own habit does not.

## Verify on the built result

Each item is a check on what rendered, not on what you intended. Run them
together in one batched inspection round.

- **Contrast** — body and placeholder text ≥ 4.5:1, large text (≥ 24px, or ≥ 19px
  bold) ≥ 3:1, controls and focus indicators ≥ 3:1. On colored surfaces, tint
  secondary text from that hue or from the foreground. Never gray on color.
- **Depth** — shadows carry an offset *and* a soft blur. A zero-offset colored halo
  is decoration, not depth. Layer ambient and direct light; keep hue consistent
  across borders, shadows and text; nested radii are concentric (inner = outer
  minus the padding between them, never below 0); get crisp edges from a
  semi-transparent border plus the shadow.
- **Spacing** — tight groups, generous separation, more space above a heading than
  below it. Read the computed values rather than eyeballing.
- **Type** — body measure 45–75 characters (about 50–60ch), display max ~6rem,
  tracking floor -0.04em, balanced headings, obvious steps in both scale and
  weight. Run the *real* copy at every breakpoint and fix what overflows.
- **Motion** — one authored moment, not scattered effects, and not one identical
  entrance on every section. Exponential ease-out from an already-visible default.
  Controls react to the press; nothing seen all day long travels. Values are in
  `motion.md`.
- **States** — hover, focus, active, disabled, loading, error, empty. Plus real
  content, working controls, responsive composition and visible keyboard focus.
- **Browser surfaces** — the parts you did not draw still carry the design. Text
  selection, the caret, scrollbars, focus rings, underline offset, and the
  numerals in tabular data all ship with defaults that belong to no design
  system. Theme them from the palette. This is the cheapest signal that a page
  was built rather than assembled, and the one most reliably skipped.
- **Copy** — the product's own language. Controls name their action; errors name
  the problem and the recovery.
- **Coverage** — every brief requirement present and findable within seconds.

## Refuse

These are the category's defaults, not bans — the brief's own words can earn any
of them. Reaching for one while the axis is free means you were not deciding.
Recognizing that means rewriting the element, not softening it.

### Page scaffolds

- Same-size cards of icon + heading + text *as* the page structure. Cards are the
  lazy container; nested cards are always wrong.
- The hero-metric template: big number, small label, supporting stats, accent.
- A kicker or eyebrow above a heading. The strictest item here: only an
  explicit request for one earns it back. The heading carries its own weight.
- Section numbers (01 / 02 / 03) unless the sequence itself carries information
  the reader needs.
- A modal for a task that needs neither interruption nor protected focus.

### Surface habits

- Gradient text. Emphasis comes from weight or size.
- Glass and blur as decoration rather than as a specific, motivated effect.
- A colored `border-left` or `border-right` above 1px on cards, list items,
  callouts or alerts.
- Hard offset shadows (`box-shadow: 4px 4px 0`) outside a world that is genuinely
  neobrutalist. The zero-blur block shadow is a costume, not a depth system.
- Sparklines, progress rings and soft-shadowed rounded rectangles standing in for
  content.
- Monospace as a costume for "technical" rather than for code, data or
  measurement.
- A system display face as the display voice of an own-world page. Source a face
  whose character matches the direction; the closest installed font is a failure,
  not a fallback.
- Unicode glyphs or emoji standing in for an icon system. Icons are drawn — from a
  real library or authored SVG — in one consistent stroke and weight.
- Geometric masks standing in for organic contours. A circle or polygon cutout
  approximating a photographic subject's edge reads worse than omitting it.
- Light or dark picked by category. Pick it from the use scene: who, where, under
  what ambient light.
- Aggressive gradient backgrounds; emoji anywhere the brand does not already use
  them.

The floor holds the mechanics; it never picks the direction. With every check
green, spend the design on the committed world — and when torn between refined
and committed, commit.

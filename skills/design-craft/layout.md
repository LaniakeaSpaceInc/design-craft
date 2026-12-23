# Layout

Layout turns product priority into reading order, grouping, rhythm and usable
space. Diagnose the structural problem before moving boxes.

## By visitor mode

- **Persuade / Experience** — composition may be asymmetric, fluid or deliberately
  disruptive when the world earns it.
- **Operate / Read** — predictable structure, stable density and navigable
  linearity are affordances, not timidity.

## Name the spatial thesis first

Before editing, state: the primary reading or task path; what belongs together and
what must separate; which element leads and which supports; the intended density
and spacing rhythm; and how the structure changes across containers, viewports,
input modes and content extremes.

Then pick the simplest structural model that expresses those relationships.

## Structure is information

Structural devices — numbering, dividers, labels, rules — should encode something
true about the content, not decorate it. Numbered markers belong on a real
sequence, where order carries information the reader needs. Question every device
before you keep it.

## Apply

- **Group by meaning.** Use proximity before adding a container or a border. A
  container that exists to compensate for weak proximity is the wrong fix.
- **Rhythm comes from contrast** between tight and generous intervals. One spacing
  value repeated until everything has equal weight is not a rhythm.
- Use a documented spacing scale rather than one-off values. A 4-unit base gives
  the useful middle steps an 8-only scale misses.
- Use `gap` for sibling rhythm wherever it expresses the relationship more directly
  than child margins.
- Let hierarchy follow product priority, not framework defaults. Repeated cards,
  columns or sections must be genuinely equivalent, or they are a framework habit.
- Make responsive behavior **structural**: reorder, collapse, reflow or reveal
  based on what stays important — not one breakpoint that shrinks everything.
- Keep touch targets usable even when their visible marks are small.
- Use depth only when it clarifies state or hierarchy.
- Prefer optical alignment over mathematical alignment; adjust ±1px when
  perception demands it, after inspecting the rendered result.
- **Label–value pairs:** where rows are scanned against each other, label on the
  left, value aligned to one right edge. Cap the row width so the eye can cross the
  gap. In a narrow column (~200px), or with long values, put the label above.
- Balance icon-and-text lockups; respect safe areas with `env(safe-area-inset-*)`.
- Fix unintended scrollbars and overflow. Use Flexbox and Grid rather than
  JavaScript measurement.

## The squint test

Blur the detail. Can you still identify the primary element, the secondary
element, and the major groups, in order? If not, the problem is structure — fix it
before touching color or type.

## Verify

- The reading and task path stays clear at every supported size, and DOM and focus
  order still agree with the visual order.
- Long text, empty states, localization expansion, zoom and dynamic content do not
  break the structure.
- Density matches use frequency and decision complexity.
- Designs hold at mobile, laptop and ultra-wide widths.

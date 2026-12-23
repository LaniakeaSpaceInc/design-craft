# Refinement passes

Named passes over work that already exists. Each one has a different contract with
the incumbent design — mixing them is how a "quick polish" turns into an unasked
redesign. Pick one, honor its scope, then stop.

| Pass | Ask it answers | Scope |
|---|---|---|
| **bolder** | "this section reads flat" | one named target, amplified in the system's own vocabulary |
| **quieter** | "this is too loud" | intensity down, personality intact |
| **distill** | "this is cluttered" | remove what does not earn its place |
| **polish** | "is this shippable?" | refinement across the whole path, no concept change |
| **delight** | "this is correct but forgettable" | one earned moment |
| **audit** | "what's broken?" | findings, not edits |

---

## bolder

"Bolder" is an amplification request, and almost always scoped to something that
already exists. The surrounding page, its system and its conventions are the
given. **The reflex answer — reaching for more effects — is the opposite of bold.
Reject it first.**

- **Scope is sovereign.** "Everything else stays" is literal. Touch only the named
  target. Do not add colors, fonts, radii, shadows or primitives the surface does
  not already own. If the existing system genuinely cannot express the direction,
  name the exact addition and the job it would do, and ask.
- **Why it reads flat:** a flat section is usually one that quietly opted out of
  the system's own strongest moves — the display type at full strength, the
  structural devices that carry meaning, the signature motif, the density. Bring
  the target up to the expressive level its neighbors already reach.
- **Commit, then quiet everything around it.** Half-measures read as noise. If
  every element got louder, the section got flatter.
- **Give it its own rhythm** — a peak in the scroll, a shift in density or pace.
- **Keep content true.** Existing claims stay unless the user supplies replacements.
- **The skeleton test:** strip the copy out and study the bare structure. Does it
  still say what this section is and why it matters, through hierarchy and the
  system's devices alone? If it only works once the words return, the boldness is
  in the text size, not the design.

Finish check: everything outside the target unchanged, no new primitive appeared
unasked, and the section is unmistakably the same brand — only more sure of itself.

---

## quieter

Quiet is harder than bold, because subtlety needs precision. Quiet without intent
collapses into generic. Think luxury, not laziness.

- **Color:** reduce saturation, soften the palette, use fewer colors more
  thoughtfully, let neutrals do more work with color as accent. Warm- or
  cool-tinted grays instead of pure gray. High contrast only where it matters.
- **Weight:** step font weights down (900→600, 700→500), increase white space,
  thin or remove borders, create hierarchy through weight, size and space instead
  of color and boldness.
- **Simplify:** remove gradients, shadows, patterns and textures that do not serve
  a purpose. Reduce layering. Soften border-radius extremes.
- **Motion:** shorter distances (10–20px instead of 40px), gentler easing, remove
  decorative animation and keep functional feedback. Never bounce or elastic.
- **Composition:** smaller scale jumps, rogue elements back on the grid, even out
  extreme spacing variations.

Never: flatten everything to the same size and weight, go fully grayscale, strip
all personality, or make everything small and light. Some anchors must remain.

---

## distill

Simplicity is not about removing features. It is about removing obstacles between
users and their goals. Every element justifies its existence.

Find the essence first: what is the *one* primary goal, what is genuinely
necessary, what can be removed, hidden or combined, what is the 20% that delivers
80% of the value. If that is not inferable, ask — do not guess.

- **Information:** remove secondary actions and redundant information; progressive
  disclosure behind clear entry points; combine related actions; ONE primary
  action, few secondary, everything else tertiary or hidden. If it is said
  elsewhere, don't repeat it here.
- **Visual:** fewer colors; one family, 3–4 sizes, 2–3 weights; delete borders,
  shadows and backgrounds that serve neither hierarchy nor function; flatten
  nesting; remove cards used as plain layout — spacing and alignment do that job.
- **Layout:** linear flow over complex grids where possible; move sidebar content
  inline or hide it; one alignment, consistently; generous white space.
- **Interaction:** fewer choices, smart defaults, inline editing over modal flows,
  fewer steps, one obvious next action.
- **Copy:** cut every sentence in half, then again. Active voice. Plain language.
  Remove headers that restate intros.
- **Code:** delete dead styles, unused components, orphaned files; reduce variant
  counts to the ones that cover 90% of cases.

Never: remove necessary functionality, sacrifice accessibility, make it so simple
it is unclear, remove information users need to decide, eliminate hierarchy
entirely, or oversimplify a genuinely complex domain.

---

## polish

Polish is refinement, never a concealed redesign. Preserve the incumbent visual
world, content, behavior and everything outside scope. **If the concept itself is
wrong, say so and recommend a redesign instead of smuggling one in.**

1. **Establish the system.** Read the tokens, shared components, patterns and
   neighboring flows. Classify each drift before fixing it: a missing token, a
   one-off that should use an existing component, a conceptual mismatch with
   comparable areas, or a plain local defect. Fix the cause at the narrowest
   correct level.
2. **Gather evidence.** Use the feature yourself at every size it ships at, in
   every state real users hit.
3. **Triage, in this order:** broken or blocked tasks, data loss, misleading
   state, inaccessible paths → missing loading/empty/error/success/disabled/
   permission states → flow, hierarchy, responsive and design-system drift →
   visual and motion inconsistencies → code and asset cleanup.
4. **Polish the whole path.** Do not perfect one corner while the rest sits below
   the same bar. Align optically as well as mathematically; keep same-role type
   consistent; verify contrast in every state; keep icon families coherent in
   stroke, weight and optical alignment; prevent image layout shift; give every
   control its full set of states; keep terminology and capitalization consistent
   — and ask before changing a claim.
5. **Finish the diff.** Remove debug output, dead code, unused imports, obsolete
   styles and any duplication polish itself created.

Do not add animation merely to make the polish visible.

---

## delight

Delight is not a layer of generic whimsy. It is product character revealed through
a useful interaction, a humane response, or an unexpectedly considered detail.

State in one sentence what the user should feel and why that feeling belongs to
*this* product. Then choose the smallest system that delivers it.

Look for: effort worth acknowledging; waiting that could become informative; an
empty or first-use state that could orient; an error that needs empathy; an
interaction whose physical response could express the brand; a capability people
might enjoy discovering.

- Match the response to the effort and consequence. Milestones can expand; a
  routine save should simply feel certain.
- Empty and first-run: make the next action clear *before* adding personality.
- Errors: lead with the problem and the recovery. Warmth may reduce stress; jokes
  must not trivialize loss, money, privacy or blocked work.
- It must still be satisfying after the hundredth use.
- Never manufacture a celebration for an ordinary click, delay the primary task,
  play sound without consent, or make it unskippable.

Test: could a neighboring product use this moment unchanged? Then it isn't delight,
it's decoration.

---

## audit

Report findings; do not edit. Walk the real path with mouse, keyboard and touch,
at every supported size, in every state. Check against `craft-floor.md` and
`interface-rules.md`, and separate what is broken from what is merely different.

Rank by consequence, not by how easy it was to spot:

- **Blocker** — a task cannot be finished, data is lost, or a path is unreachable by
  keyboard or assistive technology.
- **Major** — people will hesitate, err or wait without feedback; contrast or target
  size is below the floor.
- **Minor** — inconsistency or roughness that costs no one the task.

For each finding give the place, what happens and in which state or size, who it
affects, and the smallest fix. Mark what you observed apart from what you infer from
code, and list what you could not check.

A clean mechanical scan is a floor, never proof of good design.

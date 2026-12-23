# Direction

Settle *what world this lives in* before writing markup. A direction is a small
token system plus one signature element — not a mood board, and not a paragraph
of adjectives.

## Refinement preserves; redesign replaces

- **Refinement** keeps the incumbent identity, behavior, copy and everything
  outside scope. Ask before replacing factual copy or adding claims.
- **Redesign** keeps product truth, content, function and constraints, but treats
  the old look as evidence and anti-reference. Choose a replacement world
  wholesale.
- Never split the difference into polish applied to a look you have decided to
  discard.

A missing design file does not make a project greenfield. Visual authority is
evidence in the code and the assets, not a filename.

## The direction brief

Write the smallest useful version of this before designing. Three to five bullets
when the task is settled; the full structure only for ambiguous or multi-screen
work.

1. **Job and audience** — who arrives, in what context and state of mind, and the
   visitor mode.
2. **Outcome and proof** — the primary action, what success looks like, and the
   real evidence this surface can show.
3. **Direction** — the visual world, the structural thesis, the reading sequence,
   and the focal moment.
4. **Scope** — fidelity, breadth, interactivity, what stays untouched, explicit
   anti-goals.
5. **States and ranges** — realistic minimum, typical and maximum content; which
   states matter (first-run, empty, loading, error, permission, overflow).
6. **Constraints** — platform, delivery, accessibility, localization, and the
   decisions a builder must not invent.

Never ask the user for CSS values or a menu of canned aesthetic lanes. Ask about
purpose, people and material, turn the answers into directions yourself, and let
the user pick from what you show.

## The token system

Commit to these four before markup. Name them, then derive every later decision
from them.

- **Color** — 4–6 named values. Choose a temperature (warm, cool, neutral) for
  foreground and background; keep whites and blacks subtly toned, never above
  ~0.02 chroma for whites. Zero to two accents, sharing chroma and lightness,
  varying only in hue. See `color.md`.
- **Type** — faces for 2+ roles: a characterful display face used with restraint,
  a complementary body face, and a utility face for captions or data if needed.
  One to three families, each with a fallback stack. See `typography.md`.
- **Layout** — a one-sentence structural thesis plus an ASCII wireframe. Compare
  two or three before choosing. See `layout.md`.
- **Signature** — the single element this design will be remembered by. One.

## Spend your boldness in one place

Let the signature be the one memorable thing, and keep everything around it quiet
and disciplined. Match complexity to the vision: maximalist directions need
elaborate execution, minimal directions need precision in spacing, type and
detail. Elegance is executing the chosen vision well, not choosing a safe vision.

Not taking a risk is itself a risk. But before presenting, do the Chanel pass:
look at it once more and remove one accessory.

## Options on a canvas

When a direction decision is genuinely open, offer 2–4 candidates, each exploring
an axis you can *name* ("Warm editorial" vs "Dense data-first"). Five shades of
one aesthetic is no choice at all.

- Give each option an honest motivation **and its main tradeoff**. A set where
  only your favorite gets a case made for it is a rigged vote.
- Decision fidelity is not deliverable fidelity — low-fi sketches are enough to
  pick a direction.
- Keep option identities stable across turns. "Option B" stays "Option B"; never
  renumber or rename.
- When one is picked, build the final into the main artboard, move or delete the
  unchosen sketches, and title the work after the design, never "…Directions".

When the direction is already settled and the user wants variations to keep, give
three or more across different dimensions — by-the-book beside novel
interactions, layouts, metaphors and styles, basic first and more adventurous as
you go. Remix the visual DNA: scale, fills, texture, rhythm, layering, type. The
goal is atomic variations to mix and match, not one perfect option.

For early exploration, wireframe instead: breadth over polish, 3–5 distinctly
different approaches per idea, simple shapes and minimal color so the focus stays
on structure and flow.

## Calibration: what AI design converges on

Right now generated design clusters around five looks:

1. warm cream background (near `#F4F1EA`), high-contrast serif display, terracotta accent;
2. near-black background with one bright acid-green or vermilion accent;
3. broadsheet layout — hairline rules, zero border-radius, dense newspaper columns;
4. the SaaS card kit — identical rounded cards, one radius on everything, the same
   soft gray shadow under each, gradient washes as decoration;
5. template chrome — an all-caps tracked eyebrow over every heading, meta strings
   joined with middle dots, monospace micro-labels, a "→" after every link.

All of them are legitimate *for some briefs*. They are defaults rather than
choices, and they appear regardless of subject. Where the brief pins a direction,
follow it exactly, including when it asks for one of these. Where it leaves an
axis free, don't spend that freedom on a default.

Vary across generations. Never converge on the same fonts, palette and aesthetic
you produced last time.

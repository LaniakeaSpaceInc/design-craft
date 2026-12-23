# Motion

Use motion to explain state, relationship and hierarchy, or to create one authored
moment the surface has earned. Decoration without purpose is animation debt — and
scattered effects are the single clearest tell of a generated design.

## Decide whether it moves at all

Animate only where motion would acknowledge an action, make a state change or
spatial relationship legible, preserve continuity through navigation or layout
change, direct attention at a meaningful moment, or embody the committed world.
Do not animate a static area merely because it exists.

Then check how often the person will see it. Frequency overrules taste:

| Seen | Motion |
|---|---|
| 100+ times a day, or triggered from the keyboard | none — it only adds delay |
| tens of times a day | press and color feedback, nothing that travels |
| occasionally (modal, drawer, toast) | the standard values below |
| rarely or once (first run, milestone) | room for the focal moment |

## One focal moment

An orchestrated moment lands harder than scattered micro-interactions. The focal
moment must come from *this* product and *this* concept — a generic fade-and-rise,
hover lift, parallax layer or scroll reveal is not a thesis. And the same entrance
applied identically to every section is the absence of a thesis.

## Timing and easing

Define durations and curves once as tokens and use them everywhere; two popovers
that open at different speeds read as two products. An existing product's motion
tokens win over the values here.

| What moves | Duration |
|---|---|
| button press | 100–160ms |
| tooltip, small popover | 125–200ms |
| dropdown, select | 150–250ms |
| modal, drawer, layout change | 200–400ms |
| deliberately authored focal entrance | 500–800ms |

| Kind of movement | Curve |
|---|---|
| entering or leaving | strong ease-out, `cubic-bezier(0.16, 1, 0.3, 1)` |
| traveling or morphing on screen | strong ease-in-out, `cubic-bezier(0.77, 0, 0.175, 1)` |
| hover and color change | `ease` |
| constant motion | `linear` |

Exit faster than entrance. Never `ease-in` on UI: it starts slow, exactly when the
person is watching for a response. Never bounce or elastic by reflex.

## Press and hover

- **Press:** `scale(0.97)` on `:active`. A control that does not react to the press
  feels broken even when the action is fast.
- **Hover:** put hover motion inside `@media (hover: hover) and (pointer: fine)`;
  on touch it sticks after the tap.

## Gestures

- The element tracks the finger 1:1; on release, a spring inherits the velocity.
  Springs belong here because they can be caught and redirected mid-flight. Keep
  bounce at 0–0.2.
- Judge a swipe by velocity as well as distance: a quick flick (above ~0.11px/ms)
  dismisses even when it was short.
- Past a boundary, resist progressively instead of stopping dead.

## Rules that do not bend

- Transform and opacity are reliable foundations, not the whole palette: blur,
  `backdrop-filter`, `clip-path`, mask and shadow belong to it too when they stay
  smooth. Never casually animate `width`, `height`, `top`, `left` or margins — use
  FLIP, transforms or grid techniques.
- Never `transition: all` — list properties explicitly.
- Set a correct `transform-origin`: the trigger's edge for a popover or menu, the
  center for a modal.
- Content is visible in the default state, so a failed script never hides the page.
- Every animation has a `prefers-reduced-motion` path with an *intentional*
  alternative: remove spatial movement, keep the opacity, color and state
  transitions that carry meaning. Reduced motion means fewer and gentler, not none.
- Motion is interruptible and behaves correctly on repeat. Use transitions for
  anything that can be retriggered quickly; keyframes restart from zero.
- Any non-essential loop stops when offscreen or hidden. Autoplaying motion longer
  than 5s alongside other content needs a pause, stop or hide control.
- Bound blur, filter, shadow and canvas work to isolated regions. Apply
  `will-change` only during a known animation.
- Prefer CSS over the Web Animations API over a JavaScript library. Do not add a
  dependency for an effect the existing stack expresses cleanly.

## Verify

Removing an animation should lose meaning or authored character — not merely
decoration. If nothing is lost, it was debt.

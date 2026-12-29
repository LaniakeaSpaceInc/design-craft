# Motion

Use motion to answer an action, to explain a change of state or place, or for the one moment the
page is remembered by. If nothing would be lost without it, leave it out.

## How often will they see it

| Seen | Motion |
|---|---|
| a hundred times a day, or started from the keyboard | none, it only adds delay |
| tens of times a day | press and color feedback, nothing travels |
| now and then: a dialog, a drawer, a toast | the values below |
| once: first run, a milestone, the opening of a page | the one memorable moment |

Take that moment from the subject and the idea of the page. The same fade on every section does
not count.

## Values

Use the product's own motion tokens if it has them. Otherwise set these once as tokens.

| What moves | Duration |
|---|---|
| button press | 100-160ms |
| tooltip, small popover | 125-200ms |
| dropdown, select | 150-250ms |
| dialog, drawer, layout change | 200-500ms, by the distance covered |
| memorable moment | 500-800ms |

| Movement | Curve |
|---|---|
| entering or leaving | `cubic-bezier(0.16, 1, 0.3, 1)` |
| traveling or changing shape on screen | `cubic-bezier(0.77, 0, 0.175, 1)` |
| hover and color | `ease` |
| constant | `linear` |

Exits are faster than entrances. `ease-in` feels late on interface elements, because it starts
slowest when the person is watching. Use bounce only for something the hand threw.

## Mechanics

- Press: `scale(0.97)` on `:active`. Hover motion goes inside
  `@media (hover: hover) and (pointer: fine)`.
- Enter from about `scale(0.95)` with opacity, never from `scale(0)`. A popover grows from its
  trigger (`transform-origin`), a dialog from its center.
- Animate transform and opacity. Blur, clip-path and masks are fine while they stay smooth.
  Width, height and margins usually stutter.
- Use transitions for anything that can be triggered again halfway. Keyframes restart.
- `prefers-reduced-motion` keeps opacity, color and state changes and drops the travel. Check
  scripts as well as CSS.
- Loops stop when off screen. Anything that plays by itself for more than five seconds has a
  pause control.

## Gestures

- The element follows the finger one to one, and a spring inherits its speed on release.
- Dismiss on distance or on speed. Take the speed of the last movement, and count it only if it
  points toward the exit. A flick back returns the element, and so does a canceled touch.
- Past a limit, resist more and more instead of stopping dead.
- Every gesture has a button and a key that do the same.

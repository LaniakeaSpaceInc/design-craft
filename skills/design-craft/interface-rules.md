# Interface rules

The mechanical floor for anything interactive — a prototype with working controls,
a component, real shipped UI. None of these are aesthetic choices; they are the
things that make a beautiful design also work. Static mockups can skip the
hydration and performance sections, but the rest still applies to what they draw.

Shadows, borders and radii live in `craft-floor.md`; contrast, theming and chart
palettes live in `color.md`.

## Keyboard and focus

- Full keyboard support, following the WAI-ARIA Authoring Practices patterns.
- Visible, unobscured focus rings via `:focus-visible`; group with `:focus-within`.
  Sticky headers and footers never cover the focused element.
- Never remove an outline without providing a visible alternative.
- A modal moves focus inside on open, keeps it there, closes on Escape, and returns
  focus to whatever opened it.
- Add `scroll-margin-top` to headings; include a "Skip to content" link.

## Targets and input

- Hit targets ≥ 24px for a mouse, ≥ 44px for touch. When the visible mark is
  smaller, grow the hit area rather than the icon. Links inside a sentence are exempt.
- Put the next action where the person already is: submit right after the last
  field, a contextual menu beside its trigger, not across the screen.
- Frequent and primary actions get the larger target; icon and label are one target.
- Keep destructive actions apart from frequent ones, and leave space between
  neighbors so a near miss does nothing.
- Screen edges and corners are easy to hit with a mouse. They give touch no such
  advantage; on phones keep frequent actions within thumb reach.
- Mobile inputs at ≥ 16px font-size, or iOS auto-zooms on focus.
- Never disable browser zoom.
- `touch-action: manipulation` to kill the double-tap zoom delay.

## Choices

- Reduce what must be compared at once: a sensible default, one recommended option,
  advanced settings behind a clear disclosure.
- Never hide main navigation or a needed option just to make a list shorter. Fix a
  long list with grouping, an order people can predict (frequency, alphabet, time)
  and search. No fixed item count is the right one.
- Show, don't make people remember: keep current selections, recent values and
  earlier answers visible where they are needed.
- Let the system absorb the complexity it can — infer, prefill, accept any format —
  and keep visible what the person must genuinely decide.
- Standard controls behave the way they do everywhere else. Spend novelty elsewhere.

## Response time

| Wait | What the interface does |
|---|---|
| up to 0.1s | shows the result; no indicator |
| 0.1–1s | acknowledges the action at once; no more is needed |
| over 1s | shows a working state that names the operation |
| over 10s | shows real progress and a way to cancel, or lets the person leave |

- Respond visibly to every input within 200ms, even when the work takes longer (INP,
  75th percentile in the field).
- Mutations (`POST`/`PATCH`/`DELETE`) target under 500ms.
- Delay a spinner or skeleton by ~150–300ms so fast responses never flash one; once
  shown, keep it ~300–500ms so it does not flicker.

These are waiting limits, not animation durations; those are in `motion.md`.

## Forms

- Every control has a real `<label>`; checkboxes and radios have no dead zones — the
  label is part of the target.
- Correct `type`, `inputmode` and `autocomplete`, so the right keyboard and autofill
  appear. Compatible with password managers and 2FA.
- Inputs survive hydration without losing focus or values.
- Never block pasting into a text input — including one-time codes.
- Enter submits a focused input; Cmd/Ctrl+Enter submits a textarea.
- Keep submit enabled until the request actually begins, then disable it while in
  flight. Send an idempotency key so a retry cannot duplicate the action.
- Loading buttons show a spinner and keep their original label.
- Accept free text and validate afterwards rather than blocking input as it is typed.
- Show validation errors inline, next to the field they belong to; on submit, focus
  the first one.
- Trim whitespace from submitted values.
- Warn before navigation that would lose unsaved changes.
- Autofocus on desktop when there is a single primary input; rarely on mobile.

## State and navigation

- The URL reflects state: deep-link filters, tabs, pagination, expanded panels.
- Back and Forward restore scroll position.
- Navigation uses real link elements so modifier-clicks work. Never a `div` with an
  `onClick` for navigation.

## Feedback

- Optimistic UI only where success is likely and failure is reversible: reconcile on
  response, and on failure roll back and say so. Never for payments or anything that
  cannot be undone.
- Prevent the error before explaining it: safe defaults, impossible options
  unavailable with the reason shown, consequences visible before commitment.
- Confirm destructive actions, or provide an Undo window.
- Toasts and validation messages announce through a polite `aria-live` region.
- An ellipsis marks an option that opens a follow-up, and a loading state.

## Touch, drag and tooltips

- Clear visual affordances on anything that can be dragged or swiped.
- Delay the first tooltip; subsequent peers appear instantly.
- `overscroll-behavior: contain` inside modals and drawers.
- Disable text selection during a drag.
- Every gesture has a tap/click and keyboard alternative.

## Content and accessibility

- Inline help first; tooltips last.
- Skeletons mirror the final content, so nothing shifts when it arrives.
- The page title matches the current context.
- Always provide a recovery path. No dead ends.
- Design for empty, sparse, dense and error states — all four.
- Redundant status cues beyond color alone.
- Accessible names exist even where there is no visible label; decorative elements
  are `aria-hidden`.
- Prefer native semantics before reaching for ARIA.
- Media carries captions, transcripts or descriptions as applicable.
- Design for user-generated content of wildly varying length.

## Content handling

- Text containers handle long content with truncation or line clamping.
- Flex children need `min-w-0` before truncation can work.
- Handle the empty case so the UI does not break.

## Performance

- Virtualize lists beyond ~50 items.
- Preload above-the-fold images; lazy-load the rest.
- Explicit image dimensions to prevent layout shift.
- `<link rel="preconnect">` for CDN domains; preload critical fonts with
  `font-display: swap`.
- Video elements instead of animated GIFs; provide alternatives.
- Prefer uncontrolled inputs over controlled ones.
- Batch layout reads and writes to avoid reflow. Track and minimize re-renders.
- Profile with CPU and network throttling, extensions disabled. Test iOS Low Power
  Mode and macOS Safari.

## Native controls and hydration

- Explicit `background-color` and `color` on native `select` elements, or Windows
  dark mode breaks their contrast.
- An input with a `value` attribute needs an `onChange` handler, or use
  `defaultValue`.
- Guard date and time rendering against hydration mismatches.

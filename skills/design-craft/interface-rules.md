# Interface rules

For anything with controls, forms, live data or navigation. You already label fields and use
real buttons. These are the points that still get missed.

## Keyboard and focus

- Menus, tabs, dialogs and comboboxes follow the ARIA Authoring Practices pattern for that
  widget.
- A dialog takes focus when it opens, keeps Tab inside, closes on Escape and gives focus back
  to whatever opened it.
- The focus ring is visible and never hidden under a sticky bar. Anchor targets get
  `scroll-margin-top`.
- A closed layer that stays in the page is `visibility: hidden`. Otherwise it still catches
  clicks and Tab.

## Targets

- Targets are at least 24 by 24 CSS px (WCAG 2.2 AA), and 44px where people use a thumb.
  Enlarge the area that reacts and leave the icon as it is. Links inside a sentence are exempt.
- The next action sits where the person already is: submit after the last field, a menu beside
  its trigger. Destructive actions stand apart from frequent ones.
- On phones, inputs are 16px or more. Below that, iOS zooms in on focus.

## Choices

- Reduce what people compare at once. Offer a sensible default and one recommended option, and
  put advanced settings behind a plain label. Never hide main navigation or a needed option to
  look simple.
- Long lists get groups, a predictable order and search.
- Current selections and earlier answers stay in view. Prefill whatever the system can know.
- Standard controls behave the way they do everywhere else.

## Data

- Figures compared down a column align right with equal decimals, and so does their header.
- A stale or missing reading looks stale or missing, with the time it was last known.
- Charts label their lines directly, start bars at zero and keep one color per thing across
  the page.
- "Nothing yet", "nothing matches", "no access" and "failed to load" are different states with
  different next steps.
- The longest real value still fits. It wraps, or it is cut and the full text is one step away.
  Flex children need `min-width: 0` for that.

## Forms

- State the format or condition beside the field, before the error. Accept any reasonable
  format, and check it afterwards instead of on every keystroke.
- Put each error next to its field and move focus to the first one. Say what happened, why if
  that is known, and how to put it right. Never start with a code.
- Submit stays enabled until the request starts, then shows it is working and keeps its label.
  A second press cannot send twice.
- Enter submits from the only field or the last one. In a textarea it is Cmd or Ctrl+Enter.
- Warn before typed work is lost.

## Waiting and results

- Acknowledge the press at once. Show a loader only if the wait passes 150-300ms, and then keep
  it for 300-500ms so it does not flash. Past one second, name the operation. Past ten, show
  progress and a way to leave or cancel.
- A skeleton has the shape of what replaces it.
- Show success before the server answers only where it is likely and can be undone, never for
  payments or deletion.
- For destructive actions, undo is better than a question. If you must ask, the button names the
  object and the result.
- Toasts and validation are announced in a polite live region.

## Browser details

- The URL holds filters, tabs and pages, and Back returns to the same place.
- The first tooltip waits and its neighbors open at once. No tooltip holds the only copy of
  something people need.
- Modals and drawers use `overscroll-behavior: contain`.
- A native `select` gets its own background and text color, or Windows dark mode breaks it.

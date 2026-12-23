# Designing on a Claude Design canvas

On a Claude Design canvas every artboard is a separate `.dc.html` file, and the
person you hand it to keeps working on it: they click an element, restyle it in a
side panel, retype a headline. So the markup is part of the deliverable. A design
that looks right but falls apart on the first edit is unfinished.

If the canvas ships its own format instructions, read them first: they win over
this file on anything mechanical.

## One artboard per frame

- Give every screen, page or variant its own artboard. Do not stack several screens
  inside one file.
- A component that other artboards import also shows up on the canvas. Place it on
  purpose, for example in a row under the main frames.
- State does not travel between artboards: a theme toggle on the desktop frame leaves
  the mobile frame alone. Links can join artboards into a flow, but a flow that
  shares state belongs in one artboard.
- Leave room for the labels above each frame: at least 80px between neighbors in a
  row and 120px between rows.
- A frame is a window, not a scaler. Content larger than the frame gets cut off or
  scrolls, so size the frame to the content. Usual starting points: phone 390×844,
  desktop 1440×900.

## Markup that survives editing

- Put styles a person may want to change **inline on the element**; that is where the
  side panel looks. Keep the helmet stylesheet for page-level rules: `body`,
  `@font-face`, link colors.
- Space siblings with flex or grid and `gap`. Margins and stray whitespace break as
  soon as someone reorders, deletes or duplicates an item. Plain inline flow is only
  for running text.
- Write equal columns as `repeat(N, minmax(0, 1fr))`, which the panel can read back as
  a column count.
- Set `a` and `a:hover` colors even when the design has no links yet, or the first one
  someone adds turns browser blue.
- Leave page-wide keyboard shortcuts out of the design; they collide with the
  editor's own, undo included.

## Copy is text, not a knob

- Type labels and body copy straight into the markup, so they can be edited in place.
  Text that arrives through a binding cannot.
- Expose a control only for something that changes the design broadly: theme, density,
  a variant, an item count, the accent, the spacing scale. Keep the list short.
- A color used once needs no control; people restyle that element directly.

## Fonts

- Google Fonts load through a `<link>` in the helmet block; no other font host does.
  Any other face is uploaded to the canvas, then named in a helmet `@font-face` by
  the URL the upload returns. Never a `data:` URI.
- An export may render the fallback instead of the webfont. Choose fallbacks with
  close metrics, and size headlines with ~10% slack so an export does not clip.
- One to three families, chosen as in `typography.md`.

## Images and icons

- Upload each image and use the returned URL verbatim, in `<img src>` or in a
  `url()` inside the helmet style. Never a `data:` URI or a bare filename.
- No upload available, or a photo only the user has? Leave a labelled picture slot
  with a fixed size or aspect ratio, and say so.
- Icons are inline SVG in one stroke weight and one grid (16, 20 or 24px). No emoji,
  no dingbats.
- An honest placeholder beats a poor imitation of a missing logo or asset.

## Scale floors

- Touch targets in phone and tablet mockups: never below 44px. Desktop mockups
  follow `interface-rules.md`, or the existing product's control heights.
- Print is laid out at 96px to the inch: Letter 816×1056, A4 794×1123, A5 559×794,
  Tabloid 1056×1632. Reading copy starts at 12pt, which is 16px; captions and legal
  lines may go down to 9pt, 12px.
- Size type for the distance it is read from. A poster is not a page.

## Print pagination

- Designed pages — poster, flyer, brochure, one-pager — are one fixed artboard per
  printed page. Whatever passes the edge is lost, so budget the height first.
- Running documents — memo, report — are one flowing artboard that the export splits
  into pages.
- Canvas pages separate bodies of work, such as two versions or a flow and its
  components. They are not sheets of paper.

## No fake chrome

Leave out painted status bars and on-screen keyboards. A real device draws its own
over the layout, and a fake beside the real one looks broken.

## Charts

Inside the plot, charting conventions decide marks, figure type and series color; give
series colors as literal hex values rather than CSS variables. Everything around the
plot — spacing, labels, framing, how its palette sits with the page — follows this
skill.

## Before you hand it over

The person may see the canvas before you do, so check by calculation:

- Add up heights, gaps and padding against the frame and keep ~5% spare. Extra space
  shows the artboard background, so set one; clipped content is the worse failure.
- Walk through the design at phone width and fix wrapped headlines, squeezed grids and
  text that has become too small.
- Report in a sentence or two: what you made, what you assumed, what is still a
  placeholder. Skip how the editor works.

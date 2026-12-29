# Claude Design canvas

For work on a Claude Design canvas, where every artboard is a `.dc.html` file. The person goes on
editing it by hand: they click an element, restyle it in a panel, retype a headline. When the
canvas shows its own format instructions, follow them over this file.

*Written from the documentation of the format, read in December 2026. None of it has been
checked by rendering or exporting a canvas.*

## Before drawing

- If the direction is open and the person can answer, show two to four rough sketches as
  separate artboards, each built on a different idea, each with its strong point and its cost
  in a line. Rough is enough to choose from. Keep their names stable, and once one is picked
  build it properly and clear the rest away.
- If nobody answers, build one direction to the end.

## Artboards

- One artboard for every screen, page or variant. State does not pass between artboards, so a
  flow that shares state lives in one.
- Leave 80px between neighbors in a row and 120px between rows for the frame labels.
- A frame does not scale what is inside it; whatever is larger is cut off. Phone 390x844,
  working screen 1440x900, web page 1280-1440 wide and as tall as its content.
- A web page also needs `"expand": "fill"` in its settings and a fluid root: no fixed width, no
  height in `%`, and `vh` only on a root that is exactly one screen.
- Its grids collapse by themselves with
  `repeat(auto-fit, minmax(min(280px, 100%), 1fr))`. `repeat(3, minmax(0, 1fr))` stays three
  columns on a phone; keep that form for fixed frames.

## Markup that survives editing

- Styles a person may want to change are inline on the element, where the panel finds them.
  The helmet block holds page rules only: fonts, `body`, link colors.
- Siblings are spaced by flex or grid with `gap`, so reordering and deleting do not break the
  spacing.
- Copy is typed into the markup. Text that arrives through a hole `{{ }}` cannot be edited in
  place. A hole only looks up a value. It does not compute one.
- Close every element and quote every attribute; mistakes fail without a message.
- Set `a` and `a:hover` even when there are no links yet. Style the link itself instead of
  putting a button inside it.
- Expose few controls, and only for what changes the whole design: theme, density, accent.
- Leave out page-wide keyboard shortcuts; they collide with the editor's.

## Fonts, pictures, movement

- Google Fonts load through a `<link>` in the helmet. Any other face is uploaded and named in
  `@font-face` by the URL that comes back. No `data:` URIs, for fonts or pictures.
- A picture only the client has gets a slot: an element with `data-picture-slot`, a label and
  its size inline, never inside a loop or an imported component.
- An animated element carries its finished look in its own style and its start in `from`, so
  stills and exports show the design. Scripts honor reduced motion too.
- Do not draw status bars or keyboards. The device draws its own.

## Print from a canvas

Sizes and type are in `print.md`. A designed sheet is one fixed artboard per printed page. A
running document is one artboard with `print: "flow"`, a `paper` and no fixed height; the
export breaks it into pages.

## Handing over

Look at the canvas if anything lets you see it. If nothing does, add up heights, gaps and
padding against each frame, check the phone width by reading the CSS, and leave extra room where
text might be cut.

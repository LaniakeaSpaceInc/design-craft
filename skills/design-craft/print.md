# Print

Posters, flyers, brochures and one-pagers, on a canvas or as an HTML file for PDF.

## Size type by distance

Before drawing, decide where the reader stands. Allow about 20pt of type for every meter. People
read a wall poster from two meters, so the date, the time, the price, the place and the address
are 40pt or more. Posters usually fail here, with a huge title, a picture and the facts at
footnote size.

- One thing works from across the room. People look for who, when and where next, so put those
  close to it. Details come last.
- On a page held in the hand, running text is at least 12pt, which is 16px. Captions may be a
  step smaller. A price or a condition someone agrees to may not.
- Keep a date next to what happens on it. Empty space between the two makes them look unrelated.

## Sheets

At 96px to the inch: Letter 816x1056, A4 794x1123, A5 559x794, A3 1123x1587, A2 1587x2245,
Legal 816x1344, Tabloid 1056x1632.

- Backgrounds run to the edge. Type and marks stay 40px or more inside it, 72px around running
  text.
- One page is one box with a fixed size, and nothing flows on to a second one. Add up the
  heights before styling.
- In an HTML file set `@page { size: 420mm 594mm; margin: 0 }` with the real sheet and
  `print-color-adjust: exact`. Export the PDF, look at it, and check that no empty second page
  follows.
- People also open the file on a screen. Show the whole sheet there.
- A two-sided flyer is two pages. A trifold is two pages of three panels. The outside, from the
  left, is the inside flap, the back and the front cover. The inside is one spread.
- Nobody can click a printed page. Write the address out, short enough to type.

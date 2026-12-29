# Attribution

`design-craft` merges four open sources with rules of its own into one skill, for Claude Design
canvases and for web, product and print design elsewhere. Every file here differs from its
source. The rules are restated in this project's words, regrouped and shortened.

| Source | Author | License | Read at | What was taken |
|---|---|---|---|---|
| [frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) | Anthropic | Apache-2.0 | `41bbe19` | Grounding choices in the subject, a short plan of color, type and layout checked against the generic answer before any code, one bold place with quiet around it, most of the default looks named in `craft-floor.md`, writing for the reader |
| [Impeccable](https://github.com/pbakaus/impeccable) | Paul Bakaus | Apache-2.0 | `98b3a9d` | A craft floor read right before markup, the jobs a page can have, light or dark chosen by the scene of use, the named passes and what each one covers, the ease-out curve |
| [Web Interface Guidelines](https://github.com/vercel-labs/web-interface-guidelines) | Vercel Labs | MIT | `434b7f9` | Most of `interface-rules.md`: keyboard and focus, targets, forms, waiting, browser details |
| [skills](https://github.com/emilkowalski/skills) | Emil Kowalski | MIT | `3ee2f06` | Most of `motion.md`: how often a motion is seen, durations, the in-out curve, press scale, how a swipe is judged |

## Facts and numbers from elsewhere

Only the fact was taken, never the wording.

- Contrast, target size and the five-second limit on moving content:
  [WCAG 2.2](https://www.w3.org/TR/WCAG22/).
- Distance and size of targets, and the one- and ten-second limits of waiting: Nielsen Norman
  Group on [Fitts's law](https://www.nngroup.com/articles/fitts-law/) and
  [response times](https://www.nngroup.com/articles/response-times-3-important-limits/).
- 45-75 characters a line: Bringhurst, as applied to the web by
  [Richard Rutter](http://webtypography.net/2.1.2).
- 12pt for text in the hand:
  [GOV.UK](https://www.gov.uk/government/publications/inclusive-communication/accessible-communication-formats).
- About 20pt for every meter of distance: worked out from the tables of
  [NTU Library](https://libguides.ntu.edu.sg/posterdesign/text-fonts) (30pt at 1.8 m, 48pt at
  3 m, 72pt at 4.2 m) and the
  [Knight ADRC](https://knightadrc.wustl.edu/professionals-clinicians/poster-printing/fonts-posters/)
  (32pt at 1.5 m, 160pt at 7.5 m).
- Bars that start at zero:
  [Office for National Statistics](https://service-manual.ons.gov.uk/data-visualisation/guidance/axes-and-gridlines).
- How the canvas format of Claude Design works, and the margins in `print.md`: Anthropic's
  documentation of that format, read in December 2026. `canvas.md` has not been checked by
  rendering.

Left out on purpose: the "400ms Doherty threshold", a figure that does not appear in the 1982 IBM
article it is credited to, and "7±2 items" as a limit for menus, which describes working memory
and not visible lists.

## Licenses

`design-craft` is distributed under Apache-2.0; see `LICENSE.txt`.

Adapted from Apache-2.0 work: `frontend-design` (Anthropic) and Impeccable (Copyright
2025 Paul Bakaus).

Adapted from MIT-licensed work, under the notice below:

- Web Interface Guidelines, Copyright (c) 2025 Vercel Labs
- skills, Copyright (c) 2026 Emil Kowalski

> Permission is hereby granted, free of charge, to any person obtaining a copy of this
> software and associated documentation files (the "Software"), to deal in the Software
> without restriction, including without limitation the rights to use, copy, modify,
> merge, publish, distribute, sublicense, and/or sell copies of the Software, and to
> permit persons to whom the Software is furnished to do so, subject to the following
> conditions:
>
> The above copyright notice and this permission notice shall be included in all copies
> or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED,
> INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A
> PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT
> HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF
> CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE
> OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

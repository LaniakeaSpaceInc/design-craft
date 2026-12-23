# Attribution

`design-craft` is an adaptation that merges four upstream sources into one skill
sized for Claude Design (multi-artboard `.dc.html` canvases) and for general
frontend design work. Every file here has been modified from its source.

| Source | Author | License | What was taken |
|---|---|---|---|
| [frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) skill | Anthropic | Apache-2.0 | The studio stance, grounding in a subject, the token-system + self-critique process, the AI-default calibration, and the writing-in-design guidance |
| [Impeccable](https://github.com/pbakaus/impeccable) | Paul Bakaus | Apache-2.0 | The craft floor and refuse list, visitor modes, and the refinement passes (bolder / quieter / distill / polish / delight), plus the typography, color and layout method |
| [Web Interface Guidelines](https://github.com/vercel-labs/web-interface-guidelines) | Vercel Labs | MIT | The mechanical interface floor: keyboard, forms, state, feedback, touch, performance, hydration, theming |
| [skills](https://github.com/emilkowalski/skills) | Emil Kowalski | MIT | Motion values: frequency rule, press scale, durations, curves, swipe velocity |

## What was changed

- **Collapsed to one skill** with progressive-disclosure references, instead of a
  23-command tool with scripts, hooks and a browser detector. None of Impeccable's
  runtime tooling (`detect.mjs`, hooks, live mode, `PRODUCT.md`/`DESIGN.md`
  artifacts) survives — it cannot run inside Claude Design.
- **Added `canvas.md`**: how the artboard model, the direct-manipulation editor, font
  and image loading, export and print pagination change authoring decisions. The facts
  about the format come from Anthropic's Claude Design; the wording is this project's.
- **Vercel's guidelines were re-scoped**: the list is presented as the floor for
  interactive work, with a note that static mockups skip the hydration and
  performance sections.
- **Overlaps were deduplicated** rather than concatenated. Where the sources
  disagreed in emphasis, the stricter rule was kept (for example: an eyebrow
  above a heading needs an explicit request, not just a fitting brief).
- **Added target distance, choice and response-time rules** to `interface-rules.md`,
  paraphrased from Nielsen Norman Group on
  [Fitts's law](https://www.nngroup.com/articles/fitts-law/) and
  [response times](https://www.nngroup.com/articles/response-times-3-important-limits/),
  and from web.dev on [INP](https://web.dev/articles/inp).
- **Left out on purpose:** the "400ms Doherty threshold" (the figure does not appear
  in the text of the 1982 IBM article it is credited to) and "7±2 items" as a menu
  limit (it describes working memory, not visible lists).

## Licenses

`design-craft` is distributed under Apache-2.0; see `LICENSE.txt`.

Adapted from Apache-2.0 work: `frontend-design` (Anthropic) and Impeccable (Copyright
2025 Paul Bakaus).

Adapted from MIT-licensed work, under the notice below:

- Web Interface Guidelines — Copyright (c) 2025 Vercel Labs
- skills — Copyright (c) 2026 Emil Kowalski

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

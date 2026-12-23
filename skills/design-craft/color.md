# Color

Color is hierarchy, meaning and atmosphere — not a set of swatches. Decoration
with no relationship to hierarchy, state, content or the committed world is not a
color strategy.

## By visitor mode

- **Persuade / Experience** — color may carry the voice and own large regions when
  the world calls for it.
- **Operate / Read** — color primarily encodes action, selection, status,
  wayfinding and reading hierarchy. Rarity is what gives an accent its force.

## Build roles, not swatches

Name the intended emotional temperature, dominant relationship, contrast range and
dosage before editing. Then define:

- canvas and elevated surfaces;
- primary and secondary text;
- action, focus and selection;
- borders and separators;
- success, warning, error, information;
- data categories or scales, when needed.

Where a token system exists, define primitive values and semantic tokens. A theme
change should remap semantic roles, not rewrite components.

## Choosing values

- Prefer **OKLCH** for new web palettes: lightness and chroma adjust predictably.
- Pick hue from product meaning and the visual direction — never from a default
  category association ("fintech blue", "health green").
- Foreground and background carry a temperature. Keep whites and blacks subtly
  toned; never let a white exceed ~0.02 chroma.
- Zero to two accents. All accents share the same chroma and lightness and vary
  only in hue — that is what makes them read as one family.
- Inside an existing brand, prefer its colors. If they are too restrictive, derive
  harmonious neighbors in OKLCH rather than inventing new colors from scratch.
- When deriving a ramp, vary lightness **and reduce chroma near white and black**.
  Do not keep high chroma at extreme lightness just to make the math uniform.

## Applying it

- Let the strongest color own a deliberate region or role instead of scattering
  tiny accents.
- Keep the primary action easy to find. Do not spend its color on decoration.
- Tint neutrals only when the brand hue genuinely creates cohesion. Neutral gray
  is a valid choice when it serves the world; warm- or cool-tinted grays add depth
  without loudness.
- **Never gray on color.** Secondary text on a colored surface derives from that
  surface's hue or from the foreground, or uses transparency.
- Keep semantic meanings consistent, but respect platform and domain conventions
  rather than assuming fixed hues.
- In dark mode, compose surface elevation and contrast explicitly. Never
  mechanically invert the light theme. Set `color-scheme: dark` on the root and a
  `<meta name="theme-color">` matching the page background so browser chrome
  agrees.
- Prefer explicit colors over chains of translucent overlays — alpha makes
  contrast context-dependent.
- Avoid dark gradient banding; use a background image where the gradient is large.

## Contrast and perception

| Content | Minimum |
|---|---|
| body text | 4.5:1 |
| large text (≥ 24px, or ≥ 19px bold) | 3:1 |
| controls, icons, focus indicators | 3:1 |

Prefer APCA over WCAG 2 where you can compute it, but never ship below the table.
Verify computed pairs — not eyesight — across interactive states, overlays, text
on images, disabled content, and both themes. Increase contrast on hover and
focus, don't decrease it.

Information carried by color also needs text, shape, iconography or position.
Simulate common color-vision deficiencies. For data, separate series by
**lightness, chroma, shape, label or pattern** so color is never the only code,
and use a color-blind-friendly categorical palette.

## Verify

- Every color has a stable role or a world-specific atmospheric purpose.
- Attention lands on the intended action, content or state.
- The palette holds up in quiet, dense, interactive, error and empty states.
- Light and dark are each composed, not derived by inversion.
- The result is recognizably *this* product, not a generic "colorful" treatment.

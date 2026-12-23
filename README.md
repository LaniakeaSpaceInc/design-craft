# design-craft

A design skill for Claude Code and other agents that read `SKILL.md`. It helps the
agent make deliberate choices about type, color, layout, motion and copy instead of
falling back on the look every generated page shares, and it holds the result to a
floor of accessibility and interaction rules.

It covers landing pages, product UI, dashboards, screen flows, print pieces and Claude
Design canvases.

## Install in Claude Code

```
git clone https://github.com/LaniakeaSpaceInc/design-craft.git
```

Then copy `skills/design-craft` into a skills directory:

- `~/.claude/skills/design-craft` — every project on this machine
- `.claude/skills/design-craft` — one project

To keep it in step with a clone, link it instead. From the repository root:

```bash
# macOS, Linux
ln -s "$PWD/skills/design-craft" ~/.claude/skills/design-craft
```

```powershell
# Windows; a junction needs no administrator rights
New-Item -ItemType Junction -Path "$env:USERPROFILE\.claude\skills\design-craft" -Target "$PWD\skills\design-craft"
```

## Install on claude.ai

Zip the `skills/design-craft` folder itself, so the archive contains
`design-craft/SKILL.md`, and upload it in the Skills settings. Code execution must be
enabled on the account. An uploaded copy does not update itself; upload again after a
change.

## Use

Ask for design work and the skill loads by itself, or call it with `/design-craft`:

```
/design-craft landing page for a small ceramics studio, one booking button
/design-craft audit the settings screen
/design-craft make the pricing section bolder
```

## What is inside

```
skills/design-craft/
├── SKILL.md            stance, non-negotiables, process, routing table
├── direction.md        brief → visual direction → token system → options
├── craft-floor.md      quality floor and refuse list, loaded before any markup
├── typography.md       faces, scale, measure, stress tests
├── color.md            OKLCH roles, theming, contrast
├── layout.md           structure, rhythm, responsive behavior
├── motion.md           when to animate, timing, press and hover, gestures
├── copy.md             interface text, errors, empty states, marketing copy
├── interface-rules.md  targets, choices, response time, forms, focus
├── passes.md           bolder · quieter · distill · polish · delight · audit
├── canvas.md           Claude Design artboards, fonts, export, print
├── ATTRIBUTION.md      sources, changes, third-party notices
└── LICENSE.txt
```

Only the `description` in `SKILL.md` is always in context. The rest of that file loads
when the skill is used, and each reference loads when the work touches it.

## Credits and license

Built on work by Anthropic, Paul Bakaus, Vercel Labs and Emil Kowalski;
[ATTRIBUTION.md](skills/design-craft/ATTRIBUTION.md) says what came from where. This is
an independent project, not affiliated with or endorsed by any of them.

Licensed under [Apache-2.0](LICENSE). The parts adapted from MIT-licensed work keep their
notices in ATTRIBUTION.md.

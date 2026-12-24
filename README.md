# design-craft

A design skill for Claude Code and other agents that read `SKILL.md`. It helps the
agent make deliberate choices about type, color, layout, motion and copy instead of
falling back on the look every generated page shares, and it holds the result to a
floor of accessibility and interaction rules.

It covers landing pages, product UI, dashboards, screen flows, print pieces and Claude
Design canvases.

## Install

Pick the app you use. In Claude Code and the Claude apps, updates are off until you switch
them on, so do both steps. Codex needs only the install.

If you copied the skill into `~/.claude/skills` or a project's `.claude/skills` earlier,
delete that copy first, or the skill loads twice.

### Claude Code

1. In a terminal (needs Claude Code 2.1.292 or later):

   ```
   claude plugin install design-craft --marketplace https://github.com/LaniakeaSpaceInc/design-craft.git
   ```

2. Start `claude`, open `/plugin` → **Marketplaces** → **design-craft** and turn on
   auto-update. If your app has no `/plugin` panel, paste this to Claude instead:

   > In `~/.claude/settings.json`, set `"autoUpdate": true` on the `design-craft` entry
   > of `extraKnownMarketplaces`, next to its `source`. Change nothing else.

Restart Claude Code or run `/reload-plugins` to load the skill. Later versions download
in the background, up to about ten minutes after the first message of a session, and load
the same way.

### Codex

In a terminal:

```
codex plugin marketplace add https://github.com/LaniakeaSpaceInc/design-craft.git
codex plugin add design-craft@design-craft
```

Codex checks for a new version each time it starts. To check by hand, run
`codex plugin marketplace upgrade`.

### Claude apps (chat and Cowork)

1. Open [claude.ai/customize/plugins](https://claude.ai/customize/plugins), choose
   **Add** → **Add marketplace**, enter `LaniakeaSpaceInc/design-craft`, then add the
   **design-craft** plugin.
2. Turn on **Sync automatically** for the marketplace.

Claude Code in a terminal signed in to the same account gets the plugin too.

## Use

Ask for design work and the skill loads by itself, or call it by name. In Claude Code the
command is `/design-craft:design-craft`:

```
/design-craft:design-craft landing page for a small ceramics studio, one booking button
/design-craft:design-craft audit the settings screen
/design-craft:design-craft make the pricing section bolder
```

## Work on the skill

Clone the repository and link the skill folder, so edits take effect at once. The link
replaces the plugin: do not install both. The command is then `/design-craft`.

```
git clone https://github.com/LaniakeaSpaceInc/design-craft.git
cd design-craft
```

```bash
# macOS, Linux
mkdir -p ~/.claude/skills
ln -s "$PWD/skills/design-craft" ~/.claude/skills/design-craft
```

```powershell
# Windows; a junction needs no administrator rights
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills" | Out-Null
New-Item -ItemType Junction -Path "$env:USERPROFILE\.claude\skills\design-craft" -Target "$PWD\skills\design-craft"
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

# AGENTS.md

`design-craft` is a design skill for AI coding agents, prepared for public release.

- The whole repository ships to users as the plugin, but only `skills/design-craft/`
  is loaded as the skill. Tests, notes and experiments stay out of that folder, and
  nothing large or private belongs in any tracked file.
- The names `design-craft` (marketplace, plugin, skill) are public; renaming one breaks
  installs. Leave `version` out of both manifests: the release tag is the only version.
- On the maintainer's machine `~/.claude/skills/design-craft` is a junction to the skill
  folder: edits take effect in every local Claude Code session at once. It replaces
  installing the plugin there; having both loads the skill twice. Do not move or rename
  the folder without re-pointing the junction.
- `playground/` is gitignored; use it for pages generated while trying the skill.
- Everything here becomes public, history included: no personal paths, emails, client
  names or client designs.
- Rules taken from another source are paraphrased and credited in
  `skills/design-craft/ATTRIBUTION.md`, after checking that its license allows it.
- State each rule in one reference file and point to it from the others. Copies drift.
- Numbers need a source or a measurement; popular "laws" often lack one.

## Measuring a change

A rule stays only if rendered pages are better with it. Test sessions are paid for. In December
2026 one page cost about $1.60 on Fable 5.2 and $0.30 on Sonnet 5.6, and one blind verdict cost
$0.11 to $0.25.

- Before the first run, name the question, count the runs and get the owner's yes to the sum.
  Stop when it is spent.
- Set aside the money for the final comparison first: no skill, `main` and the new version, on
  briefs nobody tuned against.
- Screen on the cheapest model with one run per brief, and drop versions that lose.
- Report what has been spent after every batch.

## Release

Pushing to `main` alone releases nothing: users get the tag that `ref` in
`.claude-plugin/marketplace.json` names. To release, for example, `v1.1.0`:

1. Set `ref` to `v1.1.0`, run `claude plugin validate .` and commit.
2. Tag that same commit: `git tag v1.1.0`.
3. Push both together: `git push --atomic origin main v1.1.0`. A `ref` whose tag is not
   on GitHub breaks installs.

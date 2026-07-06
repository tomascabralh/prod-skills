# Contributing

Read `docs/design-principles.md` first; PRs that violate an invariant
argue for changing the invariant, not around it.

## Skill format

Every skill is a directory under `skills/` with a `SKILL.md`; bulk detail
goes in `references/` files next to it.

Frontmatter (all three required):

```yaml
---
name: <kebab-case, matches the directory>
version: <semver; bump on any behavioral change so feedback maps to versions>
description: <what it does AND the phrases/contexts that should trigger
  it, written slightly pushy; agents under-trigger skills>
---
```

Body rules:

- Under 500 lines. Push detail into `references/` with clear pointers.
- Numbers, not adjectives. Tight ranges with failure modes at the edges.
- Craft skills speak MIDI/grid (beats, 16th positions, velocities,
  pitch numbers), never one MCP server's tool vocabulary. Tool names
  belong in `adapters/mcp-tools.md` and session-protocol only.
- Stock devices only in defaults; third-party plugins only as optional
  alternatives with a stock fallback.
- End with an `## Anti-patterns` section: concrete, detectable
  signatures of bad output.
- Every disputable number gets a source in a `references/` file or an
  explicit convention flag there. No copyrighted recreations, no
  artist-name presets.
- No emojis anywhere.

## The test requirement

No skill or genre pack merges without:

1. A test prompt in `tests/prompts.md`: start state, a substantive
   multi-step prompt, and assertions checkable in MIDI terms (note
   counts, velocity spreads, grid positions, call ordering).
2. A dry-run record in the current `tests/results-<version>.md`:
   pass/fail per assertion, and what you fixed when something failed.
   Fix the skill, not the test; correcting a test is legitimate only
   when it misencodes the skill, and the results file must say so.

## Genre packs

Use the template in `skills/genres/SKILL.md`. Hard rules:

- 60 lines or less, pure parameters, no prose paragraphs, no craft rules.
- Must include: BPM range + default, swing % + which roles swing, accent
  scheme, 16-step grid archetype, density overrides, bass style/register/
  length/interlock strategy, energy curve, exactly 3 detectable
  "sounds wrong" tells.
- If your genre needs a craft file changed, stop: file an issue about the
  missing genre-neutral parameter instead.
- Open a genre-pack-proposal issue before the PR if you want early
  feedback on the numbers.

## Session feedback

The most valuable contribution is a filled session-feedback issue after a
real production session: skills + versions used, MCP server, genre pack,
your three listen-protocol answers, and the one thing the agent got
wrong. Velocity bands and other convention-flagged numbers only get
revised from this evidence.

## Commits

Conventional Commits: `feat:`, `fix:`, `docs:`, `test:`, `chore:`.
Lowercase summaries, no attribution trailers.

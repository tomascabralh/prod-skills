# prod-skills

Agent Skills that turn any LLM agent connected to an Ableton MCP server
into a competent electronic music co-producer.

The MCP servers are the hands; this pack is the craft. Servers give an
agent tools like "create clip" and "add notes"; nothing tells it that
ghost notes sit at 40-50% of the main hit, that swing displaces only the
second 16th of each 8th pair, that the bass should end 0.05 beats before
the next kick, or that it should read back what it wrote before declaring
it done. That knowledge is this repo.

## What makes it different

- **Craft once, genres as data.** Groove, rhythm, arrangement and
  self-review are written once, genre-neutral. A genre is a ~50-line
  parameter pack (BPM, grid archetype, swing %, bass style, energy
  curve). Adding a genre never touches craft files.
- **Numbers, not adjectives.** "Velocity 100-112, spread of 8 or less,
  on grid" instead of "make the kick consistent". Disputable numbers are
  sourced (Roger Linn, peer-reviewed microtiming research, Attack
  Magazine, Sound On Sound) in `references/` files.
- **The agent knows it is deaf.** Before saying "done" it audits the
  MIDI it actually wrote (velocity variance, kick/bass collisions,
  phrase-boundary events), then asks you exactly three targeted
  questions instead of "do you like it?".
- **Measured, not just written.** Every skill ships a test prompt with
  checkable assertions (`tests/prompts.md`), dry-run results are recorded
  per version, and a session-feedback issue template feeds your ears back
  into versioned skill revisions. To our knowledge no other pack in this
  space evaluates itself at all.

## Skills

| Skill | What it covers |
|---|---|
| [session-protocol](skills/session-protocol/SKILL.md) | Read-before-write, shifting indices, additive note writes, naming, batching, pitch-range probing, destructive-op confirmation |
| [groove](skills/groove/SKILL.md) | Velocity architecture per drum role, swing math, ghost notes, systematic micro-shifts, density budgets, a robotic-vs-humanized worked example |
| [rhythm-grammar](skills/rhythm-grammar/SKILL.md) | Role separation, syncopation budgets, fills as phrase punctuation, four kick/bass interlock strategies |
| [arrangement-grammar](skills/arrangement-grammar/SKILL.md) | Phrase logic, energy as four parameters, section archetypes, transitions; Session and Arrangement view |
| [self-review](skills/self-review/SKILL.md) | Symbolic MIDI checks before "done", plus the 3-question listen protocol |
| [genres](skills/genres/SKILL.md) | Pack selector + template; packs: [house](skills/genres/references/house.md), [techno](skills/genres/references/techno.md) |

## Quickstart (Claude Code + ahujasid/ableton-mcp)

1. Set up an Ableton MCP server. For
   [ahujasid/ableton-mcp](https://github.com/ahujasid/ableton-mcp):
   install its Remote Script into Live, enable the AbletonMCP control
   surface, and add the server to your MCP config per its README.
2. Install the skills where your agent loads them. For Claude Code,
   copy the skill directories into your project (or `~/.claude/skills/`
   for all projects):

   ```bash
   git clone https://github.com/tomascabralh/prod-skills.git
   mkdir -p .claude/skills
   cp -R prod-skills/skills/* .claude/skills/
   cp -R prod-skills/adapters .claude/skills/session-protocol/
   ```

   The skills are plain markdown with `name`/`description` frontmatter;
   any agent runtime that supports Agent Skills (or just loads context
   files) can use them.
3. Open Live with a default set, start your agent, and try:

   > Make me a 4-bar house groove: drums and a bassline.

   You should see it read the session first, set a tempo in 120-128,
   name every track and clip it creates, write swung hats with real
   velocity structure, keep the bass off the kick, check its own output,
   and then ask you three specific questions. If it does not, that is a
   bug: file an issue.

## Supported MCP servers

Craft is server-neutral; tool names are mapped in
[adapters/mcp-tools.md](adapters/mcp-tools.md).

| Server | Status |
|---|---|
| [ahujasid/ableton-mcp](https://github.com/ahujasid/ableton-mcp) | Mapped from source (21 tools) |
| [nicholasbien/ableton-mcp-pro](https://github.com/nicholasbien/ableton-mcp-pro) | Mapped from README + source (~59 tools) |
| [uisato/ableton-mcp-extended](https://github.com/uisato/ableton-mcp-extended) | Approximate mapping; verify against your install |

## Give feedback (please)

The velocity bands and genre parameters are calibrated convention; they
get better only from real sessions. After you produce with these skills,
file a [session feedback issue](.github/ISSUE_TEMPLATE/session-feedback.yml):
it asks for your three listen-protocol answers and the one thing the
agent got wrong. Five minutes, and it is the whole reason this pack can
improve where others cannot.

## Prior art and positioning

- [glincker/ableton-skills](https://github.com/glincker/ableton-skills):
  the closest project and a good one; broader than us (mixing, vocals,
  mastering, sound design) with a solid safety model. We are deliberately
  narrower and deeper on groove, symbolic self-critique, and evaluation.
- [nicholasbien/ableton-mcp-pro](https://github.com/nicholasbien/ableton-mcp-pro):
  ships 20 genre-first skills with excellent parameter specificity, tied
  to its own (very capable) server. Our craft/genre split and
  server-neutrality are the structural differences.
- The MCP servers themselves (ahujasid, uisato, nicholasbien) do the hard
  part; this pack is useless without one and is built to complement all
  of them.

See [docs/landscape.md](docs/landscape.md) for the full analysis and
[docs/design-principles.md](docs/design-principles.md) for the
invariants. Contributions: [CONTRIBUTING.md](CONTRIBUTING.md). v0.1 scope
is deliberately exactly six skills + two genre packs; depth over breadth.

## License

MIT.

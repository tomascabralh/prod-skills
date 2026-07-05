# Landscape: prior art and where prod-skills fits

Surveyed 2026-07-05. Three projects matter. Read this before proposing new
skills so we stay complementary where others are strong and deep where they
are shallow.

## glincker/ableton-skills: the closest project

MIT, v0.1.0 (2026-04). 12 skills + 4 slash commands, all markdown, one
self-contained SKILL.md per skill. Tagline "co-pilot, not generator": the
user owns melody and structure, the skills handle the mechanical translation
tax. Ships a drop-in CLAUDE.md with four operating principles (read before
write, confirm destructive ops, one change at a time, theory rigor) plus
per-skill "Don'ts" sections, enforced as merge policy in CONTRIBUTING.

**Where they are deep.** Mix diagnosis (mixer-doctor: symptom-to-fix maps
with Hz/dB/ratio values), stock-synth patch design (sound-designer: full
ADSR and unison values), chords/voicing (chord-pro: instrument ranges,
voicing templates), vocal chains, genre drum-pattern grids (groove-builder).
They consistently give numbers, not adjectives. That bar is table stakes now.

**Where they are shallow (our lanes).**

1. **Groove/humanization is bounded jitter, not modeled groove.** They give
   static ranges ("hat vel 65-85, ±15 humanize, swing 8-12%", "ghost notes
   at velocity 30-50") but no velocity contours per drum role, no
   accent-pattern grammar, no rule for which grid positions swing displaces,
   no tempo-dependence, no interaction between swing and quantize strength.
   Humanization = "add random jitter within these bounds."
2. **No symbolic self-critique.** Verification always routes through the
   user's ears ("apply each in order, ask to listen between each"). No skill
   tells the agent to read back the notes it just wrote and check them
   against rules (velocity variance, kick/bass collision, phrase-boundary
   events). The agent never audits its own output.
3. **No evaluation of the skills themselves.** CI greps frontmatter for a
   `name:` field; CONTRIBUTING asks contributors to "test your skill" on the
   honor system. No test prompts, no assertions, no feedback loop from real
   sessions back into skill versions.
4. **Concretely coupled to one MCP lineage.** Skill bodies hardcode tool
   names (`get_session_info`, `add_notes_to_clip`, `load_browser_item`...),
   targeting uisato/ableton-mcp-extended, with some tool names that don't
   exist in any surveyed server (`create_arrangement_clip`,
   `save_device_preset`). Coupling is loose in spirit (CLAUDE.md says ask
   the user which server they run) but hard in practice.
5. **Everything in one file.** No references/ subfiles, so depth per topic
   is capped by file-length tolerance.

**What to borrow (structure, not content).** The uniform body shape
(workflow steps, Don'ts, worked example), trigger phrases embedded in the
description, the three-layer safety pattern, and the CLAUDE.md-as-drop-in
distribution model.

## nicholasbien/ableton-mcp-pro: the style benchmark

MIT. An MCP server fork (ahujasid then uisato lineage, ~59 tools, full
arrangement read/write) that ships 20 production skills under
`.claude/skills/` as a first-class feature, governed by a
SKILL_AUTHORING_GUIDE that codifies the "specific, actionable parameter
values" style: 80-140 lines per skill, every value a number or tight range
with the reason attached ("Release: ~120ms at 140 BPM, since one 16th is 107ms,
leave headroom"), ASCII step grids for rhythm skills, a Build Order section
matching the MCP call sequence, and an executability gate ("a skill that
can't be executed is worse than no skill").

**Their structural weakness is our thesis.** Skills are genre-first
(techno-drums, house-drums, ukg-drums, hardgroove-drums...), so groove
knowledge is duplicated and slightly divergent across files; adding a genre
means writing a whole new craft file. prod-skills inverts this: craft once,
genres as ~50-line data packs. They also have no evaluation loop: the
authoring guide's "maintenance triggers" are manual ("update when a user
reports bad results"), and their skills only run on their own server.

**What to borrow.** The dual-notation trick for device params (real units +
normalized 0-1 where a server needs it), failure modes at range edges
("below 50% it sounds generic, above 85% it self-oscillates"), and the
80-140 line discipline as a soft target inside our 500-line hard cap.

## ahujasid/ableton-mcp: the baseline server

The original (21 tools). Notes are beat-based dicts
(`pitch, start_time, duration, velocity, mute`); tracks and clips are
addressed by positional integer index with no stable IDs; `add_notes_to_clip`
layers notes onto existing content with **no delete or replace path**; only
four arrangement tools exist and the sole write path into Arrangement is
duplicating a Session clip onto its own track. Modifying calls run on Live's
main thread with 10-15s timeouts, so oversized batches time out. No drum-pad
or pitch-range introspection exists, so the agent must carry that knowledge.
These behaviors (index shift on insert, additive note writes, no-undo,
timeout budgets) are exactly what session-protocol must encode.

uisato/ableton-mcp-extended and nicholasbien/ableton-mcp-pro extend this
lineage with more tools (delete/replace notes, automation envelopes,
arrangement writes, mixer control) under sometimes-divergent names, which is
why craft skills stay in MIDI/grid vocabulary and all tool naming lives in
`adapters/mcp-tools.md`.

## Positioning summary

| | glincker/ableton-skills | ableton-mcp-pro skills | prod-skills |
|---|---|---|---|
| Craft/genre separation | mixed per skill | genre-first, duplicated | craft once, genres as data packs |
| Groove depth | bounded jitter | per-genre values, no shared model | role-dependent curves, swing mechanics, tempo scaling |
| Self-critique | user listens | none | symbolic MIDI checks + 3-question listen protocol |
| Evaluation | frontmatter lint | manual maintenance triggers | test prompts with assertions + versioned feedback loop |
| MCP coupling | hardcoded (uisato) | own server only | adapter table, craft is server-neutral |

prod-skills is complementary: glincker is broader (mixing, vocals,
mastering, sound design, all out of our v0.1 scope) and ableton-mcp-pro's
server is a great execution target. We go deeper on exactly three things:
groove, symbolic self-review, and evaluation.

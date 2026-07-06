# Design principles

The invariants of this project. PRs that violate one need to argue for
changing the principle, not quietly break it.

## 1. Craft once, genres as data

Craft knowledge (groove, rhythm, arrangement, review) is written once, in
shared skills, in genre-neutral terms. A genre exists only as a thin data
pack: BPM range, grid archetype, swing %, densities, bass style, energy
curve, three tells. Adding a genre NEVER touches a craft file. If a genre
seems to need a craft change, either the craft skill is missing a
genre-neutral parameter (add the parameter) or the pack is trying to
smuggle craft (reject it).

Why: the alternative, genre-first skills, duplicates groove knowledge
across files that then drift apart. The landscape doc shows this failure
mode in the wild.

## 2. MCP-agnostic craft

Tool names differ per server; craft does not. Craft skills speak
MIDI/grid: beats, 16th positions, velocity values, pitch numbers. All
tool naming lives in `adapters/mcp-tools.md`, and session-protocol names
tools only as mapped examples. A craft skill that says
`add_notes_to_clip` instead of "write these notes to the clip" is a bug.

Why: there are at least three actively used Ableton MCP servers with
overlapping but divergent surfaces, and more coming. Hardcoding one
server's vocabulary rots the pack the day that server renames a tool.

## 3. Numbers, not adjectives

"Velocity 90-110 on downbeats, 45-70 on ghosts", never "vary the velocity
for a human feel". Ranges are tight and bounded; where a boundary has a
failure mode, state it ("above 60% of the main hit, a ghost stops being a
ghost"). Every number a producer could dispute needs either a cited
source in a `references/` file or an explicit "convention" flag there.

Why: an agent cannot execute an adjective, and a reviewer cannot dispute
one. Numbers are falsifiable, which is what makes the feedback loop work.

## 4. Stock devices only in defaults

Every default workflow uses stock Ableton devices. Third-party plugins
may appear only as optional alternatives, always with a stock fallback.

Why: skills must work on a fresh Live install; a skill that needs Serum
is a skill most users cannot run.

## 5. Measurable or it does not merge

Every skill ships with a test prompt in `tests/prompts.md` whose
assertions are checkable in MIDI terms (note counts, velocity spreads,
grid positions). Dry-run results are recorded per version in
`tests/results-<version>.md`. Real sessions feed back through the
session-feedback issue template, and skills carry a `version:` line so
feedback maps to what the user actually ran.

Why: this is the differentiator. Existing packs are written once and
never evaluated; ours are wrong in specific, findable ways and get fixed.

## 6. The agent is deaf; design for it

No skill may assume the agent can hear. Verification is two-stage:
symbolic checks over the actual MIDI data (self-review part 1), then
exactly three targeted, decidable questions to the user (part 2). "Sounds
good?" is banned vocabulary.

## 7. Safety is protocol, not vibes

Read state before writing; re-read after structural changes; name
everything; confirm destructive operations; recommend saves before large
builds. These live in session-protocol and every skill defers to it.
Derived from how the servers actually behave (shifting indices, additive
note writes, no undo), not from generic caution.

## 8. Generic archetypes only

No famous-song recreations, no artist-name presets, no lyrics. Patterns
are generic archetypes of a style. Artist-style requests get mapped to
pack parameters, explicitly.

## 9. Write for an agent reader

Imperative, unambiguous, no motivational prose. Frontmatter descriptions
are the triggering mechanism: state what the skill does AND the phrases
that should trigger it, slightly pushy, because agents under-trigger.
Bodies stay under 500 lines with bulk detail in `references/` files.
Every skill ends with an Anti-patterns section: concrete, detectable
signatures of bad output.

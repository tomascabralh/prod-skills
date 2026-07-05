---
name: genres
version: 0.1.0
description: How to select and apply a genre data pack. Genre packs are thin
  parameter sets (BPM, grid archetype, swing, densities, bass style, energy
  curve) that configure the craft skills. Use this whenever the user names a
  genre or a genre-adjacent vibe ("make a house beat", "something techno",
  "four on the floor", "club track", "like a warehouse thing"), and BEFORE
  writing any pattern, so craft skills run with the right parameters.
---

# Genres

Craft knowledge (groove, rhythm-grammar, arrangement-grammar, self-review)
is genre-agnostic and written once. A genre pack is a ~50-line parameter
file in `references/` that configures those skills. Never encode craft in
a pack; never encode genre in a craft skill.

## Selecting a pack

1. If the user names a genre with a pack in `references/`, load it.
2. If the user names an unpacked genre or a vibe, pick the nearest pack,
   SAY which you picked and why, and adjust its parameters per the user's
   words rather than inventing a new genre from nothing.
3. If nothing matches, run with craft-skill defaults (54-57% swing,
   downbeat accent scheme) and tell the user no pack applied.
4. Never blend two packs silently. If the user asks for a hybrid, state
   which parameters come from which pack.

## Applying a pack

Pack values OVERRIDE craft-skill defaults, and user instructions override
packs. Precedence: user > pack > craft default.

- Tempo: set from the pack range midpoint unless the user gave a number.
- Grid archetype: seeds rhythm-grammar's order of operations (it is a
  starting pattern, not a cage; syncopation budget still applies).
- Swing % and accent scheme: feed the groove skill's formula directly.
- Densities and bass style: constrain rhythm-grammar's tables.
- Energy curve: overrides arrangement-grammar's default skeleton.
- The pack's "sounds wrong" tells become EXTRA self-review checks for the
  session.

## Grid notation used in packs

16 steps per bar, 4 groups of 4 (one group per beat). `X` = accented hit,
`x` = normal hit, `g` = ghost, `.` = rest. Example:

```
kick  X...|x...|X...|x...     (four on floor)
clap  ....|X...|....|X...     (backbeat)
```

Step N sits at beats (N-1) x 0.25. Swing displaces steps 2, 4, 6, 8, 10,
12, 14, 16 (the even steps) per the groove formula.

## Pack template (copy for new packs)

A pack is 60 lines or less, pure parameters, no prose paragraphs:

```markdown
# <genre name>

- BPM: <range, and the default to pick>
- Swing: <% range, which roles swing>
- Accent scheme: <off-8th | downbeat | pack-specific>

## Grid archetype
<16-step notation for kick/snare-clap/hats/open hat, 1-2 variants>

## Densities
<events-per-bar overrides for the rhythm-grammar table>

## Bass
- Style: <pattern archetype in grid terms>
- Register: <MIDI note range>
- Note length: <beats range>
- Kick interlock: <strategy 1-4 from rhythm-grammar>

## Energy curve
<section order + lengths overriding arrangement-grammar defaults>

## Sounds wrong for this genre (exactly 3)
1. <detectable tell>
2. <detectable tell>
3. <detectable tell>
```

New packs must ship with a test prompt in `tests/prompts.md` (see
CONTRIBUTING).

## Anti-patterns

- Writing a pattern before checking whether a pack applies.
- A pack that contains craft rules (velocity curve explanations, fill
  taxonomy, phrase theory) instead of parameters.
- Editing a craft skill to make a genre work (the pack is the only place
  genre lives).
- Silently blending packs, or silently substituting the nearest pack
  without telling the user.
- Treating the grid archetype as immutable for 32 bars (the syncopation
  budget and variation rules still apply).
- Artist-name style requests answered by imitating that artist: map the
  request to pack parameters and generic archetypes instead.

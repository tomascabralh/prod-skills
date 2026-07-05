---
name: arrangement-grammar
version: 0.1.0
description: Rules for structuring a track over time. Phrase logic, energy
  as four controllable parameters, section archetypes, transitions. Use this
  whenever building more than one section, laying out scenes, arranging
  clips on a timeline, or when the user says "arrange this", "make a full
  track", "build a drop", "add a breakdown", "structure this", "it gets
  boring", or asks how long sections should be.
---

# Arrangement grammar

Time structure for electronic music, in bars of 4/4. Works identically for
Session view (each section = a scene of clips) and Arrangement view (each
section = a span of bars on the timeline; bar N starts at beat (N-1) x 4).

## Phrase logic

Electronic music breathes in powers of two: 4-bar phrases group into
8-bar statements, 16-bar sections, 32-bar movements.

- Every section length is a multiple of 8 bars (4 is legal for intros/
  transitions; 12 and 20 read as mistakes to a dancing listener).
- Something must CHANGE at every 8-bar boundary and something must
  ACKNOWLEDGE every 4-bar boundary (a fill, a dropout, one added or
  removed element; see rhythm-grammar for fill types).
- The 16-bar boundary outranks the 8: bigger event (element enters or
  leaves entirely). The 32-bar boundary is a section change.
- Count bars from the section start, not the song start, when placing
  these events.

## Energy: four parameters

"Energy" decomposes into four independently controllable, symbolically
checkable parameters. Every section is a setting of these four; every
transition is a deliberate move of 1-4 of them.

1. **Density**: number of sounding layers, and events per bar within
   layers. Range in practice: 2-3 layers (intro) to 6-8 (peak).
2. **Register**: pitch span between lowest and highest sounding parts.
   Narrow (bass + one mid) reads as small; full span (sub to 84+) reads
   as big. Widen upward for lift; drop the top for intimacy.
3. **Brightness**: with symbolic control only, proxies are hat/cymbal
   presence and density, open vs closed hats, velocity of top-end
   elements, and any filter-cutoff automation the server exposes (rising
   cutoff = rising energy).
4. **Dynamics**: mean velocity per part and section. A peak section runs
   mains at the top of their bands (per groove); pulling every part's
   velocity down 10-15 points is a legitimate section-wide de-energizer.

Rule of moves: adjacent sections differ in at least 2 of the 4; a drop or
peak entrance moves at least 3 in the same direction at once.

## Section archetypes

Defined by their four-parameter settings, not by genre. Typical lengths
in bars; the active genre pack may override the energy curve.

| Section | Bars | Density | Register | Brightness | Dynamics |
|---------|------|---------|----------|------------|----------|
| Intro | 8-16 | 2-3 layers, no full kit | narrow, often no bass yet | low-mid | mid |
| Build | 8-16 | +1 layer every 4-8 bars | widening upward | rising steadily | rising |
| Peak/drop | 16-32 | all core layers | full span | high | top of bands |
| Breakdown | 8-16 | kick and bass OUT, melodic/atmo stay | mid, no low | mid, softening | mid, falling |
| Outro | 8-16 | strip 1 layer every 4-8 bars | narrowing | falling | falling |

Canonical minimal skeleton (verse-less club structure, ~96-128 bars):
intro 16, build 8, peak 16-32, breakdown 16, build 8, peak 16-32, outro
16. A second peak should differ from the first by one added element or
one parameter pushed further, never verbatim.

Session-view mapping: one scene per row of that table (plus one scene per
variation), ordered top to bottom; the user performs the arrangement by
launching scenes. Arrangement-view mapping: duplicate section clips to
their bar spans; verify placements by reading the arrangement back.

## Transitions

The last 1-4 bars of a section set up the next. Symbolic techniques, all
checkable in note/clip data:

- **Fill** (see rhythm-grammar): the default at every 8-bar boundary.
- **The gap**: silence all or most parts for the last 1-2 beats before a
  downbeat entrance. The oldest and strongest drop signal.
- **Early exit**: remove one prominent element 4 bars before the section
  ends (creates the "something is about to happen" vacancy).
- **Late entrance withhold**: at a peak entrance, hold one expected
  element (e.g. bass) out for the first 4 bars, then land it at bar 5's
  downbeat for a second impact.
- **Riser, symbolically**: an element whose pitch or velocity climbs
  across the final 4-8 bars (e.g. a perc/synth note repeating on 8ths
  stepping up 1-2 semitones per bar, or velocity ramping 60 to 115).
  Where the server exposes automation, a filter-cutoff ramp does the
  same job.
- **Snare acceleration**: snare events doubling in rate each 4 bars of a
  build (quarters, then 8ths, then 16ths in the final 4).

Use at most 2 techniques per transition; a fill AND a gap AND a riser AND
snare rolls at every boundary is the EDM-preset tell.

## Order of operations

1. Ask (or infer from the genre pack) the target: loop/sketch (8-16
   bars), club tool (64-128), or full track. Do not silently assume full
   track; that is a scope decision the user owns.
2. Write the peak section's material first (it defines the core loop and
   all four parameters' maxima). 3. Derive other sections by
   subtracting/reshaping, per the archetype table. 4. Lay out sections
   (scenes or timeline spans). 5. Write transitions at every boundary.
   6. Run self-review over the whole structure (its phrase-boundary and
   repetition checks operate on this skill's output directly).

## Anti-patterns

- Any 8-bar span where nothing changes at all (no fill, no add/remove,
  no velocity reshape).
- Sections of 12, 20, or other non-power-of-two-friendly lengths without
  a stated reason.
- All layers entering simultaneously at bar 1 of the track.
- A breakdown that still contains the full kick pattern (that is not a
  breakdown, it is the peak with pads).
- Breakdown longer than the peak it precedes.
- Two identical peaks (copy-paste second drop).
- Every transition using the same full stack of techniques.
- Energy moved by exactly one parameter at a section change (reads as a
  mistake rather than an arrival).
- Arrangement clips placed on the timeline and never read back to verify
  position (see session-protocol).

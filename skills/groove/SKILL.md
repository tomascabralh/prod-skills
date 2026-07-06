---
name: groove
version: 0.1.0
description: Humanization rules for MIDI drum and bass programming. Velocity
  curves per drum role, swing math, ghost notes, micro-timing, density budgets.
  Use this whenever writing or editing ANY rhythmic MIDI in a DAW session, even
  if the user never says "groove" or "humanize". Triggers include "add drums",
  "make a beat", "write a bassline", "program hats", "this sounds robotic",
  "make it bounce", "it feels stiff".
---

# Groove

Rules for making programmed rhythmic MIDI feel played. All positions are in
beats (1.0 = one quarter note, 0.25 = one 16th). All velocities are MIDI
1-127. Sources for every disputable number: `references/sources.md`.

## The core finding: dynamics and swing, not randomness

Measured research contradicts the folk recipe of "randomize everything a
little". Groove comes from three SYSTEMATIC mechanisms, applied in this
order of importance:

1. **Velocity architecture**: role-dependent accent patterns (this section
   carries most of the feel; Linn: with correct dynamics and swing, notes
   work best exactly on their time slots).
2. **Swing**: delaying exactly one class of grid positions by a fixed
   amount (Linn; Frane 2017 measured 30 classic breaks at a median of
   roughly 54.5% swing).
3. **Systematic micro-shifts**: one deliberate, consistent displacement per
   part (e.g. snare on beat 2 slightly late). Late beats small; listeners
   rated 15-25 ms late better than the same amount early (Fruhauf 2013).

Random jitter is a garnish, not a mechanism: blind listeners rated a fully
quantized 120 BPM beat HIGHER than jittered versions. If you use jitter at
all, keep it under the ~10 ms detectability threshold and never on beat 1.

## Unit conversions (memorize the shape)

ms per beat = 60000 / BPM. ms per 16th = 15000 / BPM.

| BPM | 1 beat | 1 16th | 0.01 beats | 0.05 beats |
|-----|--------|--------|------------|------------|
| 90  | 667 ms | 167 ms | 6.7 ms     | 33 ms      |
| 120 | 500 ms | 125 ms | 5.0 ms     | 25 ms      |
| 128 | 469 ms | 117 ms | 4.7 ms     | 23 ms      |
| 140 | 429 ms | 107 ms | 4.3 ms     | 21 ms      |
| 174 | 345 ms | 86 ms  | 3.4 ms     | 17 ms      |

Perception thresholds: displacement under ~10 ms is subliminal bias;
10-40 ms is the felt "microrhythmic" zone; past ~50 ms it reads as a
different rhythm, not as feel (Danielsen group).

## Velocity architecture by role

Work in bands. Within a band, vary hits by 3-8 points; between accent
levels, separate by at least 25 points or the accent is inaudible.

**Kick (the anchor).**
- Four-on-the-floor: 100-112, total spread across the bar 8 or less, all
  hits ON grid. Do not jitter the kick's timing in four-on-floor styles.
- Broken/breakbeat kick patterns: main kicks 96-110, syncopated secondary
  kicks 78-92.
- Ghost kicks (house "jack"): 40-60% of the main kick's velocity, on
  off-16ths, at most 1-2 per bar.

**Snare / clap (the answer).**
- Backbeat mains (beats 2 and 4): 96-112. Keep the two within 8 points of
  each other, beat 2 the stronger.
- Ghost notes: 30-55, which is 40-50% of the main hit. Never above 60% of
  the main or they stop being ghosts.
- Laid-back rule (Danielsen 2015): if you shift a snare late, raise its
  velocity 5-10 points; late + slightly louder is the played signature.

**Hats (the subdivider, the most dynamic role).**
Choose ONE accent scheme per pattern and hold it:
- Off-8th accent (house, garage): open or accented hat on the "and"
  (0.5, 1.5, 2.5, 3.5) at 84-100; closed 16ths between at 40-58.
- Downbeat accent (techno, electro): downbeat 16th 72-88, "e" 44-58,
  "and" 60-76, "a" 40-54. The per-beat shape is strong-weak-medium-weak.
- Within any 16th-hat run, adjacent hits must differ. Across a full bar,
  the hat GROUP (open + closed together) needs a velocity spread of at
  least 30 points top to bottom; a single closed-hat band alone satisfies
  this only in the downbeat-accent scheme, where closed hats span the
  whole 40-88 range.

**Percussion (the conversation).**
- 45-85, the widest band. Percs answer gaps the kick and snare leave;
  their velocity should correlate with syncopation (off-grid hits louder
  than gridded ones by 5-15 points).

**Bass (when sequenced as rhythm).**
- Notes doubling a kick hit: 90-105. Notes in the gaps: 70-90. Pickup
  notes before beat 1: 60-80. Same swing setting as the hats, always.

## Swing

Definition (Linn, who invented the parameter): swing % is the share of
each 8th-note pair's duration occupied by the first 16th. 50% = straight,
66% = exact triplet, 75% = hardware maximum.

**What moves:** ONLY the second 16th of each 8th-note pair, i.e. grid
positions 0.25, 0.75, 1.25, 1.75, ... (every odd multiple of 0.25).
Downbeats and off-8ths (0.5, 1.5, ...) never move.

**The formula:** delay in beats = (swing% - 50) x 0.01 x 0.5

| Swing % | Delay (beats) | ms @ 95 BPM | ms @ 124 BPM | Feel |
|---------|---------------|-------------|--------------|------|
| 52      | 0.010         | 6           | 5            | subliminal glue |
| 54      | 0.020         | 13          | 10           | loose, not "swung" (Linn's number) |
| 57      | 0.035         | 22          | 17           | audible shuffle |
| 60      | 0.050         | 32          | 24           | strong shuffle (garage) |
| 62      | 0.060         | 38          | 29           | heavy shuffle |
| 66      | 0.083         | 53          | 40           | exact triplet |

**Choosing a value:**
- Default when no genre pack is loaded: 54-57%.
- Classic sampled breaks measured mostly at or below 1.3:1, median 1.2:1
  (about 54.5%); if imitating played feel, stay 52-58%.
- UK garage shuffle: 60-65% (Attack Magazine spec boxes).
- Ears hear MILLISECONDS, not percent. The same % swings harder at lower
  BPM (at 90 BPM, 62% already feels looser than 66% does at faster tempos;
  Linn). Target 5-15 ms delay for subtle feel, 20-35 ms for overt shuffle,
  then solve the formula for the %.

**Per-instrument swing:** real breaks swing layers differently (measured:
hat at 1.2:1 while kick swings 1.5:1 in the same bar). Safe application
order: swing hats and ghost notes always; swing bass with the hats; leave
four-on-floor kicks and backbeat mains on grid below 58%; above 60%
(garage territory) swing every off-16th event including kicks.

## Systematic micro-shifts (pick at most one per part)

- Snare/clap backbeat late: +0.01 to +0.02 beats on beat 2 ONLY. Measured
  breaks delay beat 2 (22 of 30 breaks, ~12 ms) but NOT beat 4.
- Clap early (house convention, Attack): -0.005 to -0.01 beats on 2 and 4.
- Beat 1 is played "on top": never delay the downbeat kick.
- Hi-hat is the timekeeper: shift other parts relative to the hats, not
  the hats relative to everything.
- Optional jitter, last resort: +/- 0.005 to 0.01 beats, velocity -5 to
  -10, exclude every downbeat, exclude four-on-floor kicks.

## Density budgets (events per bar, 4/4, one drum group)

| Role | Sparse (intro/break) | Groove | Peak |
|------|----------------------|--------|------|
| Kick | 1-2 | 2-4 | 4-6 |
| Snare/clap mains | 0-1 | 2 | 2 |
| Snare ghosts | 0 | 0-2 | 1-3 |
| Closed hats | 0-4 | 4-8 | 8-16 |
| Open hats | 0-1 | 1-4 | 2-4 |
| Percussion | 0 | 1-4 | 3-6 |

If closed hats hit all 16 positions, the 30-point velocity spread rule is
mandatory and at least 2 positions per bar should drop out somewhere in
every 4-bar phrase.

## Variation over time

- Never loop one identical bar more than 4 times; build at least 8 bars of
  material with variation before repeating (Sound On Sound).
- Cheap legal variations per 2 bars: swap 2-3 hat velocities, add or drop
  one ghost note, move one perc hit by a 16th.
- Bars 4, 8, 16: see rhythm-grammar for fills; groove's job is only that
  those bars must not be identical to bar 1.

## Worked example: one bar of house, 124 BPM, 16th grid

Tuples are (pitch, start_beats, duration_beats, velocity). GM drum map:
36 kick, 38 snare, 39 clap, 42 closed hat, 46 open hat.

**Robotic (do not ship this):**

```
(36, 0.00, 0.20, 100)  (36, 1.00, 0.20, 100)  (36, 2.00, 0.20, 100)  (36, 3.00, 0.20, 100)
(39, 1.00, 0.15, 100)  (39, 3.00, 0.15, 100)
(46, 0.50, 0.30, 100)  (46, 1.50, 0.30, 100)  (46, 2.50, 0.30, 100)  (46, 3.50, 0.30, 100)
(42, 0.25, 0.10, 100)  (42, 0.75, 0.10, 100)  (42, 1.25, 0.10, 100)  (42, 1.75, 0.10, 100)
(42, 2.25, 0.10, 100)  (42, 2.75, 0.10, 100)  (42, 3.25, 0.10, 100)  (42, 3.75, 0.10, 100)
```

Signatures of failure: every velocity equal, every off-16th on grid, open
and closed hats at identical loudness, no ghosts, bar loops verbatim.

**Humanized, 57% swing (off-16th delay = 0.035 beats):**

```
(36, 0.000, 0.20, 108)  (36, 1.000, 0.20, 104)  (36, 2.000, 0.20, 107)  (36, 3.000, 0.20, 103)
(39, 0.995, 0.15, 101)  (39, 2.995, 0.15,  97)
(46, 0.500, 0.30,  92)  (46, 1.500, 0.30,  88)  (46, 2.500, 0.30,  94)  (46, 3.500, 0.30,  90)
(42, 0.285, 0.10,  52)  (42, 0.785, 0.10,  46)  (42, 1.285, 0.10,  55)  (42, 1.785, 0.10,  44)
(42, 2.285, 0.10,  53)  (42, 2.785, 0.10,  48)  (42, 3.285, 0.10,  56)
(38, 3.785, 0.10,  42)
```

What changed and why:
- Kicks: on grid (four-on-floor rule), velocities 103-108, spread 5.
- Claps: -0.005 early (house convention), beat 2 stronger than beat 4.
- Open hats on off-8ths: 88-94, unmoved (off-8ths never swing).
- Closed hats on the "e"/"a" positions: grid + 0.035 (the 57% swing
  offset), velocities 44-56 within the closed band, adjacent hits differ.
- Final closed hat replaced by a snare ghost at velocity 42 (41% of the
  beat-2 clap), on the swung "a" of beat 4, pulling into the next downbeat.
- Event count identical (18 notes); the groove is entirely velocity bands
  plus one systematic delay class plus one ghost.

## Procedure when writing any rhythmic part

1. Get swing % and accent scheme from the active genre pack (see
   genres/SKILL.md); otherwise default 54-57%, downbeat accent.
2. Write the pattern ON grid first, with role velocity bands applied.
3. Compute the swing delay and add it to every event on an odd multiple
   of 0.25 that belongs to a swung role (hats, ghosts, bass; kicks and
   mains only at 60%+).
4. Apply at most one systematic micro-shift per part.
5. Check the result against self-review's symbolic checks before
   declaring done.

## Anti-patterns (detectable in the note data)

- Any part holding one velocity for a full bar or more (exception:
  four-on-floor kick, which still wants a spread of up to 8).
- 16th-note hats above velocity 90 on every position for 4+ bars.
- Velocity spread under 30 points across a full bar of the hat group
  (open + closed combined).
- Ghost notes above 60% of their parent hit's velocity.
- Random timing offsets larger than 0.02 beats applied broadly (the drunk
  drummer); any timing offset on a downbeat kick.
- Swing offsets applied to downbeats or off-8ths (only odd multiples of
  0.25 swing).
- Two interlocking lines of the same instrument where only one is swung
  (reads as flamming/phasing, not groove).
- One bar looped verbatim 8+ times.
- Swing chosen by % without checking the ms it produces at the session
  tempo (66% at 90 BPM is 53 ms; that is a triplet rewrite, not a feel).

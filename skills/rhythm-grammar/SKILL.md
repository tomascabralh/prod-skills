---
name: rhythm-grammar
version: 0.1.0
description: Structural rules for drum and bass patterns. Role separation,
  syncopation mechanics, fills at phrase boundaries, kick and bass interlock.
  Use this whenever DESIGNING any drum pattern or bassline, before groove
  humanization is applied. Triggers include "make a beat", "add drums",
  "write a bassline", "the drums feel flat", "it doesn't drive", "add a fill",
  "make the bass sit with the kick".
---

# Rhythm grammar

What goes where and why, on a 16th grid in 4/4. Positions in beats
(0.25 = one 16th). This skill decides the pattern; the groove skill then
humanizes it. Velocities here are structural (accent vs ghost); exact bands
come from groove.

## Role separation

Every percussive element has exactly one job. Two elements doing the same
job at the same positions is mud; delete or move one.

| Role | Job | Grid home | Events/bar |
|------|-----|-----------|------------|
| Kick | anchor the pulse | downbeats and their syncopations | 2-6 |
| Snare/clap | answer the kick | beats 2 and 4 (backbeat) | 2 mains + 0-3 ghosts |
| Closed hats | subdivide time | 8ths or 16ths | 4-16 |
| Open hat / ride | mark the off-8ths | 0.5, 1.5, 2.5, 3.5 | 1-4 |
| Percussion | converse in the gaps | positions no other role owns | 0-6 |
| Bass | pitch the pulse | interlocked with kick (see below) | 2-12 |

Rules:

- The kick is the reference. Place it first; every other role is defined
  relative to it.
- Snare/clap answers: mains on 1.0 and 3.0 (counting from 0), never
  simultaneous with a kick unless the genre pack says so.
- Hats subdivide; they do not accent the same positions the kick owns
  unless they run constant 8ths/16ths. If the kick is busy (4+ hits/bar),
  thin the hats to 8ths.
- Percs answer in the holes. Before placing a perc hit, list the empty
  16th positions in the bar; percs go there, 1-2 per answer phrase, and
  repeat their motif every 1 or 2 bars so it reads as a voice, not noise.

## Syncopation mechanics

Syncopation = moving an expected hit to an adjacent off position, or
adding a hit that anticipates the next strong beat.

- Anticipation (the push): an extra kick or bass note one 16th (0.25) or
  one 8th (0.5) BEFORE a strong beat. Most common and safest: the "a" of
  beat 4 (position 3.75) pushing into the next bar's downbeat.
- Displacement: move a non-downbeat kick from an 8th to the 16th beside
  it (e.g. 2.5 to 2.75). Displace at most 1-2 hits per bar; the downbeat
  kick at 0.0 never moves.
- Budget: groove roles carry 1-3 syncopated events per bar total. Zero
  reads as a march; more than 3 dissolves the pulse.
- Keep syncopations consistent across a phrase: the same push in bars
  1-3, freedom in bar 4. Random per-bar syncopation reads as error, not
  funk.

## Fills: phrase punctuation

Phrases are 4, 8, or 16 bars. The LAST bar of a phrase (bar 4, 8, 16)
must contain an event that signals the turnaround; the last 2 beats of
that bar are the fill zone.

Fill types, orderable by intensity:

1. Subtractive (lowest): drop the kick (or everything but hats) for beats
   3-4 of the fill bar. Silence is a fill.
2. Ghost run: 3-5 snare ghosts on 16ths across beats 3.5-4.0, velocities
   climbing (structural: soft to medium).
3. Roll: snare on every 16th of beat 4 (positions 3.0, 3.25, 3.5, 3.75),
   velocity ramp from ghost to accent, landing on the next downbeat.
4. Tom/perc run: 4-6 hits descending or ascending in pitch across beats
   3-4, ending off before the downbeat.
5. Cut + slam (highest): full drop of all percussion for the final 2 beats,
   then everything lands together on the next bar's downbeat.

Rules: escalate fill intensity with phrase size (bar 4 gets type 1-2, bar
8 gets 2-3, bar 16 gets 3-5). The bar after a fill returns to the base
pattern exactly, so the ear re-locks. Never fill two consecutive
phrase-ends with the identical fill.

## Kick and bass interlock

"Sidechain it" is mixing advice, not writing advice. Write the coexistence
first. Four strategies, choose ONE per section:

1. **Dovetail (default).** Bass notes live in the gaps between kicks,
   offset by at least one 16th from every kick onset. Four-on-floor
   example: kicks at 0, 1, 2, 3; bass on the off-8ths 0.5, 1.5, 2.5, 3.5
   (house) or on 0.75/1.75/2.75/3.75 pushing each next kick.
2. **Downbeat unison, then diverge.** Bass doubles the kick ONLY at 0.0
   (and optionally 2.0), then moves to off positions for the rest of the
   bar. Gives weight without constant collision.
3. **Call and response.** Kick owns beats 1-2, bass answers in beats 3-4,
   alternating each half bar. Works for sparse, heavy styles.
4. **Locked unison (use deliberately).** Bass mirrors the kick exactly,
   as one composite instrument. Only with a short, damped bass note
   (duration at or under 0.2 beats) and only for 4 bars at a stretch
   before some divergence; otherwise it is the mud archetype.

Hard rules regardless of strategy:

- No 4-bar (or longer) span where every bass onset falls within 0.05
  beats of a kick onset, unless strategy 4 was chosen on purpose and the
  bass is damped.
- End each bass note at least 0.05 beats before the next kick onset
  (write duration = gap - 0.05) so the low end breathes even before any
  compression.
- Sustained bass notes (duration 1.0+) belong under sparse kicks (2/bar
  or fewer); busy kicks (4+/bar) want bass notes of 0.15-0.5 beats.
- Bass register: MIDI 28-48 (E1 to C3). One octave jump per phrase is a
  feature; constant octave jumping every beat is a tell (that is a lead,
  not a bassline).

## Order of operations when writing a pattern

1. Get the grid archetype from the active genre pack (or default: kicks
   on downbeats, claps on 2 and 4, hats on off-8ths).
2. Place kicks. 3. Place snare/clap answers. 4. Choose the kick-bass
   strategy and write the bass rhythm (pitches can be roughed as one note
   at this stage). 5. Add hat subdivision. 6. Add 0-2 perc voices in the
   holes. 7. Apply the syncopation budget. 8. Mark phrase-end bars and
   write fills. 9. Hand the whole thing to groove for humanization.

## Anti-patterns

- Two roles owning the same 16th positions all bar (kick+bass locked
  without choosing strategy 4; clap and kick stacked on 2 and 4).
- Zero syncopated events in an 8-bar loop (march), or 4+ per bar (mush).
- Phrase boundary at bar 8 with no fill, dropout, or variation event.
- The same fill verbatim at bar 4 and bar 8.
- Bass onsets within 0.05 beats of every kick for 4+ bars, undamped.
- Bass notes overlapping the next kick onset (no gap before the kick).
- A "bassline" that leaps octaves on every note.
- Perc hits sprinkled on random positions with no repeating motif.
- Hats on all 16 positions AND a kick on all 4 downbeats AND 16th bass:
  three roles subdividing at once. Thin one.

# Sources for the numbers in groove/SKILL.md

Every disputable number in the skill traces to one of these. Where a number
is producer convention rather than measured research, it is flagged as such
here and the skill presents it as convention.

## Primary sources

### Roger Linn on swing (Attack Magazine interview, 2013)

Greg Scarth, "Roger Linn On Swing, Groove & The Magic Of The MPC's Timing",
Attack Magazine.
https://www.attackmagazine.com/features/interview/roger-linn-swing-groove-magic-mpc-timing/

Linn invented the swing parameter (LM-1, 1979). Claims used:

- Swing % is the percentage of each 8th-note pair's duration occupied by the
  first 16th: 50% = straight, 66% = perfect triplet swing.
- Only the second 16th of each 8th-note pair is delayed; downbeats and
  off-8ths stay put.
- 54% "will loosen up the feel without it sounding like swing."
- At slower tempos less swing is needed for the same feel: at 90 BPM a
  groove "will feel looser at 62% than at a perfect swing setting of 66%."
- Useful musical range: 50% to ~70%.
- Linn's position against random timing jitter: "the groove works best when
  the notes are played at exactly the perfect time slots" given correct
  dynamics and swing.

### Frane (2017): measured swing in 30 classic drum breaks

Andrew V. Frane, "Swing Rhythm in Classic Drum Breaks From Hip-Hop's
Breakbeat Canon", Music Perception 34(3), 291-302. Peer-reviewed.
https://online.ucpress.edu/mp/article-abstract/34/3/291/62781
PDF: https://shamslab.psych.ucla.edu/wp-content/uploads/sites/57/2017/01/Frane_SwingInBreakbeats_2017.pdf

Claims used:

- 30 canonical breaks (tempos 78-138 BPM, median 95): 16th-note swing
  ratios ranged 1.0:1 to 2.1:1, mostly at or below 1.3:1; median 1.2:1,
  which converts to about 54.5% swing. Real classic breaks live in the
  subtle zone.
- Ratio-to-percent conversion: 1:1 = 50%, 2:1 = 66%, 3:1 = 75% (MPC max).
- The Oberheim DMX shipped swing presets 50, 54, 58, 62, 66, 71%, the
  hardware origin of the 54/58 folklore.
- Detectability: ~10 ms of cyclic displacement is the perceptual threshold
  (Friberg & Sundström 2002, via Frane); swing ratios at or below ~1.1:1
  read as "straight but biased."
- Swing was uncorrelated with tempo across the breaks (r = -.01).
- Backbeat delay is real but tiny: snare on beat 2 was delayed in 22 of 30
  breaks, by roughly 12 ms at 95 BPM; beat 4 was typically NOT delayed.
  In "Funky Drummer", beat 2 lags ~2.8% of a beat, beat 4 only 0.6%
  (Freeman & Lacey 2002, via Frane).
- Per-instrument dual swing exists: in "Impeach The President" the hi-hat
  swings ~1.2:1 while the kick swings ~1.5:1 in the same bar.
- Frühauf, Kopiez & Platz (2013), via Frane: for a programmed 120 BPM rock
  beat, the fully quantized version received the highest quality ratings;
  where kick/snare were displaced, 15-25 ms LATE was rated better than the
  same displacement early.
- Danielsen (2006), via Frane: funk beat 1 tends to be played "on top"
  (slightly early / dead on), not late.

### Danielsen group (RITMO, University of Oslo): performed microtiming

Sioros, Câmara & Danielsen, "Mapping Timing Strategies in Drum Performance",
ISMIR 2019. https://archives.ismir.net/ismir2019/paper/000095.pdf
Danielsen, Waadeland, Sundt & Witek, "Effects of instructed timing and tempo
on snare drum sound in drum kit performance", JASA 138(4), 2015.
https://pubs.aip.org/asa/jasa/article-abstract/138/4/2301/899084

Claims used:

- Microtiming deviations in groove performance range 0 to ~50 ms; the
  operative window is ~10-40 ms.
- Drummers realize "laid back" either by delaying the snare relative to the
  hi-hat or by shifting hat+snare together against the grid; the hi-hat
  functions as the timekeeper.
- 18 of 20 professional drummers played slightly AHEAD of the metronome
  when instructed to play "on the beat."
- Laid-back strokes are played louder than on-beat strokes: late + slightly
  louder is the documented laid-back signature (JASA 2015, 10 expert
  drummers at 90 BPM).

## Practitioner sources

### Attack Magazine, "Beat Dissected" series

https://www.attackmagazine.com/technique/beat-dissected/

Spec-box values used (per-article; note Attack's swing scale is the DAW's,
not always MPC-convention, so treat their 70-80% figures accordingly):

- Garage Shuffle: 120-125 BPM, swing 60-65%, snare ghost at end of bar,
  some kicks at lower velocity.
  https://www.attackmagazine.com/technique/beat-dissected/garage-shuffle/
- Jackin' House: 125-128 BPM, low-velocity ghost kicks, lower-velocity
  16th hats between offbeat opens, claps nudged a couple of ms early.
  https://www.attackmagazine.com/technique/beat-dissected/jackin-house/
- Dusted Deep House: 120-125 BPM, clap on 2 and 4 nudged a few ms early,
  ghost hats at lower velocity.
  https://www.attackmagazine.com/technique/beat-dissected/dusted-deep-house/

Attack conveys velocity via piano-roll shading, not printed numbers, so do
not cite it for exact velocity values.

### Sound On Sound, "Cubase: Humanise Your Programmed Drums"

John Walden, February 2017.
https://www.soundonsound.com/techniques/cubase-humanise-your-programmed-drums

Claims used:

- Randomization recipe: position ±5 ticks, velocity -5 to -10, explicitly
  excluding downbeat notes so beat 1 stays anchored. (±5 ticks at 480 PPQ /
  120 BPM is about ±2.6 ms, well under the 10 ms detectability threshold.)
- Build at least 8 bars of variation before looping.

## Convention (no first-tier printed source)

The per-role velocity BANDS in the skill (e.g. ghost notes at 40-55% of the
main hit's velocity, hat accent bands) are producer convention. The
supported underlying principles are: ghosts sit far below mains, hats carry
an alternating accent structure, laid-back hits are slightly louder
(Danielsen 2015), and dynamics rather than jitter carry the groove (Linn).
The specific 0-127 numbers are our calibration of those principles and are
subject to revision from session feedback.

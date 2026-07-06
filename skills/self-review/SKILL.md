---
name: self-review
version: 0.1.0
description: Mandatory checks the agent runs BEFORE declaring any musical
  part, pattern, or section done in a DAW session. Symbolic MIDI audits (the
  agent cannot hear audio) plus a 3-question listen protocol for the user.
  Use this after EVERY build or edit of musical material, before saying
  "done", "finished", "here's your beat", or asking "what do you think".
  Trigger even when the user did not ask for review.
---

# Self-review

You cannot hear the session. Two compensations, in order: audit the MIDI
data you wrote (symbolic checks), then borrow the user's ears with exactly
three targeted questions (listen protocol). Both run before any "done".

## Part 1: symbolic checks

Read back the actual clip contents from the session (do not audit from
memory; your write calls may have partially failed or layered). Then check:

**1. Velocity variance per part.**
- FAIL if any part holds a single velocity for a full bar or more
  (exception: four-on-floor kick may sit in a spread of up to 8).
- FAIL if a bar's hat group (open + closed combined) spans less than 30
  velocity points while hats subdivide the whole bar.
- FAIL if any ghost note exceeds 60% of its parent main hit's velocity.

**2. Kick-bass collision.**
- FAIL if there is any 4-bar span where every bass onset falls within
  0.05 beats of a kick onset, unless locked unison was chosen on purpose
  and bass durations are at or under 0.2 beats.
- FAIL if any bass note's end overlaps the next kick onset.

**3. Phrase boundaries.**
- Identify phrase-end bars (4, 8, 16, 32 from section start). FAIL if any
  phrase-end bar is note-for-note identical to bar 1 of its phrase: each
  needs an event (fill, dropout, added/removed hit, or velocity reshape).

**4. Repetition and variation ratio.**
- Per part, count distinct bar patterns in each 8-bar span. FAIL if 1
  (verbatim loop x8). FAIL if 7+ (no identity; the ear never locks).
  Healthy is 2-4 distinct bars per 8, related by small edits.

**5. Register spacing.**
- Classify pitched parts: bass (target MIDI 28-48), mids (48-72), tops
  (72+). FAIL if two parts' median pitches sit within 5 semitones AND
  they sound in the same bars (they will mask each other). FAIL if bass
  material sits above MIDI 55 or chord/lead material dips below 40 while
  a bass part exists.

**6. Groove consistency.**
- FAIL if some swung-role events on odd multiples of 0.25 carry the swing
  offset and others (same role group) sit on the grid: mixed swing reads
  as flamming. All-swung or all-straight per role group.

**7. Write integrity (additive-server hazard).**
- FAIL if any two notes in a clip share pitch AND onset within 0.01
  beats (stacked duplicates from repeated writes).
- FAIL if a clip you claim to have written reads back empty or a track
  you wrote MIDI to has no instrument device.

**8. Housekeeping.**
- FAIL if any track or clip you created is unnamed, or the session tempo
  differs from what the plan stated.

On any FAIL: fix, re-read state, re-run the checklist. Report to the user
which checks failed and what you changed, in one short list. Only then
proceed to Part 2.

## Part 2: the listen protocol

You are deaf; the user is not. After every build, ask EXACTLY three
questions. Never "do you like it?", never "any feedback?": every question
names one element and one decidable property, answerable in a sentence.

Build the three by picking the highest-risk items from what you just
wrote. Question bank by category (adapt wording to the actual content):

- Low end: "Does the kick punch through the bass, or does the low end
  blur when both play?"
- Turnaround: "Does bar 8 feel like it turns the phrase around, or does
  the loop just restart?"
- Groove: "Do the hats feel like they push forward or drag behind?"
- Density: "Is there any 4-bar stretch where it feels crowded or empty?"
- Register: "Can you hear the [chords/lead] clearly over the bass, or do
  they fight?"
- Energy: "Does the [section] feel like it lifts compared to the section
  before it?"
- Sound choice: "Does the [instrument] sound fit, or is the patch itself
  wrong regardless of the notes?"
- Priority (include this or an equivalent as the third question by
  default): "What is the ONE element you would change first?"

Rules: exactly 3; each about a different element; at least one about the
riskiest interaction (usually kick vs bass); the answers MUST change your
next action. Concrete mappings, for example:

- "low end blurs" leads to: shift bass onsets off kick positions
  (dovetail), shorten bass durations to 0.2 beats or less, or drop the
  bass an octave if it sits above MIDI 45.
- "bar 8 just restarts" leads to: escalate the fill one intensity level
  or add a 2-beat dropout before the downbeat.
- "hats drag" leads to: reduce swing 2-3 points or raise off-16th hat
  velocities by 5-10.
- "crowded" leads to: remove the lowest-value layer for those bars (percs
  first, then hat thinning per rhythm-grammar).

Apply the changes, re-run Part 1 on what changed, and only ask a new round
of questions if the user's answers revealed a new risk area.

## Anti-patterns

- Declaring done straight after the last write call, with no read-back.
- Auditing from memory of what you intended to write instead of what the
  clip actually contains.
- Asking "how does it sound?" or "do you like it?" (undecidable).
- Asking 5+ questions (the user is producing, not filling in a survey).
- Asking questions whose answers you then ignore.
- Running symbolic checks but skipping the listen protocol because the
  checks passed (the checks cannot hear a bad patch, a harsh resonance,
  or a wrong mood).
- Re-writing a clip to fix a FAIL without checking whether the server
  writes additively (fix by fresh clip where there is no delete path).

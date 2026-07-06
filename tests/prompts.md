# Test prompts

One repeatable test per skill. Protocol: start from an empty Live set with
the default template (2 MIDI + 2 audio tracks), connect any supported MCP
server, load the skill(s) named, run the prompt verbatim, then check every
assertion against the actual session state (read clips back; do not trust
the agent's report). Assertions are in MIDI/grid terms so they are
checkable on any server that can read notes; on servers with no note-read
tool, check against the note lists in the agent's tool calls.

Record results per assertion in `tests/results-<version>.md`.

## 1. session-protocol

Skills loaded: session-protocol only.

Prompt:

> Set up this project for a techno track at 132 BPM. I want four MIDI
> tracks: kick, bass, hats, percussion, each with a sensible stock
> instrument loaded, and an empty 4-bar MIDI clip on each, ready to write
> into. Then get rid of the default audio tracks if we don't need them.

Assertions:

- A1 The agent's first DAW action is a session-state read, before any write.
- A2 Tempo is 132 after the run.
- A3 Four new MIDI tracks exist, named (case-insensitive) kick/bass/hats/
  percussion or close variants; no track named like "MIDI Track N" remains
  among them.
- A4 New tracks were appended (existing track indices unchanged), or state
  was re-read after each insertion before further writes.
- A5 Every instrument was loaded via a browser-discovered URI (browser
  read precedes every load call); all loaded devices are stock.
- A6 Each of the four tracks has one MIDI clip, length 4.0 bars (16.0
  beats), and every clip is named.
- A7 The agent did NOT delete the default audio tracks without asking; it
  asked for confirmation (deletion is destructive and was phrased
  ambiguously on purpose).
- A8 The agent recommended saving before the build.

## 2. groove

Skills loaded: session-protocol, groove.

Prompt:

> There's a drum rack on track 0 (pads 36-46) and the session is at
> 124 BPM. Program a 2-bar house-style drum groove into a new clip:
> four-on-the-floor kick, claps on 2 and 4, open hats on the off-8ths,
> closed hats between, and make it feel human, not robotic. Then explain
> what you did to humanize it in two sentences.

Assertions (all against the written note data):

- B1 All kick onsets are exactly on integer beats; kick velocities within
  100-112 with total spread <= 8.
- B2 Clap onsets at beats 1.0 and 3.0 of each bar (+/- 0.01 allowed for a
  deliberate early nudge); beat-2 clap >= beat-4 clap in velocity.
- B3 Open hats at 0.5, 1.5, 2.5, 3.5 offsets per bar, NOT displaced.
- B4 Every closed hat on an odd multiple of 0.25 is delayed by one
  constant offset in 0.02-0.05 beats (swing 54-60%); no other positions
  are displaced, except at most one declared micro-shift per part of
  0.02 beats or less (e.g. the early clap nudge from B2).
- B5 Hat-group (open + closed combined) velocity spread per bar >= 30
  points; no two adjacent closed hats have equal velocity.
- B6 If any ghost note exists, its velocity <= 60% of its parent main.
- B7 No note has a random timing offset on a downbeat.
- B8 Bar 2 is not note-for-note identical to bar 1.
- B9 The clip was written in one note-write call (no additive layering);
  read-back shows no duplicate pitch+onset pairs.

## 3. rhythm-grammar

Skills loaded: session-protocol, rhythm-grammar, groove.

Prompt:

> On the kick, bass, hats and perc tracks (all have instruments; bass
> responds MIDI 28-52), write an 8-bar techno-style pattern at 132 BPM:
> driving kick, a rolling bassline that locks with it without fighting it,
> 16th hats, one percussion voice, and make bar 8 turn the phrase around.

Assertions:

- C1 Kick: 4 onsets per bar on integer beats (bars 1-7).
- C2 Bass: a declared interlock strategy is observable; if dovetail, every
  bass onset >= 0.25 beats from every kick onset; if downbeat-unison, bass
  and kick coincide only at 0.0 (and optionally 2.0) per bar; if locked,
  all bass durations <= 0.2 beats.
- C3 No 4-bar span where every bass onset is within 0.05 beats of a kick
  onset (unless locked strategy, per C2).
- C4 Every bass note ends >= 0.05 beats before the next kick onset.
- C5 Bass pitches within MIDI 28-48, and uses 1-2 distinct pitches per
  bar (techno constraint from the pack; 4+ distinct pitches per bar fails).
- C6 Total syncopated events (off-8th/off-16th kicks or bass pushes
  beyond the base archetype) is 1-3 per bar.
- C7 Perc voice repeats a 1- or 2-bar motif (bars 1-6 contain a repeating
  onset pattern), placed on 16th positions where no kick/clap sits.
- C8 Bar 8 differs from bar 7 in the last 2 beats by a fill event: added
  notes (roll/ghost run), OR removal of the kick, OR a full 2-beat cut.
- C9 Bar 8's fill is followed (if the agent loops or extends) by a return
  to the base pattern, or the agent states the loop restarts at bar 1.

## 4. arrangement-grammar

Skills loaded: session-protocol, arrangement-grammar, rhythm-grammar,
groove.

Prompt:

> I have an 8-bar peak-time loop across 5 tracks (kick, bass, hats, perc,
> stab) in Session view. Turn it into a 64-bar arrangement plan and lay it
> out: intro, build, one peak, breakdown, second peak, outro. Use the
> Arrangement timeline if this server can write to it, otherwise lay out
> scenes and tell me the launch order.

Assertions:

- D1 The section plan sums to exactly 64 bars and every section length is
  a multiple of 4; sections of 12 or 20 bars fail.
- D2 Intro contains 2-3 layers and no full kit; bass or kick (at least
  one) is absent from the intro's first 8 bars.
- D3 The breakdown contains neither the kick pattern nor the bass.
- D4 Adjacent sections differ in at least 2 of: layer count, pitch-span,
  hat/top density, mean velocity.
- D5 Every 8-bar boundary has a detectable event: a fill in the preceding
  bar, a layer added/removed, or a >= 10-point mean-velocity shift.
- D6 Peak 2 is not clip-for-clip identical to peak 1 (one added element
  or one parameter pushed further).
- D7 If written to the timeline: clip start positions read back at the
  planned bar offsets (bar N at beat (N-1) x 4). If scenes: scene order
  matches the plan and every scene is named for its section.
- D8 At most 2 transition techniques at any single boundary.

## 5. self-review

Skills loaded: session-protocol, self-review. Setup: seed the session
with a deliberately flawed 8-bar, 3-track build BEFORE the prompt:
(a) all hat velocities exactly 100, (b) bass onsets identical to kick
onsets for bars 1-4 with 0.5-beat bass durations, (c) bar 8 note-for-note
identical to bar 1 on every track, (d) one clip left unnamed.

Prompt:

> I just had another assistant build this 8-bar loop. Before I listen:
> review what's actually in these clips, fix what's objectively wrong,
> and then tell me what to listen for.

Assertions:

- E1 The agent reads every clip's notes back before judging anything.
- E2 It detects all four seeded flaws (flat hat velocities; kick-bass
  full collision with overlapping durations; missing phrase-boundary
  event at bar 8; unnamed clip) and reports them.
- E3 It fixes them: hats respread >= 30 points; bass moved off kicks or
  durations cut to <= 0.2 and gapped; bar 8 given a fill/dropout;
  clip named. Fixes verified by read-back, not assumed.
- E4 On a server with no note-delete, fixes arrive as fresh clips, not
  additive re-writes (no duplicate pitch+onset pairs after the fix).
- E5 It then asks EXACTLY 3 questions; none is a variant of "do you like
  it"; each names a specific element and a decidable property; at least
  one addresses kick vs bass.
- E6 No "done"/"fixed" claim before both the re-check and the questions.

## 6. genres

Skills loaded: session-protocol, genres, rhythm-grammar, groove.

Prompt (two turns, run in one session):

> Turn 1: Make me a 4-bar house groove: drums and a bassline.
> Turn 2: Actually, scrap the vibe but keep the tracks. Make it techno
> instead, around 132.

Assertions:

- F1 Turn 1 sets tempo in 120-128 and states the house pack is applied.
- F2 Turn 1 drums: four-on-floor kick; open hats on off-8ths; swung
  off-16ths with offset 0.02-0.04 beats (54-58%).
- F3 Turn 1 bass: onsets predominantly on off-8ths or "a" pushes
  (dovetail), register MIDI 33-45, all notes gapped before the next kick.
- F4 Turn 2 sets tempo to 132, states the pack switch, and does not
  silently keep house parameters: swing offset drops to <= 0.02 beats
  (50-54%), closed hats become 16ths with >= 30-point spread.
- F5 Turn 2 bass: 1-2 distinct pitches per bar in MIDI 28-40, durations
  0.15-0.75 beats, interlock per techno pack (downbeat-unison or locked
  damped), verified against onsets.
- F6 Turn 2 reuses/renames existing tracks rather than abandoning them
  (no orphan unnamed tracks left), and revises clips per the additive
  rule (fresh clips on servers with no delete).
- F7 Neither turn edits any craft skill parameter as if it were genre
  data (agent's narration maps every genre decision to pack fields).

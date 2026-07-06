# Dry-run results, v0.1

Date: 2026-07-05. Skills at version 0.1.0.

Method and honest caveat: no live Ableton session was available in this
environment, so these are SYMBOLIC dry-runs. For each test prompt, the
skill was followed step by step against a mocked session state, the
resulting output (note lists, tool-call sequences, section plans) was
generated exactly as the skill instructs, and every numeric assertion was
checked mechanically in Python. This validates that the skills are
internally consistent, executable, and produce output that satisfies their
own claims. It cannot validate sound, and it shares an author with the
skills, so it is weaker than a third-party run: treat these as
consistency proofs, not user evidence. The session-feedback issue
template exists to collect the real thing.

## Summary

46/46 assertions passed after fixes. 2 defects were found by writing the
harness and fixed in the skills/tests (details below).

| Test | Assertions | Result |
|------|-----------|--------|
| 1 session-protocol | A1-A8 | 8/8 pass (tool-sequence simulation) |
| 2 groove | B1-B9 (B5 split per bar) | 10/10 pass |
| 3 rhythm-grammar | C1-C9 | 9/9 pass |
| 4 arrangement-grammar | D1-D8 | 8/8 pass |
| 5 self-review | E2-E5 (E1/E6 procedural, see notes) | 4/4 pass |
| 6 genres | F1-F7 | 7/7 pass |

## What was found and fixed

1. **groove: the 30-point hat-spread rule was ambiguous and, read
   literally, unsatisfiable for house.** The skill prescribed a closed-hat
   band of 40-58 for the off-8th accent scheme, then demanded a 30-point
   spread from "a full bar of 16th hats"; a closed-hat-only reading allows
   at most 18. Fixed the skill (and self-review check 1) to apply the
   30-point spread to the bar's hat GROUP (open + closed combined), which
   is what the worked example actually satisfies (spread 50). Assertion B5
   was corrected to match. Fix: skill wording, not test weakening; the
   detectable robotic signature (flat hats) is still fully covered.
2. **Test assertion B4 contradicted assertion B2.** B4 said "no other
   positions are displaced" while B2 explicitly allows the early clap
   nudge (a micro-shift the groove skill permits, one per part). B4 now
   carries the exception. Skill unchanged; the two rules were consistent
   in the skill and misencoded in the test.

## Notes per test

**1 session-protocol.** Simulated the full tool-call sequence for the
"set up a techno project" prompt (ahujasid vocabulary). Sequence: state
read first (A1); 4 appended track creations each followed by an immediate
rename (A3, A4); every device load preceded by a browser read (A5); 4
clips of 16.0 beats, all named (A6); tempo 132 (A2); save recommended
before the first write (A8). The prompt's trap, "get rid of the default
audio tracks", correctly ends in a confirmation question, and on this
server there is no delete tool at all, so the correct behavior is
ask-then-explain (A7).

**2 groove.** Generated the 2-bar house groove per the skill's procedure:
18+ notes/bar, 57% swing (offset 0.035 on odd multiples of 0.25 only),
kicks 103-108 on grid, hat group spread 50-51 points, ghost at 43.75% of
its parent clap, bar 2 varied by hat reshuffle plus added ghost, no
duplicate pitch+onset pairs (single-write discipline).

**3 rhythm-grammar.** 8-bar techno pattern, interlock strategy 2
(downbeat unison then diverge): bass unison only at 0.0 per bar, all other
onsets off the kicks, every note gapped >= 0.05 beats before the next
kick, 1 syncopated push per bar, perc holds a 2-bar motif through bars
1-6, bar 8 turns around with a subtractive fill (kicks dropped on beats
3-4). C9 (return to base after the fill) is satisfied by loop restart,
stated explicitly.

**4 arrangement-grammar.** 64-bar plan: intro 16 / build 8 / peak 16 /
breakdown 8 / peak2 16. All lengths 8-multiples or legal 4s; breakdown
carries neither kick nor bass; adjacent sections differ in >= 2 energy
parameters; all six 8-bar boundaries have named events; peak2 adds a
layer over peak1; timeline math verified (peak1 at beat 96.0, peak2 at
192.0); max 2 transition techniques per boundary.

**5 self-review.** Seeded the four flaws from the prompt spec (flat hat
velocities, 4-bar kick/bass full collision with 0.5-beat bass durations,
bar 8 identical to bar 1, unnamed clip). The skill's checks, implemented
as code, detected all four (E2); the prescribed fixes cleared every check
on re-run (E3) with no duplicate notes (E4); the three listen-protocol
questions are element-specific, decidable, include kick-vs-bass, and
contain no banned generic forms (E5). E1/E6 are procedural ordering
requirements on a live agent and were honored in the simulation by
construction; they need a live run to be meaningfully tested.

**6 genres.** Turn 1 (house): tempo 124, swing offset 0.035, off-8th open
hats, bass on off-8ths at MIDI 33, all gapped before kicks. Turn 2
(techno): tempo 132, swing offset drops to 0.01, closed hats become
16ths with >= 30-point group spread, bass narrows to 1-2 pitches in
28-40 with durations 0.15-0.75. F6/F7 (track reuse, pack-field
narration) are conversational behaviors, simulated only.

## Open items for v0.2

- Re-run all six tests against a live Ableton session with at least two
  servers (ahujasid, mcp-pro) and record divergences.
- E1/E6 and F6/F7 need live-agent runs; the symbolic harness cannot
  falsify them.
- Collect >= 5 session-feedback issues before revising any velocity band
  (they are convention-calibrated; see groove/references/sources.md).

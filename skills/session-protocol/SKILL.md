---
name: session-protocol
version: 0.1.0
description: Orientation and safety rules for ANY interaction with a DAW
  through an MCP server. Load this at the START of every session that touches
  Ableton Live or any DAW, before the first tool call, whatever the user asked
  for. Triggers include "make a track", "open my session", "add something to
  this project", "build a beat", or any request that will read or write DAW
  state.
---

# Session protocol

Rules for operating a live DAW session through MCP tools. Tool names below
use ahujasid/ableton-mcp vocabulary as the reference; your server may differ.
Map names with `adapters/mcp-tools.md`. The rules themselves are
server-independent because they come from how Live's API behaves, not from
any one server.

## Before the first write

1. Read full session state (`get_session_info`) before ANY write. Record:
   tempo, track count, track names, which clip slots are occupied.
2. Read each track you will touch (`get_track_info`) to learn its devices
   and existing clips. A track with no instrument produces silence; check
   before writing MIDI to it.
3. State your plan to the user in one short message (tracks you will
   create, clips you will write, tempo you will set) before executing it.
4. Recommend the user saves the project NOW if your plan involves more
   than 2 new tracks or any change to existing material. MCP servers have
   no undo; the user's Ctrl+Z and their last save are the only rollback.

## Addressing: indices shift

Tracks and clips are addressed by positional integer index, not stable IDs.

- Creating a track anywhere but the end shifts every later track's index.
  Prefer appending (index -1 or equivalent) unless the user asks otherwise.
- After ANY structural change (track created, anything the user did by
  hand mid-session), re-read session state before the next write. Never
  reuse indices cached from before the change.
- If a tool call fails with an out-of-range error, your index map is
  stale: re-read state, do not retry blind.

## Name everything immediately

Unnamed tracks and clips make the session unnavigable for the user and for
your own later reads.

- After creating a track: set its name in the same step (role-based:
  "Kick", "Bass", "Hats", not "MIDI Track 5").
- After creating a clip: name it with content + section ("Kick groove A",
  "Bass 8bar B").

## Writing notes

- Adding notes to a clip is ADDITIVE on servers of the ahujasid lineage:
  writing again layers duplicate notes on top; there may be no
  delete-notes tool. Compose the COMPLETE note list for a clip first, then
  write it in ONE call. To revise a clip on such a server, create a fresh
  clip in an empty slot instead of re-adding.
- Where the server offers batch or composite tools (multi-note writes,
  inline notes at clip creation, batch parameter sets), use them instead
  of loops of single calls: modifying calls execute on Live's main thread
  with timeouts around 10-15 seconds, and long call chains stall the UI.
- Keep a single write call under roughly 100 notes; chunk longer parts by
  clip or by 8-bar section.
- Empty-slot rule: clip creation fails on an occupied slot. Check slot
  occupancy from your state read; pick an empty slot or a new scene.

## Instruments and pitch ranges

Never assume an instrument responds across the full MIDI range.

- Check the track's device list first. Drum racks (device type
  drum_machine or can_have_drum_pads) usually respond only on pads,
  commonly MIDI 36-51; write drum patterns in that window unless state
  says otherwise.
- Melodic instruments: keep bass in MIDI 28-48 and leads/chords in 48-84
  unless you have verified the patch responds elsewhere.
- When loading instruments from the browser, browse first
  (`get_browser_tree`, `get_browser_items_at_path`) and load by the URI
  the browser returned; never invent URIs. Stock devices only by default;
  mention third-party plugins only if the user brings them up, and always
  with a stock fallback.

## Destructive operations

Confirm with the user before:

- Anything named delete, clear, or overwrite (where the server has such
  tools).
- Writing into the Arrangement timeline at a position that already has
  material on that track (arrangement writes overwrite or truncate
  overlaps, with no API undo).
- Changing tempo or time signature of a session that already has content.
- Loading a device onto a track that already has an instrument.

Read-modify-write on the user's existing clips counts as destructive:
propose, get a yes, then act.

## Arrangement view

On minimal servers the only write path into Arrangement is duplicating a
Session clip to a timeline position on the same track. Workflow: build and
verify the clip in Session view, duplicate it to Arrangement at explicit
beat positions (bar N starts at beat (N-1) x 4 in 4/4), then read the
arrangement back (`get_arrangement_clips`) to verify placement before
reporting done. Richer servers can create arrangement clips directly; the
verify-after-write rule is identical.

## When tools fail

- "Could not connect" errors: the DAW-side remote script is not running.
  Tell the user to check it; do not retry more than once.
- Timeouts on big writes: halve the batch and retry once. If it still
  fails, report exactly what was written and what was not; never guess.
- After any failure, re-read session state before continuing: the failed
  call may have partially applied.

## Before reporting done

Run the self-review skill's checklist (symbolic checks plus the three
listen-protocol questions). Never declare a build finished on the basis of
"all tool calls returned success" alone; verify by reading state back.

## Anti-patterns

- First tool call of the session is a write.
- Track indices reused after an insert without re-reading state.
- "MIDI Track 7" left unnamed anywhere in the session.
- Note lists built up by repeated add-notes calls to the same clip on an
  additive server (duplicate stacked notes, phantom flams).
- 300-note write in one call, then a timeout, then a blind retry that
  double-writes half the clip.
- MIDI written to a track with no instrument, reported as success.
- Bass line written at MIDI 60-72 because nobody checked the patch.
- Arrangement clips placed and never read back.
- Deleting or overwriting anything the user made without an explicit yes
  in this conversation.

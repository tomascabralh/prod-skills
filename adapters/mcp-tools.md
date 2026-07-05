# MCP tool-name adapter

Craft skills speak MIDI/grid ("write these notes to a clip"); this file
maps those operations to concrete tool names per known server. If your
server is not listed, list its tools at session start and map by analogy;
the operations column is the contract.

Verification status: the ahujasid column was read from server source
(2026-07-05, 21 tools). The ableton-mcp-pro column comes from its README
and server source (~59 tools). The uisato column is approximate (~30+
tools, README-level); verify names against the running server before
relying on them.

`n/a` = the server has no tool for it; session-protocol describes the
workarounds (e.g. no note deletion means revise via fresh clips).

| Operation | ahujasid/ableton-mcp | nicholasbien/ableton-mcp-pro | uisato/ableton-mcp-extended |
|---|---|---|---|
| Read session state | `get_session_info` | `get_session_info` | `get_session_info` |
| Read one track | `get_track_info` | `get_track_info` | `get_track_info` |
| Create MIDI track | `create_midi_track` | `create_midi_track` | `create_midi_track` |
| Rename track | `set_track_name` | `set_track_name` | `set_track_name` |
| Create MIDI clip (Session) | `create_clip` | `create_clip` | `create_clip` |
| Write notes to clip | `add_notes_to_clip` | `add_notes_to_clip` | `add_notes_to_clip` |
| Read notes from clip | n/a | `get_clip_notes` | check server |
| Delete clip | n/a | `delete_clip` | check server |
| Duplicate clip | n/a | `duplicate_clip` | check server |
| Rename clip | `set_clip_name` | `set_clip_name` | `set_clip_name` |
| Clip loop settings | n/a | `set_clip_loop` | check server |
| Import audio to slot | `create_audio_clip` (Live >= 12.0.5) | `create_audio_clip` | check server |
| Browse device library | `get_browser_tree`, `get_browser_items_at_path` | same | same |
| Load instrument/effect | `load_instrument_or_effect` | `load_instrument_or_effect` | `load_instrument_from_browser` |
| Load drum kit (composite) | `load_drum_kit` | `load_drum_kit` | check server |
| Read device parameters | n/a | `get_device_parameters` | `get_device_parameters` |
| Set device parameter | n/a | `batch_set_device_parameters` | `set_device_parameter` (0.0-1.0) |
| Delete device | n/a | `delete_device` | check server |
| Mixer (volume/pan/mute/solo) | n/a | `set_track_volume` / `set_track_panning` / `set_track_mute` / `set_track_solo` | check server |
| Sends | n/a | `set_send_level` | check server |
| Automation envelopes | n/a | `set_clip_envelope`, `clear_clip_envelope` | supported; check names |
| Fire / stop Session clip | `fire_clip` / `stop_clip` | `fire_clip` / `stop_clip` | `fire_clip` / `stop_clip` |
| Transport | `start_playback` / `stop_playback` | `start_playback` / `stop_playback` | same |
| Set tempo | `set_tempo` | `set_tempo` | `set_tempo` |
| Switch to Arrangement view | `switch_to_arrangement_view` | (has arrangement suite) | check server |
| Move playhead (beats) | `set_arrangement_time` | `set_song_time` | check server |
| Read arrangement clips | `get_arrangement_clips` | `get_arrangement_clips`, `get_full_arrangement`, `get_arrangement_clip_notes` | check server |
| Write MIDI clip to Arrangement | via `duplicate_to_arrangement` only (same track) | `create_arrangement_midi_clip` (notes inline) | check server |
| Write audio clip to Arrangement | n/a | `create_arrangement_audio_clip` | check server |
| Delete arrangement clip | n/a | `delete_arrangement_clip` | check server |
| Record Session into Arrangement | n/a | `record_arrangement` | check server |
| Undo / redo | n/a | `undo` / `redo` | check server |

## Conventions that differ by server

- **Note format (ahujasid lineage):** list of dicts
  `{pitch, start_time, duration, velocity, mute}`; `start_time` and
  `duration` in beats (floats), velocity int 1-127.
- **Additive writes:** on ahujasid's server `add_notes_to_clip` layers
  onto existing notes and there is no delete path. Servers with
  `get_clip_notes`/`delete_clip` allow true read-modify-write. Check
  which world you are in before revising clips.
- **Middle C naming:** conventions differ across docs (C3 = 60 vs C3 =
  48). Always reason in raw MIDI numbers; only translate to note names
  when talking to the user.
- **Device parameters:** where supported, values are normalized 0.0-1.0,
  not real units. When a craft or genre instruction gives real units, you
  must estimate the normalized value and say so.
- **Special track indices (mcp-pro):** master = -1, returns = -2/-3. Do
  not assume on other servers.
- **Timeouts:** ahujasid lineage runs modifying commands on Live's main
  thread with roughly 10-15 s timeouts. Chunk large writes (see
  session-protocol).

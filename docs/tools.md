# Taiz VJ MCP — tools, safety and conventions

## Safety

- **This PC only.** Requests from other addresses are refused, as for the rest of the UI. Requests that come through the LAN remote (phones and tablets) are always refused on `/mcp`.
- **DNS rebinding.** A request with an `Origin` header is accepted only from `localhost`, `127.0.0.1` or `[::1]`.
- **Sessions.** `initialize` returns an `Mcp-Session-Id`. If a client sends an unknown or ended id, it gets `404` and starts again. `DELETE /mcp` ends a session.
- **Live output.** `trigger_*`, `stop_*`, `play_file`, `set_master` and `set_tempo` change the LED at once. During a show, the AI should ask the operator first. To look at a clip without the LED, use `preview_clip` and then `snapshot(source=preview)`.
- **Destructive tools** are marked `destructiveHint: true` and say so in their description: `clear_cell`, `remove_layer`, `clear_layer_clips`, `remove_column`, `clear_column`, `remove_deck`, `remove_effect`, `set_cues`, `set_mappings`, `open_show` and `raw_command`.
- **Undo.** `undo` and `redo` (up to 50 steps) take back show edits: cells, layers, columns, decks, effects, output, cues and mappings. They do not take back playback.
- **Opening and saving.** `open_show` is refused while the show has unsaved changes, unless `discard_unsaved=true` is given. `save_show` will not write over another existing file unless `overwrite=true` is given. The previous save is kept as `<file>.bak`.
- **Paths.** Network (UNC) paths are refused.
- **`raw_command`** refuses `quit`.

## Conventions

- All numbers are 1-based. Layer 1 is the **bottom** layer.
- Cell, trigger and column tools take an optional `deck`, which defaults to the deck shown now. Some engine commands work only on the shown deck: trigger, column, rename column, insert, remove or clear a column, and clear a layer's clips. When one of these is given another deck, the tool shows that deck first and says so in its result (`note`).
- Results are short JSON. Edits return what changed as `{field: {from, to}}`. Tool failures come back as `isError: true` with the engine's error text. Protocol problems come back as JSON-RPC errors.

## Tools

| Group | Tools |
|---|---|
| Look (read-only) | `get_overview`, `get_layer`, `get_clip`, `find_clips`, `check_show`, `get_state`, `list_effects`, `get_effects`, `get_output`, `get_cues`, `get_mappings`, `list_media`, `snapshot` (JPEG of the canvas, a screen or the Preview, at most 1024 px wide) |
| Play (live) | `trigger_clip`, `trigger_column`, `stop_layer`, `stop_all`, `play_file`, `seek`, `cue_point` (jump / set / clear 1..8), `preview_clip` (never on the LED), `set_master` (master + crossfader), `set_tempo` (BPM, ×/÷, tap, resync) |
| Cells | `set_clip` (new file or settings: speed, beats, loop, dir, in/out, fit, x/y/scale/rot, opacity, blend, chan, trig, autopilot, tc, cues), `add_clips` (a list of files or a folder into consecutive columns), `clear_cell` |
| Layers | `set_layer` (opacity, master, blend, fade_ms, transition, bypass, ignore_column, side, autopilot, group, fit, w/h, x/y/scale/rot), `add_layer` (at / copy), `remove_layer`, `clear_layer_clips` |
| Columns / decks | `add_column` (at / copy), `remove_column`, `clear_column`, `rename` (show / deck / column / layer), `add_deck`, `remove_deck`, `select_deck` |
| Effects | `add_effect`, `set_effect` (named parameters, mix, on, animation, move), `remove_effect`. Each works on a clip, a layer or the whole show. |
| Show | `set_canvas` (size + fps), `set_slice`, `set_cues`, `set_mappings`, `undo`, `redo`, `save_show`, `open_show`, `raw_command` (advanced) |

Effect parameters use names, for example `color`: brightness, contrast, saturation, hue, and `strobe`: rate, on_time. `list_effects` lists every type with its names, defaults and ranges, plus the operator's own HLSL effects (`type: "user"`, `name: <id>`).

There is no "new show" tool, because the engine has no such command. Layer groups and audio input can be set through `raw_command` (`add_group`, `group`, `set_audio`, ...).

## Resources and prompts

- Resources: `taiz://overview`, `taiz://comp` (full composition JSON), `taiz://state` and `taiz://output`.
- Prompts:
  - `build_show_from_folder(folder, layer?, save_as?)`: fills a layer's columns from a folder, checks the result and asks before saving.
  - `check_show`: a pre-show check that reports problems and proposed fixes without changing anything.

## Quick test with curl

```
curl -s -X POST http://localhost:8090/mcp -d "{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"initialize\",\"params\":{\"protocolVersion\":\"2025-06-18\"}}"
curl -s -X POST http://localhost:8090/mcp -d "{\"jsonrpc\":\"2.0\",\"id\":2,\"method\":\"tools/call\",\"params\":{\"name\":\"get_overview\",\"arguments\":{}}}"
```

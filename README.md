# Taiz VJ — MCP server for AI assistants

**Taiz VJ** is a media server for LED walls and projectors. It has an **MCP (Model Context Protocol) server built in**, so any MCP-capable AI assistant can look at a running show and control it: Claude, Cursor, VS Code (Copilot), Windsurf, Gemini CLI, OpenAI Codex CLI, Cline, LM Studio and others.

> “Play the Fractal column, set the Shapes layer to 90 % with Add blend, check the show for problems, then look at the LED and tell me what it shows.”

![A real session: Claude Code controls a running Taiz VJ over MCP and looks at the LED picture](docs/ai-session.jpg)

- **49 tools**: clips, columns, layers, decks, effects, slices, timecode cues, MIDI/OSC/DMX mappings, saving and opening shows.
- **It sees the LED**: `snapshot` returns a JPEG of the canvas, a screen or the Preview, so the assistant can describe and check the output.
- **Show check**: missing files, clips that fail, FPS, unsaved changes.
- **Safe by default**: this PC only, destructive tools are marked, show edits have Undo (50 steps).
- **Nothing to install**: the server is part of Taiz VJ. There is no package in this repository to run; it holds the connection settings for each AI client and the tool reference.

## Requirements

1. Taiz VJ running on this PC (Windows 10/11). Download: the Taiz VJ website.
2. An MCP client on the **same PC**. The server answers only on `localhost` (requests from the network are refused).

Address: **`http://localhost:8090/mcp`** (MCP Streamable HTTP; protocol versions 2025-06-18, 2025-03-26, 2024-11-05). If you started Taiz VJ on another port, change `8090` in the examples.

## Connect your AI assistant

| Client | How |
|---|---|
| **Claude Code** | `claude mcp add --transport http taiz-vj http://localhost:8090/mcp` |
| **Claude Desktop** | [`configs/claude-desktop.json`](configs/claude-desktop.json) → `claude_desktop_config.json` (Settings → Developer → Edit Config). It bridges with `mcp-remote` and needs Node.js. Custom connectors in Settings → Connectors are reached from the cloud, so they cannot see `localhost`. |
| **Cursor** | [`configs/cursor.json`](configs/cursor.json) → `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project) |
| **VS Code (GitHub Copilot agent mode)** | [`configs/vscode-mcp.json`](configs/vscode-mcp.json) → `.vscode/mcp.json` |
| **Windsurf** | [`configs/windsurf.json`](configs/windsurf.json) → `~/.codeium/windsurf/mcp_config.json` |
| **Gemini CLI** | [`configs/gemini-cli-settings.json`](configs/gemini-cli-settings.json) → merge into `~/.gemini/settings.json` |
| **OpenAI Codex CLI** | [`configs/codex-config.toml`](configs/codex-config.toml) → `~/.codex/config.toml` (bridges with `mcp-remote`, needs Node.js) |
| **Cline** | [`configs/cline.json`](configs/cline.json) → Cline’s MCP settings |
| **LM Studio** (local models) | [`configs/lm-studio.json`](configs/lm-studio.json) → LM Studio’s `mcp.json` |
| **Any other client** | Streamable HTTP clients: the URL above. Clients that only start local (stdio) servers: `npx -y mcp-remote http://localhost:8090/mcp` |

ChatGPT’s connectors need a public HTTPS server; Taiz VJ deliberately does not expose the show to the internet, so use one of the local clients above.

### Check that it answers

```
curl -s -X POST http://localhost:8090/mcp -d "{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"initialize\",\"params\":{\"protocolVersion\":\"2025-06-18\"}}"
```

## Good first prompts

- “Give me an overview of the show.”
- “Check the show before tonight and list problems with proposed fixes. Don’t change anything.”
- “Fill layer 2 with the videos in D:\Shows\Intro, one per column, then show me the result.”
- “Put the Preview on column 3 and tell me what it looks like — don’t touch the LED.”
- “Add a slow hue-rotate effect to layer 3 and take a snapshot.”

During a live show, tell the assistant to ask before anything that changes the LED (`trigger_*`, `stop_*`, `set_master`, …).

## Tools, safety, conventions

See [docs/tools.md](docs/tools.md).

---

## Монгол

**Taiz VJ** нь LED дэлгэц, проекторт зориулсан медиа сервер бөгөөд дотроо **MCP сервертэй**. Claude, Cursor, VS Code, Windsurf, Gemini CLI, Codex CLI, Cline, LM Studio гэх мэт MCP дэмждэг AI туслахаар ажиллаж буй show-оо харж, удирдана.

- Хаяг: `http://localhost:8090/mcp`. AI програм Taiz VJ-тэй **нэг компьютер дээр** байх ёстой (сүлжээнээс хандахыг хаадаг).
- Холбох тохиргоо: дээрх хүснэгт, `configs/` хавтас.
- 49 хэрэгсэл, LED-ийн зургийг `snapshot`-аар хардаг, устгах үйлдлүүд тэмдэглэгээтэй, show-ийн өөрчлөлт бүр Undo-той.

## Contact / Холбоо барих

hello@taizshow.com · https://taizshow.com

## License

The files in this repository (documentation and example configurations) are MIT licensed. Taiz VJ itself is a separate product with its own licence.

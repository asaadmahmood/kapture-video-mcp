# Kapture Video

<img src="https://kapture.video/logo.png" alt="Kapture logo" width="64" height="64">

Local MCP server built into the [Kapture](https://kapture.video) Mac screen recorder, so AI agents can record, edit, caption and export videos on-device.

> **Not** [williamkapke/kapture](https://github.com/williamkapke/kapture) (an unrelated Chrome DevTools MCP, also published on npm as `kapture-mcp`). This repository documents the MCP server inside Kapture, the native macOS screen recorder at [kapture.video](https://kapture.video).

This repository contains **documentation and the MCP manifest only**. It does not include the Kapture app source. The server ships inside the Mac app and is available while the app is running.

## How it works

While Kapture is running it serves the [Model Context Protocol](https://modelcontextprotocol.io/) over HTTP on the loopback interface:

```
http://127.0.0.1:8787/mcp?token=YOUR_TOKEN
```

- Bound to `127.0.0.1` only — recordings never leave the machine
- Token-gated (`token=` query parameter or `Authorization: Bearer`)
- Token and ready-made client commands live in **Kapture → Settings → Automation** (`⌘,`). The editor toolbar MCP button opens the same pane.
- Official docs: [kapture.video/help/mcp](https://kapture.video/help/mcp/)
- Live tool reference, generated from the same manifest the app serves: [kapture.video/help/mcp/tools](https://kapture.video/help/mcp/tools/) — **46 tools**

Clients with first-class support in the app: Claude Code, Codex, Cursor, and Claude Desktop.

## Install

1. [Download Kapture](https://kapture.video/download) for Mac (Apple silicon, macOS 14 or later) and leave it running.
2. Open **Kapture → Settings → Automation** (`⌘,`) and copy the pre-filled command for your client (the token is already filled in).
3. Restart the client.

### Claude Code

```bash
claude mcp add --transport http kapture "http://127.0.0.1:8787/mcp?token=YOUR_TOKEN"
```

### Codex

Kapture can add itself: the Codex row in Settings → Automation has a **Connect** button. It writes the entry into `~/.codex/config.toml` (used by the Codex app in ChatGPT, the Codex extension, and the `codex` CLI). Start a new Codex thread afterwards, and keep Kapture running.

From the command line, this does the same thing:

```bash
codex mcp add kapture --url "http://127.0.0.1:8787/mcp?token=YOUR_TOKEN"
```

### Cursor and other HTTP MCP clients

Add this URL:

```
http://127.0.0.1:8787/mcp?token=YOUR_TOKEN
```

JSON shape for clients that take config:

```json
{
  "mcpServers": {
    "kapture": {
      "type": "http",
      "url": "http://127.0.0.1:8787/mcp?token=YOUR_TOKEN"
    }
  }
}
```

### Claude Desktop

Do **not** use Settings → Connectors → Add custom connector. That dialog adds a remote connector: Anthropic’s servers call the URL, so they cannot reach `127.0.0.1`, and the dialog also refuses anything that is not `https`. The address is local on purpose.

Use the **Connect** button in Kapture → Settings → Automation. It writes the entry into Claude Desktop’s config, leaves any other servers in that file alone, and turns into **Remove** so you can take it out again. Quit and reopen Claude Desktop afterwards, and keep Kapture running.

If you would rather configure it by hand, the file is `~/Library/Application Support/Claude/claude_desktop_config.json` (Settings → Developer → Edit Config), and the entry is:

```json
{
  "mcpServers": {
    "kapture": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "http://127.0.0.1:8787/mcp?token=YOUR_TOKEN"]
    }
  }
}
```

`mcp-remote` bridges Kapture’s HTTP server to the stdio transport Claude Desktop launches. Restart Claude Desktop afterwards. Kapture must be running for the tools to appear.

The same `mcp-remote` config works for other clients that cannot speak HTTP MCP.

### Token and port

`YOUR_TOKEN` is the token from the bottom of the Automation pane. Clients may also send `Authorization: Bearer YOUR_TOKEN` instead of the query parameter. The default port is `8787` and can be changed in the same pane. Regenerating the token in the app updates the Connect-button entries so the connection does not quietly stop working.

## Tools

46 tools, generated from the same manifest the app serves. The full reference, with arguments and behaviour, is at [kapture.video/help/mcp/tools](https://kapture.video/help/mcp/tools/).

### App and recording

| Tool | What it does |
| --- | --- |
| `get_app_status` | Where Kapture is right now: recording state, whether the editor is open, the active project, and permission status. |
| `get_permissions` | Status of every macOS permission Kapture uses. |
| `request_permission` | Asks for one permission, optionally opening System Settings. |
| `activate_app` | Brings Kapture to the front, optionally opening a specific window. |
| `list_capture_sources` | Displays, windows, cameras and microphones available to record. |
| `start_recording` | Starts a screen recording. Returns once capture is live. |
| `control_recording` | Pause, resume, stop, discard or restart the running recording, or stamp a marker. |
| `get_recording_status` | State, elapsed time and countdown of the current recording. |

### Projects and timelines

| Tool | What it does |
| --- | --- |
| `list_projects` | Recently opened projects plus every `.kapture` package in the auto-save folder. |
| `open_project` | Opens a project in its own editor window. |
| `make_project_from_take` | Promotes an appended take to a project of its own. |
| `open_video` | Opens an mp4/mov (or similar) as a new Kapture project. |
| `get_project` | The full editable state of an open project. |
| `save_project` | Writes the project to its `.kapture` package. |
| `manage_timelines` | Alternative cuts of the same recording; nest, insert or extract clips. |
| `get_edit_state` | The complete editable model of one timeline, with stable ids and a revision. |
| `apply_edit_batch` | Up to 500 clip, audio-clip and settings patches in one request. |
| `manage_shortcuts` | Lists, sets or resets editor and recording shortcuts. |

### Playback and timeline edits

| Tool | What it does |
| --- | --- |
| `control_playback` | Starts or stops preview playback. |
| `set_playhead` | Moves the preview playhead. |
| `run_editor_action` | Runs any keyboard-reachable editor verb by name. |
| `trim_timeline` | Sets the in and out points of the recording. |
| `split_at` | Adds an edit point, cutting the clip in two without removing media. |
| `delete_range` | Ripple-deletes a span on every lane and shortens the output. |
| `set_speed` | Applies a speed multiplier (0.25–8) to a range or the trimmed timeline. |
| `reset_timeline_edits` | Clears trim, cuts, splits and speed ramps. Zooms, masks and captions stay. |

### Zooms, masks and markers

| Tool | What it does |
| --- | --- |
| `manage_zooms` | Zoom keyframes; `auto` rebuilds them from cursor and keyboard activity. |
| `manage_masks` | Blur or spotlight a rectangle of the frame. |
| `manage_markers` | Timeline markers (flags) that bookmark moments. |

### Look and sound

| Tool | What it does |
| --- | --- |
| `set_canvas` | Aspect ratio, output size, background, padding, crop, corner radius, shadow and 3D tilt. |
| `set_cursor` | How the recorded pointer is drawn. |
| `set_camera` | The webcam overlay. |
| `set_audio` | Track levels and processing: mic, system audio, music, ducking and noise reduction. |
| `manage_audio` | Import, list or delete narration on the audio lane. |
| `manage_captions` | On-device transcription and caption editing. |
| `set_shortcuts_overlay` | The key-cap overlay built from captured keystrokes. |
| `manage_presets` | Saved looks reusable across projects. |

### Clips and analysis

| Tool | What it does |
| --- | --- |
| `manage_clips` | Pictures, movies, titles and shape annotations on the timeline. |
| `analyze_timeline` | Suggested highlight ranges from transcript, markers, zooms and activity. |
| `create_reels` | Cuts several standalone timelines from the open recording or imported video. |

### Export

| Tool | What it does |
| --- | --- |
| `list_export_presets` | Export presets and quality tiers, with an estimated file size. |
| `export_video` | Starts an export and returns a job id immediately. |
| `get_export_status` | Progress of an export job. |
| `cancel_export` | Stops a running export and deletes the partial file. |
| `export_still_frame` | Writes one composed frame as a PNG. |
| `get_export_history` | Everything exported from this project, plus this session’s jobs. |

## Manifest

[`server.json`](./server.json) is the MCP server metadata document (schema `2025-12-11`). Publishing it to the [official MCP Registry](https://modelcontextprotocol.io/registry/quickstart) still requires a public package or a public remote URL; Kapture’s server is local-only (`127.0.0.1`), so this file is kept here as the source of truth for name, description and docs links.

## Pricing

Recording and editing are free with no account. Free exports go up to 1080p at 30 fps with a watermark; all 46 agent tools are included. Pro is $10 per month or a $99 one-time licence for watermark-free exports up to 4K and 60 fps, with one licence covering two Macs. The $99 licence includes twelve months of new versions; the copy you have keeps working after that window.

## Links

- Product: [kapture.video](https://kapture.video)
- Download: [kapture.video/download](https://kapture.video/download)
- MCP docs: [kapture.video/help/mcp](https://kapture.video/help/mcp/)
- Tool reference: [kapture.video/help/mcp/tools](https://kapture.video/help/mcp/tools/)
- Feature page: [kapture.video/features/mcp-agents](https://kapture.video/features/mcp-agents/)
- Contact: [asaadmahmood@thesmallsquare.com](mailto:asaadmahmood@thesmallsquare.com)

## License

The documentation and `server.json` manifest in this repository are licensed under the [MIT License](./LICENSE). The Kapture Mac application is proprietary software of The Small Square LLC and is not included in this repository.

# overlay-controller

A transparent desktop overlay service for multi-monitor homelab installations. Layers dashboard content (Grafana, etc.) on top of ambient MPV video backgrounds, with per-monitor show/hide control via REST API.

Designed as a sibling service to [`mpv-controller`](../mpv-controller): systemd-managed, REST-controlled, composable with any upstream automation tool (Bitfocus Companion, scripts, `curl`).

## Status

**Pre-MVP.** Scaffolding in progress. See [`PRD.md`](./PRD.md) and [`stories.md`](./stories.md) for scope.

## Architecture

- **Runtime**: Electron (single process, multiple `BrowserWindow` instances — one per monitor)
- **Display server**: X11 (Wayland not supported)
- **Content**: Configurable URL per monitor; Grafana kiosk mode is the intended default
- **Control plane**: Express REST API in the Electron main process
- **Deployment**: systemd user service

See [`adrs/`](./adrs) for the rationale behind each major decision.

```
┌──────────────────────────────────────────────────────────────┐
│  overlay-controller (Electron, single process)               │
│                                                              │
│  ┌────────────────────┐      ┌────────────────────┐          │
│  │ BrowserWindow      │      │ BrowserWindow      │          │
│  │ id: horizontal     │      │ id: vertical       │          │
│  │ transparent        │      │ transparent        │          │
│  │ always-on-top      │      │ always-on-top      │          │
│  │ click-through      │      │ click-through      │          │
│  │ iframe → Grafana   │      │ iframe → Grafana   │          │
│  └────────────────────┘      └────────────────────┘          │
│                                                              │
│  Express REST server ◄── HTTP ── Companion / curl / anything │
└──────────────────────────────────────────────────────────────┘
         │                               │
         ▼                               ▼
  ┌─────────────┐                ┌─────────────┐
  │  Monitor 1  │                │  Monitor 2  │
  │ Horizontal  │                │  Vertical   │
  │  (MPV bg)   │                │  (MPV bg)   │
  └─────────────┘                └─────────────┘
```

## Requirements

- Ubuntu (or derivative) with X11 session
- Node.js ≥ 20 LTS
- A picom/compositor capable of compositing transparent windows (most stock Ubuntu desktops satisfy this)
- A reachable Grafana instance (or any HTTP content URL)

## Installation

```bash
# Clone and install
git clone <repo-url> overlay-controller
cd overlay-controller
npm install

# Copy and edit configuration
cp config.example.json config.json
$EDITOR config.json

# Install systemd user service
mkdir -p ~/.config/systemd/user/
cp systemd/overlay-controller.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now overlay-controller
```

## Configuration

`config.json`:

```json
{
  "server": {
    "port": 8765,
    "host": "127.0.0.1"
  },
  "monitors": [
    {
      "id": "horizontal",
      "display": 0,
      "url": "http://localhost:3000/d/overlay-horizontal/home?kiosk"
    },
    {
      "id": "vertical",
      "display": 1,
      "url": "http://localhost:3000/d/overlay-vertical/home?kiosk"
    }
  ]
}
```

- `display`: zero-indexed display number as reported by Electron's `screen.getAllDisplays()`. Run with `--list-displays` to see available displays and their indices.
- `id`: arbitrary string used as the monitor identifier in the REST API path.
- `url`: initial content URL loaded into that monitor's overlay window.

## REST API

Base URL: `http://<host>:<port>`

### `GET /status`

Returns the current state of all monitors.

```json
{
  "service": "overlay-controller",
  "version": "0.1.0",
  "uptime_seconds": 1234,
  "monitors": [
    { "id": "horizontal", "mode": "hide", "display": 0, "url": "..." },
    { "id": "vertical",   "mode": "show", "display": 1, "url": "..." }
  ]
}
```

### `POST /monitor/:id/mode`

Sets the mode for the given monitor.

**Request:**
```json
{ "mode": "show" }
```

Valid modes: `show`, `hide`.

**Response:**
```json
{ "id": "horizontal", "mode": "show" }
```

**Errors:**
- `404` if `:id` does not match a configured monitor
- `400` if the mode is not `show` or `hide`

### Example usage

```bash
# Show the horizontal overlay
curl -X POST http://localhost:8765/monitor/horizontal/mode \
  -H 'Content-Type: application/json' \
  -d '{"mode":"show"}'

# Hide it
curl -X POST http://localhost:8765/monitor/horizontal/mode \
  -H 'Content-Type: application/json' \
  -d '{"mode":"hide"}'

# Check status
curl http://localhost:8765/status
```

## Development

```bash
# Run directly (not as systemd service)
npm start

# Run with debug logging
DEBUG=overlay-controller:* npm start

# List available displays
npm run list-displays
```

## Related Services

This service is part of a small family of REST-controlled homelab services:

- **`mpv-controller`** — Manages the MPV video background layer. Companion to this service. **Note:** requires a configuration change to launch MPV with `--no-border --geometry=100%x100%` rather than `--fullscreen` for correct overlay stacking. See [ADR-0006](./adrs/0006-mpv-windowing-mode.md).
- **Grafana** — Provides the actual dashboard content. Managed independently.
- **Bitfocus Companion** — Typical upstream orchestrator, calls this service's REST API via the Generic HTTP module.

## License

TBD.

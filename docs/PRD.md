# overlay-controller — Product Requirements Document

## 1. Overview

`overlay-controller` is a transparent desktop overlay service for a multi-monitor homelab installation. It layers dashboard content (initially Grafana) on top of ambient MPV video backgrounds, with per-monitor show/hide control exposed over a REST API.

The system is designed to be composable with existing homelab services — in particular, it follows the same architectural pattern as `mpv-controller` (systemd service + REST API, decoupled from any specific orchestration layer).

## 2. Problem Statement

The homelab currently runs fullscreen MPV instances on two monitors as animated/shader-driven video backgrounds. There is no mechanism to overlay live dashboard content (system metrics, media status, time, etc.) on top of these backgrounds. The existing `mpv-controller` service manages the video layer but has no responsibility for foreground/UI composition.

A separate service is needed to compose dashboard content on top of the video layer, with remote control decoupled from any specific upstream automation tool.

## 3. Goals

- Render a transparent, always-on-top, click-through overlay on each monitor.
- Embed Grafana dashboards (kiosk mode) as the primary content surface.
- Expose a REST API for remote show/hide control, per monitor.
- Run as a systemd service, matching the operational pattern of `mpv-controller`.
- Be independently composable — no hard coupling to Bitfocus Companion, `mpv-controller`, or any specific dashboard tool.

## 4. Non-Goals (MVP)

- DRM-protected streaming content (Netflix, Hulu, Disney+, etc.) within the overlay — Firefox remains the streaming surface.
- In-app content composition modes (e.g., "minimal strip"). Content variation is owned by Grafana dashboard design, not this service.
- Authentication on the REST API. The service is bound to the homelab's trusted network.
- Wayland support.
- Automatic dashboard switching, scheduling, or triggers. The service responds to explicit REST calls.
- UI for configuration. Configuration is file-based.

## 5. User & System Context

**Operator**: Single user (homelab owner) managing a two-monitor installation.

**Host environment**:
- Ubuntu (originally Ubuntu Server, compositor added after the fact)
- X11 session
- Two physical monitors: one horizontal, one vertical
- Existing services on the same host: `mpv-controller`, two MPV instances (one per monitor), Grafana

**Upstream trigger**: Bitfocus Companion is the expected caller for REST endpoints, but the service must not assume Companion is the only client.

## 6. Functional Requirements

### FR-1: Per-monitor transparent overlay
The service renders a transparent, frameless, always-on-top, click-through window on each configured monitor. When hidden, the window is not visible and does not consume visible screen area.

### FR-2: Content rendering via Grafana
Each overlay window loads a configurable URL, with Grafana (kiosk mode) as the intended default. The service does not implement dashboard composition logic itself.

### FR-3: REST API for control
The service exposes HTTP endpoints to query status and set per-monitor visibility mode:

```
GET  /status
POST /monitor/:id/mode   { "mode": "show" | "hide" }
```

Monitor IDs are configurable (initial values: `horizontal`, `vertical`).

### FR-4: Configuration via file
Monitor identifiers, physical display assignment, content URLs, and server port are defined in a configuration file read at startup.

### FR-5: Systemd service management
The service ships with a systemd unit file and is manageable via standard `systemctl` commands (start, stop, restart, status, enable).

### FR-6: Z-order guarantee
The overlay must stack above the MPV video layer at all times when in `show` mode. This requires a coordinated change to `mpv-controller` to launch MPV with `--no-border --geometry=100%x100%` rather than `--fullscreen` (see ADR-0006).

## 7. Non-Functional Requirements

### NFR-1: Availability
The service must auto-restart on crash (systemd `Restart=on-failure`). The service must survive individual BrowserWindow crashes without taking down the whole process.

### NFR-2: Startup time
The service must reach API-ready state within 10 seconds of systemd start on the target hardware.

### NFR-3: Resource footprint
Steady-state memory consumption should remain under 500 MB combined for both overlay windows when idle (not actively rendering expensive content). CPU usage at idle should be negligible when windows are hidden.

### NFR-4: Input pass-through
Overlay windows must never capture mouse or keyboard input. The underlying desktop, MPV, and any other applications remain fully interactive while the overlay is visible.

### NFR-5: Observability
The service must log to stdout/stderr (captured by `journalctl`). Log output must clearly indicate API calls received, window state transitions, and any render/load failures.

### NFR-6: Decoupling
No REST endpoint, config field, or code path may reference Companion, `mpv-controller`, or any specific upstream client by name. The service must be operable via `curl` alone.

### NFR-7: Configuration reload
Config changes require a service restart. Hot-reload is explicitly out of scope for MVP.

### NFR-8: Single-host scope
The service runs on a single host and controls only the displays attached to that host. Remote display management is out of scope.

## 8. Acceptance Criteria (MVP)

The MVP is considered complete when all of the following are demonstrably true:

1. **Installed as systemd service**: `systemctl start overlay-controller` launches the service and `systemctl status` shows it as active.
2. **Both monitors detected**: On startup, both the horizontal and vertical monitors are detected and an overlay window is positioned correctly on each.
3. **Default state is hidden**: On startup, both overlays are hidden.
4. **Show works**: `POST /monitor/horizontal/mode` with `{"mode":"show"}` makes the horizontal overlay visible with the configured Grafana URL rendered.
5. **Hide works**: `POST /monitor/horizontal/mode` with `{"mode":"hide"}` makes the horizontal overlay disappear.
6. **Monitors are independent**: Changing one monitor's mode does not affect the other.
7. **Stacking order is correct**: When MPV is running (with the updated launch flags from ADR-0006) and the overlay is in `show` mode, the overlay is visible on top of the MPV video.
8. **Click-through works**: When the overlay is visible, clicking anywhere on the overlay passes through to MPV or the desktop beneath it.
9. **Status endpoint is accurate**: `GET /status` returns the current mode of both monitors and matches observed window visibility.
10. **Survives content failure**: If Grafana is unreachable, the overlay window still opens (showing a blank/error state) and the service remains responsive to further API calls.

## 9. Future Considerations

Tracked in the stories backlog; called out here for awareness:

- DRM-capable streaming surface (Widevine via bundled Chromium or handoff process)
- REST authentication (token or mTLS)
- Hot-reload of configuration
- Dynamic monitor addition without restart
- Multiple content URLs per monitor with selector API
- Metrics endpoint for Prometheus scraping
- Web-based admin UI

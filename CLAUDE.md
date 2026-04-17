# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

`overlay-controller` is a transparent desktop overlay service for multi-monitor homelab setups. It layers Grafana dashboards (or any HTTP content) on top of MPV video backgrounds using Electron. Per-monitor show/hide control is exposed via a REST API.

**Current status:** Pre-MVP (documentation and ADRs exist; implementation not yet started).

## Workflow Requirements

**Every change must be tracked by a GitHub issue.** No commits without an associated issue.

- Before starting work, check for an existing GitHub issue using the `github-issues` skill or MCP GitHub tools
- If no issue exists, create one before making changes
- Reference the issue number in all commit messages (e.g., `Fix data ingestion reconnect logic (#12)`)
- Issue comments are the canonical execution log while work is in progress.
  - Add comments at meaningful milestones, such as:
    - Scope clarified and implementation plan finalized
    - First implementation pass complete
    - Tests added/updated and results captured
    - Blocker discovered or dependency identified
    - Handoff to another agent/person
  - In the same update cycle, keep the issue body current:
    - Update checklist progress
    - Update notes/decisions sections
    - Add or revise blockers/dependencies
  - Ensure handoff quality:
    - A new contributor should be able to read the issue and resume work immediately
    - Include what changed, what is left, and where to continue
    - Reference repo state when relevant (branch, PR, commit, failing test, artifact)
- Ensure issues are updated and closed when work is complete


## Stack

- **Electron** — manages transparent, always-on-top, click-through BrowserWindows (one per monitor)
- **Express** — REST API in the Electron main process
- **X11 only** — Wayland deferred to post-MVP
- **Node.js ≥ 20 LTS**

## Planned Commands (once implemented)

```bash
npm install                                  # Install dependencies
npm start                                    # Run directly
npm run list-displays                        # Enumerate displays and their indices
DEBUG=overlay-controller:* npm start         # Run with debug logging
```

## Architecture

Single Electron process with one `BrowserWindow` per configured monitor. The Express REST server runs inside the main process. Windows are transparent, always-on-top, and click-through so input passes to the underlying MPV background.

MPV must launch with `--no-border --geometry=100%x100%` (not `--fullscreen`) so the Electron overlay can stack above it — see `docs/adrs/0006-mpv-windowing-mode.md`.

Key ADRs in `docs/adrs/`:
- `0001` — Why Electron (vs. bare Chromium, eww, Conky)
- `0002` — Single process, multiple BrowserWindows
- `0003` — Express REST for control plane
- `0004` — Content composition owned by Grafana, not this service
- `0005` — X11-only for MVP
- `0006` — MPV windowing mode requirement

## Configuration

Copy `config.example.json` → `config.json`. The `display` index is zero-based from `screen.getAllDisplays()`. The `id` string is used in REST API paths.

```json
{
  "server": { "port": 8765, "host": "127.0.0.1" },
  "monitors": [
    { "id": "horizontal", "display": 0, "url": "http://localhost:3000/d/..." },
    { "id": "vertical",   "display": 1, "url": "http://localhost:3000/d/..." }
  ]
}
```

## REST API

| Method | Path | Body | Notes |
|--------|------|------|-------|
| `GET`  | `/status` | — | Returns uptime + per-monitor state |
| `POST` | `/monitor/:id/mode` | `{"mode":"show"\|"hide"}` | 404 unknown id, 400 invalid mode |

## Implementation Order (from `stories.md`)

1. Project scaffold → config loading → display detection → BrowserWindow creation → show/hide methods → REST server → `/status` → `/monitor/:id/mode` → logging → click-through verification
2. URL loading per window + failure handling
3. Systemd user service unit + journald logging
4. Update sibling `mpv-controller` for new MPV flags
5. README polish + integration example

## Systemd

```bash
cp systemd/overlay-controller.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now overlay-controller
```

## Non-Functional Targets

- API ready in < 10 s after launch
- < 500 MB RAM (both overlays idle)
- No CPU usage when windows hidden
- No references to Companion or mpv-controller in source code
- Config reload requires restart (no hot-reload for MVP)

# ADR-0001: Use Electron as the overlay framework

## Status

Accepted

## Context

The `overlay-controller` service must render transparent, always-on-top, click-through windows on a Linux/X11 host. The content surface is Grafana (and potentially other web-based dashboards), which argues for a browser-based rendering pipeline.

Candidate approaches considered:

1. **Electron** — embeds Chromium + Node.js, provides window management APIs for transparency, always-on-top, multi-display positioning, and click-through via `setIgnoreMouseEvents`.
2. **Bare Chromium in `--app` mode** — lighter footprint, but harder to script programmatically for show/hide, harder to expose a REST API from within the same process.
3. **eww** (Elkowar's Wacky Widgets) — purpose-built Linux widget system, but not designed to embed a full Grafana dashboard iframe; also uses a custom Lisp DSL which would add an unfamiliar configuration surface.
4. **Conky** — lightweight, X11-native, but not suitable for embedding web content or building interactive dashboard surfaces.

## Decision

Use **Electron** as the framework for `overlay-controller`.

## Consequences

**Positive:**
- Single runtime owns window management, web content rendering, and the REST API, simplifying the process model and systemd footprint.
- Native APIs for transparency, always-on-top, click-through, and multi-display targeting.
- Familiar JavaScript/Node.js ecosystem; Express is a straightforward choice for the REST surface.
- Well-documented pattern for systemd-managed Electron services.

**Negative:**
- Heavier resource footprint than a bare Chromium window. One Chromium instance is spun up even when both overlays are hidden. Mitigated by the NFR-3 memory target (< 500 MB idle).
- Widevine DRM is not shipped with Electron. Any future streaming content requiring DRM will need an alternative approach (separate Chromium process, or bundling the Widevine library). Deferred to backlog.
- Electron release cadence requires periodic dependency updates. Acceptable for a homelab service.

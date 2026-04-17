# ADR-0002: Single app with multiple BrowserWindows

## Status

Accepted

## Context

The installation has two monitors, each needing its own overlay surface. Two process architectures were considered:

1. **One app per monitor** — two separate Electron instances, each with its own config file, systemd unit, and REST port. Each knows about exactly one display.
2. **Single app, multiple BrowserWindows** — one Electron process owns one `BrowserWindow` per configured monitor, with a single REST API namespaced by monitor ID.

Option 1 is conceptually simpler per-instance but adds operational overhead: two systemd units to manage, two ports for Companion (or other clients) to address, duplicated config with drift risk, and two Chromium runtimes in memory.

Option 2 adds a small amount of per-window state management inside the app but collapses the operational surface to a single service, single port, and single configuration file. Electron's multi-window API is first-class and designed for this pattern.

## Decision

Build `overlay-controller` as a **single Electron app** that manages one `BrowserWindow` per entry in the `monitors` array of the configuration file.

## Consequences

**Positive:**
- Single systemd unit, single port, single config. Simpler to install, operate, and call from upstream clients.
- Adding a third monitor in the future is a config change, not a new service instance.
- All monitor state is in one process — no cross-process coordination needed if future features require it (e.g., "mirror horizontal to vertical").
- One REST API contract. Companion or any other client hits one base URL.

**Negative:**
- One crash brings down all overlays. Mitigated by NFR-1 (systemd auto-restart) and by catching per-window render failures so they don't take down the main process.
- All overlays share a single Chromium runtime. If one dashboard misbehaves (e.g., memory leak in a Grafana plugin), it can affect the other monitor's rendering. Acceptable trade for a homelab service; revisit if it becomes a real problem.

# ADR-0004: Content composition is owned by Grafana, not the overlay service

## Status

Accepted

## Context

An earlier iteration of the design considered three overlay modes per monitor: `full` (transparent overlay filling the screen), `minimal` (a persistent strip showing only a small set of elements like clock and status), and `hide`. This would have required the overlay service itself to understand which content to render in each mode, and how to compose or switch between them.

On reflection, this conflates two responsibilities:

- **Overlay visibility** — a window-management concern (is the overlay shown at all?)
- **Content composition** — a dashboard-design concern (what is displayed when it is shown?)

Grafana is a purpose-built dashboard composition tool. It already supports multiple dashboards, panel layouts, kiosk mode with and without chrome, and embedding specific panels via URL. If the user wants a "minimal" view, that is a Grafana dashboard variant — not a new mode in the overlay service.

Pushing composition logic into `overlay-controller` would also create awkward tight coupling: the overlay service would need to know what "minimal" means for each monitor, which Grafana URLs correspond to which mode, and how to switch between them. This bleeds dashboard concerns into infrastructure code.

## Decision

The overlay service exposes only two modes per monitor: `show` and `hide`. What is rendered when the overlay is shown is entirely determined by the configured URL, which points at a Grafana dashboard.

If the user wants different content variants (minimal strip, full dashboard, summary view, etc.), these are implemented as separate Grafana dashboards. Switching between them is a future capability (a `url` update endpoint — see backlog) but remains the dashboard's concern, not the overlay's.

## Consequences

**Positive:**
- Strong separation of concerns. The overlay service has one job: window visibility. Grafana has one job: dashboard composition.
- Smaller API surface, smaller codebase, smaller test matrix.
- Dashboard redesigns (including adding a "minimal" view later) do not require a code change or redeploy of `overlay-controller`.
- Easier to swap Grafana for another dashboard tool in the future — the overlay service doesn't care what's behind the URL.

**Negative:**
- Any per-mode composition behavior the user wants must be expressed as distinct Grafana dashboards. Acceptable — this is what Grafana is for.
- If a future requirement emerges for true composition behavior the overlay must own (e.g., blending two URLs, rendering native Electron chrome), this ADR will need to be revisited.

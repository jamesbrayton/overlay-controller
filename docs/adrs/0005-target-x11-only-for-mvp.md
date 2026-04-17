# ADR-0005: Target X11 only for MVP

## Status

Accepted

## Context

The host runs Ubuntu (originally Ubuntu Server, with a compositor added later). The active session is X11. Wayland is the emerging standard for Linux display servers and would be worth supporting eventually, but it introduces significant additional complexity for this specific workload:

- **Transparency and always-on-top**: X11 compositors handle `_NET_WM_STATE_ABOVE` and RGBA windows in a well-documented way. Wayland compositors vary in their support for these features and expose them through compositor-specific protocols rather than a standard.
- **Click-through windows**: Electron's `setIgnoreMouseEvents` works reliably on X11. Wayland support depends on the compositor (wlroots-based compositors, GNOME, KDE all behave differently).
- **Multi-display positioning**: Straightforward on X11. Wayland's security model restricts applications' ability to position themselves across displays.

Supporting both would double the testing matrix and introduce compositor-specific branches for a single-user homelab service.

## Decision

Target **X11 only** for the MVP. Document this clearly in the README and installation docs.

## Consequences

**Positive:**
- Simpler implementation, smaller testing surface, clearer documentation.
- Well-trodden path — the X11 transparent-overlay pattern is documented in countless projects.
- No compositor-specific branches in the codebase.

**Negative:**
- Will not work on Wayland sessions without future work. If the host is later migrated to Wayland, this service will need a revisit.
- Locks the service to the X11 era, which is gradually being deprecated. Acceptable for a homelab service with an owner who controls the display stack; revisit if/when the homelab migrates to Wayland.

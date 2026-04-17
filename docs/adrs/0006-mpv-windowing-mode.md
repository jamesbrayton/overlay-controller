# ADR-0006: Change MPV launch mode to enable overlay stacking

## Status

Accepted

## Context

On X11, a window with `_NET_WM_STATE_FULLSCREEN` stacks above windows with `_NET_WM_STATE_ABOVE`. This is the standard behavior and is what most window managers implement.

The current MPV instances on the host are launched with `--fullscreen`, which sets `_NET_WM_STATE_FULLSCREEN`. This means any overlay window — even one marked always-on-top — cannot reliably stack above MPV. The overlay would appear below the video, defeating its purpose.

Several approaches were considered:

1. **Electron window type hacks** (`type: 'dock'` or `'desktop'`) — interferes with input handling and window behavior in unpredictable ways across window managers.
2. **`wmctrl`-based z-order enforcement** in a watcher loop — introduces visible flicker and is fragile against window-state transitions.
3. **Change the MPV launch flags** — replace `--fullscreen` with `--no-border --geometry=100%x100%`. Visually identical (borderless window filling the screen), but the window type is `_NET_WM_TYPE_NORMAL` rather than fullscreen, so `_NET_WM_STATE_ABOVE` on the overlay wins the stacking contest.

Option 3 is a clean fix. The visual result is identical for the user, and the stacking problem is solved permanently rather than worked around.

This decision cannot be made in `overlay-controller` alone — it requires a corresponding change in `mpv-controller`, which owns how MPV is launched. The two services are co-owned, so this is a tractable coordination.

## Decision

Update `mpv-controller` to launch MPV with `--no-border --geometry=100%x100%` instead of `--fullscreen`.

This change is documented in `overlay-controller`'s README as a prerequisite, and is tracked as a story in [`stories.md`](../stories.md) under the "MPV Integration Changes" epic.

## Consequences

**Positive:**
- Clean, permanent fix to the stacking problem. No hacks, no watchers, no flicker.
- Visually identical to the current fullscreen behavior — the user shouldn't notice the difference in the MPV layer.
- The same pattern applies if a Chromium-based streaming window is added later (also launched with `--no-border` rather than fullscreen).

**Negative:**
- Requires a coordinated change in `mpv-controller`. `overlay-controller` cannot ship independently; the MPV change must land first (or together).
- If a user were to launch MPV manually with `--fullscreen` (e.g., for troubleshooting), the overlay would not stack correctly during that session. Documented caveat.
- Some compositors may handle borderless-fullscreen-sized windows slightly differently than true fullscreen (e.g., around screen-saver inhibition). No known issues on the current host compositor; revisit if observed.

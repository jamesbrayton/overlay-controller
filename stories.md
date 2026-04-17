# overlay-controller — Stories & Backlog

Stories are grouped into epics. Within each MVP epic, stories are listed in **order of implementation precedence** — dependencies flow top to bottom. The **Backlog** section at the end contains post-MVP work that will need later grooming and prioritization.

Each story uses the standard "As a… I want… So that…" format with Gherkin acceptance criteria.

---

## Epic 1: Foundation — MVP Critical Path

These stories establish the minimal functional service. They are listed in strict dependency order.

### Story 1.1: Project scaffold

**As a** developer
**I want** an Electron project skeleton with the standard files in place
**So that** subsequent stories have a consistent foundation to build on

```gherkin
Scenario: Project initializes cleanly
  Given a fresh clone of the repository
  When I run "npm install"
  Then all dependencies install without error
  And "npm start" launches an empty Electron app with no windows
  And the process exits cleanly on SIGTERM

Scenario: Repository has expected top-level layout
  Given the scaffolded repository
  Then the following files exist:
    | file                  |
    | package.json          |
    | main.js               |
    | config.example.json   |
    | .gitignore            |
    | README.md             |
  And the following directories exist:
    | directory |
    | renderer  |
    | systemd   |
    | adrs      |
```

---

### Story 1.2: Configuration loading

**As an** operator
**I want** the service to load settings from a config file at startup
**So that** monitor definitions and the server port can be set without code changes

```gherkin
Scenario: Config file is loaded on startup
  Given a valid "config.json" exists in the working directory
  When the service starts
  Then the loaded configuration is logged to stdout
  And the configured monitors are available for subsequent initialization

Scenario: Missing config file produces a clear error
  Given no "config.json" exists in the working directory
  When the service starts
  Then it exits with a non-zero status
  And the log output clearly states that "config.json" was not found
  And the log output suggests copying "config.example.json"

Scenario: Malformed config file produces a clear error
  Given a "config.json" with invalid JSON
  When the service starts
  Then it exits with a non-zero status
  And the log output includes the JSON parse error and line number
```

---

### Story 1.3: Display detection and enumeration

**As a** developer
**I want** the service to detect all physical displays at startup
**So that** monitor configuration entries can be matched to real displays

```gherkin
Scenario: Displays are enumerated on startup
  Given the Electron app is running on a host with two physical displays
  When the app is ready
  Then "screen.getAllDisplays()" returns two displays
  And each display's id, bounds, and workArea are logged

Scenario: "--list-displays" CLI flag prints displays and exits
  Given the service is invoked with the "--list-displays" flag
  When the Electron app is ready
  Then a table of displays is printed to stdout
  And the process exits with status 0 without creating any windows

Scenario: Config references a non-existent display
  Given a config with a monitor entry referencing display index 5
  And only two displays are attached to the host
  When the service starts
  Then the service logs a clear warning identifying the unmatched monitor id
  And the service continues starting for the remaining valid monitors
```

---

### Story 1.4: Create a transparent BrowserWindow per configured monitor

**As an** operator
**I want** one transparent overlay window per configured monitor
**So that** the overlay infrastructure exists in memory, ready to be shown

```gherkin
Scenario: A BrowserWindow is created for each config entry
  Given a config with two monitor entries
  When the service starts
  Then two BrowserWindows are created in the main process
  And each window is positioned on the correct physical display
  And each window's dimensions match the display's full work area

Scenario: Windows are created with the required properties
  Given a BrowserWindow created for a monitor
  Then the window has the following properties:
    | property          | value |
    | transparent       | true  |
    | frame             | false |
    | alwaysOnTop       | true  |
    | skipTaskbar       | true  |
    | resizable         | false |
    | movable           | false |
    | focusable         | false |
  And "setIgnoreMouseEvents(true, { forward: true })" has been called on the window

Scenario: Windows start hidden
  Given the service starts
  When window creation completes
  Then both windows are hidden (not visible on screen)
  And "window.isVisible()" returns false for each
```

---

### Story 1.5: Show and hide window methods

**As a** developer
**I want** internal functions to show and hide each overlay window
**So that** the REST API can act on them

```gherkin
Scenario: showMonitor makes the window visible
  Given both overlays are hidden
  When "showMonitor('horizontal')" is invoked
  Then the horizontal window becomes visible on the horizontal display
  And "isVisible()" returns true for the horizontal window
  And the vertical window remains hidden

Scenario: hideMonitor makes the window invisible
  Given the horizontal overlay is visible
  When "hideMonitor('horizontal')" is invoked
  Then the horizontal window is no longer visible
  And "isVisible()" returns false for the horizontal window

Scenario: Show is idempotent
  Given the horizontal overlay is visible
  When "showMonitor('horizontal')" is invoked again
  Then the window remains visible
  And no error is logged

Scenario: Hide is idempotent
  Given the horizontal overlay is hidden
  When "hideMonitor('horizontal')" is invoked again
  Then the window remains hidden
  And no error is logged

Scenario: Unknown monitor id is rejected
  When "showMonitor('nonexistent')" is invoked
  Then an error is raised indicating the monitor id is not configured
```

---

### Story 1.6: REST server startup and health

**As an** operator
**I want** the service to expose an HTTP port at startup
**So that** clients can reach the control plane

```gherkin
Scenario: REST server binds on the configured port
  Given the config specifies port 8765
  When the service starts
  Then an HTTP server is listening on 127.0.0.1:8765
  And the log output confirms the bound address

Scenario: Port already in use produces a clear error
  Given another process is already listening on the configured port
  When the service starts
  Then the service exits with a non-zero status
  And the log output clearly identifies the port conflict
```

---

### Story 1.7: GET /status endpoint

**As a** client (Companion, curl, anything)
**I want** to query the current state of all overlays
**So that** I can make decisions based on what is currently visible

```gherkin
Scenario: Status returns service info and per-monitor mode
  Given both overlays are hidden
  When I send "GET /status"
  Then the response is HTTP 200
  And the response body is JSON
  And the JSON contains "service", "version", and "uptime_seconds" fields
  And the JSON contains a "monitors" array with one entry per configured monitor
  And each monitor entry contains "id", "mode", "display", and "url" fields
  And each monitor's "mode" is "hide"

Scenario: Status reflects visibility changes
  Given the horizontal overlay has been shown via the API
  When I send "GET /status"
  Then the horizontal monitor's "mode" field is "show"
  And the vertical monitor's "mode" field is "hide"
```

---

### Story 1.8: POST /monitor/:id/mode endpoint

**As a** client
**I want** to set the visibility of a specific monitor's overlay
**So that** I can show or hide content on demand

```gherkin
Scenario: Valid show request
  Given the horizontal overlay is hidden
  When I send "POST /monitor/horizontal/mode" with body {"mode":"show"}
  Then the response is HTTP 200
  And the response body is {"id":"horizontal","mode":"show"}
  And the horizontal overlay is visible on screen

Scenario: Valid hide request
  Given the horizontal overlay is visible
  When I send "POST /monitor/horizontal/mode" with body {"mode":"hide"}
  Then the response is HTTP 200
  And the response body is {"id":"horizontal","mode":"hide"}
  And the horizontal overlay is not visible on screen

Scenario: Unknown monitor id returns 404
  When I send "POST /monitor/unknown/mode" with body {"mode":"show"}
  Then the response is HTTP 404
  And the response body contains an error message identifying the unknown id

Scenario: Invalid mode value returns 400
  When I send "POST /monitor/horizontal/mode" with body {"mode":"sparkle"}
  Then the response is HTTP 400
  And the response body lists the valid mode values

Scenario: Missing mode field returns 400
  When I send "POST /monitor/horizontal/mode" with body {}
  Then the response is HTTP 400
  And the response body indicates the "mode" field is required

Scenario: Monitors are independent
  Given both overlays are hidden
  When I send "POST /monitor/horizontal/mode" with body {"mode":"show"}
  Then only the horizontal overlay is visible
  And the vertical overlay remains hidden
```

---

### Story 1.9: Logging

**As an** operator
**I want** clear, structured logs for lifecycle events and API calls
**So that** I can troubleshoot behavior via `journalctl`

```gherkin
Scenario: Startup events are logged
  When the service starts
  Then the log output includes, at minimum:
    | event                           |
    | config file loaded              |
    | displays enumerated             |
    | windows created                 |
    | REST server listening           |

Scenario: API calls are logged
  When a client sends any request to the REST server
  Then the log output includes the request method, path, and response status

Scenario: State transitions are logged
  When a monitor's mode is changed
  Then the log output includes the monitor id, the previous mode, and the new mode
```

---

### Story 1.10: Click-through behavior verification

**As an** operator
**I want** the overlay to not capture mouse or keyboard input
**So that** I can still interact with MPV and the desktop beneath it

```gherkin
Scenario: Clicking on the overlay passes through
  Given the horizontal overlay is visible with a Grafana dashboard rendered
  When I click anywhere on the horizontal display
  Then the click is received by the application beneath the overlay
  And the overlay does not respond to the click

Scenario: Keyboard focus cannot be given to the overlay
  Given the horizontal overlay is visible
  When I attempt to focus the overlay window
  Then the focus remains on the previously-focused application
```

---

## Epic 2: Content Integration

### Story 2.1: Load configured URL in each overlay window

**As an** operator
**I want** each overlay to load the URL specified in its config entry
**So that** Grafana (or any other web content) is displayed when the overlay is shown

```gherkin
Scenario: Configured URL is loaded on window creation
  Given a monitor's config entry specifies url "http://localhost:3000/d/overlay-horizontal/home?kiosk"
  When the overlay window for that monitor is created
  Then the window's webContents loads that URL

Scenario: URL load happens once, not on every show/hide cycle
  Given the horizontal overlay has successfully loaded its URL
  When the overlay is hidden and then shown again
  Then the URL is not re-fetched
  And the dashboard state is preserved
```

---

### Story 2.2: Handle content load failures gracefully

**As an** operator
**I want** the service to remain responsive when a configured URL is unreachable
**So that** a Grafana outage doesn't take the service down

```gherkin
Scenario: Unreachable URL does not crash the service
  Given the configured Grafana URL returns connection refused
  When the overlay window attempts to load the URL
  Then the load failure is logged with the monitor id and the failing URL
  And the overlay window remains open (with a blank or error state)
  And the REST API continues to respond to requests

Scenario: URL returns HTTP error
  Given the configured Grafana URL returns HTTP 500
  When the overlay window loads the URL
  Then the failure is logged with the status code
  And the overlay window remains responsive to show/hide commands
```

---

## Epic 3: Systemd Integration

### Story 3.1: Systemd user service unit

**As an** operator
**I want** a systemd unit file for running the service as a user service
**So that** the service lifecycle is managed consistently with mpv-controller

```gherkin
Scenario: Unit file is present and documented
  Given the repository
  Then "systemd/overlay-controller.service" exists
  And the README describes the installation steps for the unit

Scenario: Service starts via systemctl
  Given the unit is installed in "~/.config/systemd/user/"
  When I run "systemctl --user start overlay-controller"
  Then "systemctl --user status overlay-controller" shows the service as active
  And overlay windows are created on the correct displays
```

---

### Story 3.2: Auto-restart on failure

**As an** operator
**I want** the service to automatically restart if it crashes
**So that** transient failures don't require manual intervention

```gherkin
Scenario: Service restarts after crash
  Given the service is running
  When the main process is killed with SIGKILL
  Then systemd restarts the service within 10 seconds
  And the overlays return to their previous configuration-defined default state

Scenario: Repeated failures trigger systemd backoff
  Given the service crashes on startup five times in succession
  Then systemd applies its standard restart backoff
  And "systemctl --user status" reflects the failed state clearly
```

---

### Story 3.3: Journald logging integration

**As an** operator
**I want** service logs to be captured by `journalctl`
**So that** I can troubleshoot using standard Linux tooling

```gherkin
Scenario: Logs appear in journalctl
  Given the service is running via systemd
  When I run "journalctl --user -u overlay-controller"
  Then startup messages, API call logs, and state transitions are visible

Scenario: Log follow works
  Given the service is running via systemd
  When I run "journalctl --user -u overlay-controller -f"
  And I send a request to the REST API
  Then the corresponding log line appears in the journalctl output
```

---

## Epic 4: MPV Integration Changes

### Story 4.1: Update mpv-controller MPV launch flags

**As an** operator
**I want** mpv-controller to launch MPV with `--no-border --geometry=100%x100%` instead of `--fullscreen`
**So that** overlay-controller's always-on-top windows can stack above MPV

```gherkin
Scenario: MPV is launched with the new flags
  Given mpv-controller has been updated per ADR-0006
  When mpv-controller starts an MPV instance
  Then the MPV process command line includes "--no-border"
  And includes "--geometry=100%x100%"
  And does not include "--fullscreen"

Scenario: Visual appearance is unchanged
  Given an MPV instance launched with the new flags
  Then the MPV window covers the full screen area
  And no window decorations are visible
  And the user perceives no difference from the previous fullscreen behavior
```

---

### Story 4.2: End-to-end stacking verification

**As an** operator
**I want** to confirm the overlay stacks above MPV in practice
**So that** the MVP's primary visual guarantee holds

```gherkin
Scenario: Overlay is visible above MPV
  Given mpv-controller is running MPV on both monitors with the updated flags
  And overlay-controller is running
  When I set a monitor's mode to "show"
  Then the Grafana dashboard is visible on top of the MPV video on that monitor
  And the MPV video continues playing uninterrupted beneath it

Scenario: Hidden overlay reveals full MPV
  Given an overlay is visible above MPV
  When I set the monitor's mode to "hide"
  Then the MPV video is fully visible with no overlay artifacts
```

---

## Epic 5: Documentation & Release

### Story 5.1: README installation and configuration docs

**As a** new operator
**I want** clear documentation for installing and configuring the service
**So that** I can set it up from scratch without reading source

```gherkin
Scenario: README includes required sections
  Given the repository README
  Then it contains sections for:
    | section                     |
    | Overview / Architecture     |
    | Requirements                |
    | Installation                |
    | Configuration               |
    | REST API reference          |
    | Systemd service management  |
    | Related services            |

Scenario: Config example is accurate
  Given "config.example.json" in the repository
  Then every field documented in the README appears in the example
  And the example is valid JSON
  And copying it to "config.json" produces a service that starts successfully on a two-monitor host
```

---

### Story 5.2: Companion integration snippet (non-coupling example)

**As an** operator
**I want** an example of calling the REST API from Bitfocus Companion
**So that** I have a reference for wiring it into my existing setup

```gherkin
Scenario: README includes a Companion example as a non-normative appendix
  Given the repository README or a supplementary docs file
  Then an example is provided showing how to call "POST /monitor/:id/mode" from Companion's Generic HTTP module
  And the example makes clear that Companion is not required — it is one possible client

Scenario: Example does not leak into the codebase
  Given the service codebase
  Then no source file references "Companion" by name
  And no config field is named in a way that implies Companion-specific usage
```

---

## Backlog — Future Work

These items are explicitly out of scope for the MVP. They are listed here in rough categorical order for later grooming and prioritization. Priority within the backlog is not yet established.

---

### Streaming / DRM

**B-1: Widevine-enabled streaming window**
Support playing DRM-protected content (Hulu, Netflix, etc.) inside or alongside the overlay system. Likely requires either bundling a Widevine shared library or handing off to a separate Chromium process.

```gherkin
Scenario: Streaming service content plays on the horizontal monitor
  Given the horizontal monitor is switched to a streaming mode
  When a DRM-protected stream URL is loaded
  Then the stream plays without DRM errors
```

**B-2: Chromium handoff process for streaming**
Launch and manage an external Chromium process for streaming content, coordinating with overlay-controller so the overlay fully hides during streaming.

**B-3: Streaming mode in the REST API**
Add a third mode (or a separate endpoint) that swaps the horizontal overlay for a Chromium-based streaming window.

---

### API & Control Plane

**B-4: REST API authentication**
Token-based or mTLS authentication on the REST API, for cases where the service needs to be exposed beyond a trusted network.

**B-5: URL update endpoint**
Endpoint to change the URL loaded in a monitor's overlay at runtime, enabling dashboard switching without restart.

```gherkin
Scenario: URL update changes displayed content
  When I send "POST /monitor/horizontal/url" with body {"url":"http://..."}
  Then the horizontal overlay navigates to the new URL
```

**B-6: Webhook/event subscription**
Allow clients to subscribe to state change events instead of polling `/status`.

**B-7: Bulk mode endpoint**
Endpoint to set modes on multiple monitors in a single call, atomically.

**B-8: Metrics endpoint for Prometheus**
Expose service-internal metrics (uptime, API call counts, render failures, current modes) in Prometheus text format.

---

### Operations

**B-9: Hot-reload configuration**
Reload config on SIGHUP or via an admin endpoint without requiring a service restart.

**B-10: Dynamic monitor addition**
Detect display hotplug events and create overlay windows for newly-connected monitors without a restart.

**B-11: Per-window crash isolation**
Isolate each overlay window so a crash in one monitor's renderer doesn't affect the other.

**B-12: Admin web UI**
A small local web UI (possibly served by the same Express instance) for status inspection and manual control.

---

### Platform

**B-13: Wayland support**
Port the transparency, always-on-top, and click-through behaviors to Wayland. Likely requires compositor-specific code paths.

**B-14: Multi-host coordination**
Control overlays across multiple hosts from a single API surface, for larger homelab installations.

**B-15: Arm/low-power host support**
Validate operation on a Raspberry Pi or similar, for lower-cost per-monitor deployments.

---

### Content Composition

**B-16: Dashboard presets**
Named URL sets that can be switched via a single API call (e.g., "day mode", "night mode", "maintenance view").

**B-17: Mirror mode**
Option for one monitor's overlay to mirror another's content, useful for presentations or shared views.

**B-18: Scheduled dashboard rotation**
Built-in schedule capability to rotate through a list of dashboards on a timer. May belong in the upstream automation layer (Companion) rather than here — revisit before building.

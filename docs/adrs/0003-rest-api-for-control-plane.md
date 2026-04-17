# ADR-0003: REST API for the control plane

## Status

Accepted

## Context

The service needs to accept remote control signals to show and hide overlays. The primary expected caller is Bitfocus Companion, but the service should not be tightly coupled to Companion — it should be callable from any HTTP client (scripts, `curl`, future automation tools, other services).

Control plane options considered:

1. **REST API over HTTP** — universally compatible, Companion has a first-class Generic HTTP module, trivially testable with `curl`.
2. **WebSocket** — bidirectional, but overkill for a stateless show/hide control surface and more complex to wire up from Companion.
3. **Unix socket / D-Bus** — local-only, lower overhead, but harder to call from Companion, requires a separate shim for remote invocation.
4. **MQTT** — well-suited to event broadcasting but introduces a broker dependency, and the request/response pattern is awkward on MQTT.

The existing sibling service `mpv-controller` already uses a REST API for the same reason. Matching that pattern keeps the operational surface of the homelab consistent.

## Decision

Expose a **REST API over HTTP** as the sole control plane for `overlay-controller`.

The API is intentionally minimal:

```
GET  /status
POST /monitor/:id/mode   { "mode": "show" | "hide" }
```

No authentication in the MVP (the service binds to the trusted homelab network). Authentication is deferred to the backlog.

## Consequences

**Positive:**
- Trivially callable from Companion, `curl`, scripts, or any future client without additional tooling.
- Matches the pattern already established by `mpv-controller`, keeping the mental model and operational tooling consistent across homelab services.
- Easy to document, test, and monitor with standard HTTP tooling.
- No client-specific code in the service. The word "Companion" does not appear anywhere in the codebase.

**Negative:**
- No push/event channel — clients cannot subscribe to state changes. Acceptable for the current use case (all state transitions originate from the client). If needed later, a webhook or WebSocket endpoint can be added without breaking the REST API.
- Unauthenticated over HTTP. Safe within the homelab LAN; must be revisited before any exposure beyond that network.

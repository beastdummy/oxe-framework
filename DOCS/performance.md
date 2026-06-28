# OXE Framework Performance

Performance guidance for OXE resources focuses on efficient transport, usable latency, and resource-friendly runtime behavior.

## Core Principles

- Keep event payloads small.
- Avoid expensive work on every frame or tick.
- Cache frequently used values when safe.

## Event and Callback Performance

- Use events for lightweight notifications.
- Avoid large data transfers through callbacks or events.
- Keep callback logic fast and avoid long-running synchronous work.

## Client-Side Performance

- Minimize per-frame work.
- Use throttling for repeated checks.
- Avoid unnecessary UI updates.

## Server-Side Performance

- Keep validation code efficient.
- Avoid heavy database or disk operations in hot paths.
- Batch or queue expensive work when possible.

## Logging and Debugging

- Avoid verbose logging in production.
- Use debug logs only when troubleshooting.
- Keep trace logs disabled by default.

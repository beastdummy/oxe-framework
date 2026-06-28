# RFC-0008: Public API

## Problem

OXE needs a consistent approach for exposing module functionality to other modules and external integrations. Without a public API strategy, integration becomes ad hoc and unstable.

## Context

Public APIs are the contract between resources, and between the framework and consuming systems. They must be stable, documented, and version-aware.

## Requirements

- Define a public API strategy for exports, events, and callbacks.
- Keep public interfaces stable and discoverable.
- Document API contracts and compatibility expectations.
- Avoid leaking implementation details.

## Proposal

Use a combination of explicit exports, clearly namespaced events, and registered callbacks.

- Exports for stable service interfaces.
- Events for notifications and decoupled communication.
- Callbacks for request/response interactions.
- Document each public API in module documentation.

## Alternatives Considered

- Public access to module internals.
- One unified API mechanism.

## Tradeoffs

- Multiple API mechanisms increase design complexity but better match different interaction patterns.
- A single mechanism simplifies design but may be less expressive.

## Security

- Public APIs must validate input and not expose internal state.
- Only publish APIs that are intentionally stable and safe.
- Keep private helpers hidden behind module boundaries.

## Performance

- API calls should be lightweight and avoid unnecessary data copying.
- Prefer event notifications for one-way messages.
- Use callbacks only when responses are required.

## Examples

- `exports('get_settlement_data', get_settlement_data)`
- `OXE.Events.emit('oxe:world:time_changed', payload)`
- `OXE.Callbacks.request('oxe:callback:economy_get_price', params)`

## Future Work

- Define an API discovery mechanism.
- Add formal schema documentation for public interfaces.
- Establish versioning rules for public APIs.

## Decision Status

Proposed.

## Authors

- OXE Framework Team

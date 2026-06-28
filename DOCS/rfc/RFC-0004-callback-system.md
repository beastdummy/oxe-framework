# RFC-0004: Callback System

## Problem

Some interactions require a response, not just a notification. The framework needs a safe callback transport for request/response flows between client and server.

## Context

Callbacks are necessary for operations where the caller must receive a result, such as data requests, permission checks, or world state queries. They must be secure, identifiable, and reliable.

## Requirements

- Provide a safe callback transport layer.
- Use unique request identifiers.
- Ensure callbacks are explicit and registered.
- Support timeouts and cleanup of pending requests.
- Prevent arbitrary callback invocation from untrusted sources.

## Proposal

Implement a callback system in `oxe_lib` with namespaced identifiers and request IDs.

- Use `oxe:callback:` prefix.
- Register callbacks explicitly on the server.
- Use request IDs to correlate responses.
- Use structured response objects with `ok`, `data`, and `error`.
- Implement client-side timeout handling.

## Alternatives Considered

- One-way events only.
- Raw remote procedure calls without request IDs.

## Tradeoffs

- Callback transport introduces overhead for request tracking.
- It provides necessary reliability for query-style interactions.
- Raw events are simpler but insufficient where responses are required.

## Security

- Validate callback names and payloads before execution.
- Reject unregistered or unauthorized callbacks.
- Keep callback registration and execution rules explicit.

## Performance

- Keep callback payloads minimal.
- Avoid using callbacks in high-frequency loops.
- Clean up pending requests after timeout or response.

## Examples

- `oxe:callback:player_get_profile`
- `oxe:callback:economy_get_price`

## Future Work

- Document callback input/output schemas.
- Add retry or cancellation support for pending requests.
- Measure callback latency across simulation boundaries.

## Decision Status

Proposed.

## Authors

- OXE Framework Team

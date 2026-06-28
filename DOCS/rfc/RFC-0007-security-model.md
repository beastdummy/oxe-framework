# RFC-0007: Security Model

## Problem

A world-centric framework must define a security model that protects world state, module boundaries, and client-server interactions.

## Context

OXE will support autonomous world systems and player interactions. The security model must ensure that clients cannot manipulate authoritative world systems directly.

## Requirements

- Define trust boundaries between client and server.
- Protect module-owned world state.
- Validate all client-originated input.
- Provide explicit authorization for sensitive operations.

## Proposal

Adopt a strict server-authoritative model:

- The server owns world state and validation.
- Clients may request actions through controlled APIs.
- Modules validate all input at the boundary.
- Sensitive operations require explicit authorization.

## Alternatives Considered

- Client-authoritative or hybrid trust models.
- Server-authoritative only for some systems.

## Tradeoffs

- Server authority increases security but requires careful design to avoid latency issues.
- Hybrid models reduce server load but increase risk.

## Security

- Enforce validation for event payloads and callback parameters.
- Keep internal module APIs private.
- Do not expose raw world state or internal identifiers to clients.
- Use permission checks for faction, crime, and settlement actions.

## Performance

- Validation adds overhead, but it is necessary for world integrity.
- Optimize common validation paths with reusable helpers.
- Keep authorization checks efficient and cache safe assumptions when possible.

## Examples

- A client requests a trade route, but `oxe_transport` validates route ownership and availability.
- A player requests crime information; the system returns sanitized data based on reputation and location.

## Future Work

- Define a permission model for faction and territory control.
- Document module-level trust boundaries.
- Add audit logging for sensitive world changes.

## Decision Status

Proposed.

## Authors

- OXE Framework Team

# OXE Framework API Design

This guide covers public API design for exports, events, and callbacks in the OXE Framework.

## API Patterns

- Exports: synchronous or direct integration APIs.
- Events: fire-and-forget notifications.
- Callbacks: request/response interactions.

## API Design Principles

- Keep public APIs small and explicit.
- Use descriptive names.
- Validate all input at the boundary.
- Return structured responses.

## Documentation

- Document each public API in the resource README or `docs/`.
- Include input types, required fields, and common error responses.
- Record compatibility expectations for breaking changes.

## Examples

- Export: `exports('get_player_data', get_player_data)`.
- Event: `OXE.Events.emit('oxe:character:loaded', payload)`.
- Callback: `OXE.Callbacks.request('oxe:callback:player_get_profile', params)`.

## Versioning

- Keep API changes backward compatible when possible.
- If a breaking change is required, version the resource and document the upgrade path.

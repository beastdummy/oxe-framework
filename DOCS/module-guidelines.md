# OXE Framework Module Guidelines

This document describes how to structure OXE resources and modules for maintainability and extensibility.

## Resource Scope

- Assign each resource a clear, single responsibility.
- Avoid resource overlap.
- Keep the public API surface focused.

## Internal Structure

- `client/` for client-side behavior.
- `server/` for authoritative logic and validation.
- `shared/` for reusable helpers and common schema.
- `config/` for default settings and constants.

## Interface Boundaries

- Use `exports` for direct integration across resources.
- Use `events` for broadcast and state change notifications.
- Use `callbacks` for request/response semantics.

## Dependency Rules

- `oxe_lib` is the shared foundation.
- Domain resources may depend on lower-level modules, not the reverse.
- Avoid cyclic dependencies.
- Keep shared utility code in `oxe_lib` or `shared/`.

## File Organization

- Keep files small and focused.
- Split larger responsibilities into multiple modules.
- Use descriptive filenames.

## Documentation

- Add resource-specific usage notes to `docs/` inside each resource.
- Document public exports and callbacks.
- Keep architecture and integration notes up to date.

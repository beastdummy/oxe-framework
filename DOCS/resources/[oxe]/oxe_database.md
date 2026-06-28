# oxe_database

## Purpose

`oxe_database` manages persistence for world state and runtime data. It provides a stable storage abstraction for settlements, NPC state, economy, and other persistent systems.

## Dependencies

- Kernel state manager for configuration.
- Service registry for persistence services.
- `oxe_lib` for shared validation and utilities.

## Public APIs

- Query and update persisted world state.
- Manage data migrations.
- Access storage metadata and versioning.

## Private APIs

- Low-level storage adaptation.
- Schema validation and migration helpers.

## Lifecycle

- Initialize storage connections and schema.
- Load persisted state at startup.
- Flush writes and persist state during runtime.
- Cleanly close storage on shutdown.

## Configuration

- Storage provider settings.
- Migration paths and versioning.
- Persistence frequency and caching.

## Testing Strategy

- Integration tests for persistence operations.
- Schema migration tests.
- Data consistency and recovery tests.

## Documentation Requirements

- Storage API reference.
- Migration and schema guidelines.
- Persistence model description.

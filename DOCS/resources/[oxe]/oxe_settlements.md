# oxe_settlements

## Purpose

`oxe_settlements` manages towns, villages, and built population centers in the world. It tracks settlement health, economy, ownership, services, and growth over time.

## Dependencies

- `oxe_database` for settlement persistence.
- `oxe_weather` and `oxe_time` for environmental effects.
- `oxe_economy` for market and commerce integration.
- `oxe_factions` for ownership and influence.

## Public APIs

- Query settlement state and services.
- Subscribe to settlement events.
- Request settlement-related operations.

## Private APIs

- Internal settlement simulation routines.
- Population and services management.
- Growth and decay algorithms.

## Lifecycle

- Load settlement state at startup.
- Simulate settlement progression and service changes.
- Emit settlement events for connected systems.
- Persist settlement state on shutdown.

## Configuration

- Settlement types and templates.
- Growth, decay, and service rules.
- Ownership and faction influence policies.

## Testing Strategy

- Integration tests for settlement lifecycle.
- Unit tests for growth and decay calculations.
- Event propagation and system integration tests.

## Documentation Requirements

- Settlement API reference.
- Configuration and service model documentation.
- Example use cases for settlement-driven gameplay.

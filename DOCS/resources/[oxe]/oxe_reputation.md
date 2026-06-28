# oxe_reputation

## Purpose

`oxe_reputation` tracks reputation for players, NPCs, factions, and settlements. It translates actions into reputation changes and influences world behavior.

## Dependencies

- `oxe_factions` for faction-based reputation.
- `oxe_crime` for crime reputation effects.
- `oxe_settlements` for local reputation context.
- `oxe_database` for reputation persistence.

## Public APIs

- Query reputation scores and history.
- Subscribe to reputation change events.
- Request reputation adjustments.

## Private APIs

- Internal reputation calculation rules.
- Reputation decay and persistence.
- Reputation impact modeling.

## Lifecycle

- Load reputation state at startup.
- Apply reputation changes from world events.
- Emit reputation events to dependent systems.
- Persist reputation state on shutdown.

## Configuration

- Reputation categories and thresholds.
- Decay and forgiveness rules.
- Reputation impact mappings.

## Testing Strategy

- Unit tests for reputation calculations.
- Integration tests with crime, factions, and settlements.
- Persistence validation tests.

## Documentation Requirements

- Reputation API reference.
- Configuration and reputation model documentation.
- Example scenarios for reputation-driven behavior.

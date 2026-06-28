# oxe_world

## Purpose

`oxe_world` provides high-level world structure and environment management. It tracks regions, biomes, territories, environmental status, and global simulation state.

## Dependencies

- `oxe_time` and `oxe_weather` for environmental context.
- `oxe_navigation` for region connectivity.
- `oxe_database` for world state persistence.

## Public APIs

- Query world regions and territory metadata.
- Subscribe to world state events.
- Request world environment updates.

## Private APIs

- Internal region management.
- Territory and biome modeling.
- Environment state synchronization.

## Lifecycle

- Initialize world topology and environment state.
- Update world status based on world systems.
- Emit global environment events.
- Persist world state on shutdown.

## Configuration

- Region and territory definitions.
- Environmental system parameters.
- World topology and connectivity rules.

## Testing Strategy

- Unit tests for world metadata and region queries.
- Integration tests with weather and navigation.
- Persistence validation tests.

## Documentation Requirements

- World API reference.
- Environment and territory model documentation.
- Example world system interactions.

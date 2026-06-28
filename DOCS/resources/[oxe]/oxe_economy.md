# oxe_economy

## Purpose

`oxe_economy` simulates market systems, supply and demand, pricing, and resource flows. It models the economic health of settlements and supports emergent trade behavior.

## Dependencies

- `oxe_settlements` for market locations and goods.
- `oxe_transport` for trade routes and logistics.
- `oxe_database` for economic persistence.
- `oxe_factions` for political and ownership effects.

## Public APIs

- Query current prices and market state.
- Subscribe to economy events.
- Request economic transactions or market updates.

## Private APIs

- Internal price and demand modeling.
- Market shock and supply chain algorithms.
- Economic persistence helpers.

## Lifecycle

- Load economic state at startup.
- Update markets and prices based on world conditions.
- Emit economic events for dependent systems.
- Persist economy state on shutdown.

## Configuration

- Market rules and pricing algorithms.
- Supply, demand, and resource definitions.
- Shock and inflation parameters.

## Testing Strategy

- Unit tests for pricing and demand calculations.
- Integration tests for market interaction with settlements and transport.
- Stability tests for economic state persistence.

## Documentation Requirements

- Economy API reference.
- Market model and configuration documentation.
- Example scenarios for dynamic economy behavior.

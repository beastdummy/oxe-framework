# oxe_missions

## Purpose

`oxe_missions` creates mission content from world state. It generates mission opportunities rooted in faction goals, settlement needs, and emergent events.

## Dependencies

- `oxe_factions` for mission sponsors and goals.
- `oxe_settlements` for mission locations.
- `oxe_economy` for mission rewards and demand.
- `oxe_ai` for mission actors and scenarios.

## Public APIs

- Query available missions.
- Subscribe to mission state events.
- Accept or complete missions.

## Private APIs

- Mission generation and validation.
- Mission lifecycle and reward distribution.
- Integration with world state and persistence.

## Lifecycle

- Initialize mission templates and rules.
- Generate missions from world conditions.
- Track mission progress and completion.
- Persist mission state on shutdown.

## Configuration

- Mission categories and generation rules.
- Reward scaling and difficulty.
- Mission expiry and refresh behavior.

## Testing Strategy

- Unit tests for mission generation logic.
- Integration tests with settlements and factions.
- Scenario tests for mission progression.

## Documentation Requirements

- Mission API reference.
- Generation and configuration documentation.
- Example mission workflows.

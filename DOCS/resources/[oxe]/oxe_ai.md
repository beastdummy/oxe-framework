# oxe_ai

## Purpose

`oxe_ai` manages non-player entity behavior and decision making in the world. It provides AI archetypes, schedules, and reactive behavior for NPCs, lawmen, bandits, and civilians.

## Dependencies

- `oxe_navigation` for movement and pathfinding.
- `oxe_reputation` for behavior influence.
- `oxe_weather` and `oxe_time` for environmental context.
- `oxe_settlements` for community and location awareness.

## Public APIs

- Query AI state and status.
- Subscribe to AI behavior events.
- Request AI actions or simulations.

## Private APIs

- Behavior trees or decision systems.
- Schedule and routine management.
- Mood, memory, and social state modeling.

## Lifecycle

- Initialize AI behavior subsystems.
- Begin AI simulation loops.
- Update AI state on world events.
- Persist or snapshot AI memory on shutdown.

## Configuration

- AI archetypes and roles.
- Decision-making parameters.
- Memory retention and behavioral weights.

## Testing Strategy

- Unit tests for decision outcomes.
- Integration tests with navigation and world stimuli.
- Stability tests for AI persistence and memory.

## Documentation Requirements

- AI API reference.
- Behavior model and archetype documentation.
- Example scenarios for NPC and faction behavior.

# oxe_streaming

## Purpose

`oxe_streaming` manages runtime streaming and world relevance. It controls which entities and systems are active based on player proximity, relevance, and simulation needs.

## Dependencies

- `oxe_world` for region and territory definitions.
- `oxe_navigation` for relevance and visibility data.
- `oxe_core` for lifecycle and runtime state.

## Public APIs

- Query streamable entity state.
- Request entity activation or deactivation.
- Subscribe to streaming lifecycle events.

## Private APIs

- Internal relevance tracking.
- State activation and deactivation logic.
- Stream budget management.

## Lifecycle

- Initialize streaming zones and policies.
- Manage entity activation during runtime.
- React to world state and player relevance.
- Clean up streaming state on shutdown.

## Configuration

- Streaming radius and relevance thresholds.
- Activation budget and level-of-detail rules.
- Priority rules for entity activation.

## Testing Strategy

- Unit tests for relevance calculations.
- Integration tests for entity activation and deactivation behavior.
- Performance tests for streaming budgets.

## Documentation Requirements

- Streaming API reference.
- Configuration and relevance model documentation.
- Example streaming strategies.

# oxe_investigation

## Purpose

`oxe_investigation` provides investigative workflows and case management for crimes and world events. It tracks clues, witnesses, timelines, and suspect behavior.

## Dependencies

- `oxe_crime` for incident data.
- `oxe_reputation` for witness and suspect behavior.
- `oxe_ai` for NPC memory and testimony.
- `oxe_database` for investigation persistence.

## Public APIs

- Query case status and evidence.
- Subscribe to investigation events.
- Request investigative actions.

## Private APIs

- Clue generation and evidence modeling.
- Witness and suspect timeline management.
- Case progression and resolution logic.

## Lifecycle

- Initialize investigation systems at startup.
- Create and manage cases during runtime.
- Update case state from world events.
- Persist investigation state on shutdown.

## Configuration

- Case complexity and evidence rules.
- Witness reliability and memory decay.
- Investigation resolution criteria.

## Testing Strategy

- Unit tests for evidence and case progression.
- Integration tests with crime and AI.
- Persistence and recovery tests.

## Documentation Requirements

- Investigation API reference.
- Case model and evidence documentation.
- Example investigation scenarios.

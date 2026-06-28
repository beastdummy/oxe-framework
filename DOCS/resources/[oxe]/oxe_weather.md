# oxe_weather

## Purpose

`oxe_weather` simulates environmental weather systems for the world. It manages dynamic weather states, transitions, and climate-driven effects that influence simulation behavior.

## Dependencies

- `oxe_time` for time-of-day and seasonal progression.
- `oxe_core` for lifecycle and event propagation.
- `oxe_lib` for shared configuration and logging.

## Public APIs

- Query current weather state.
- Subscribe to weather change events.
- Request weather updates or transitions.

## Private APIs

- Internal weather generation routines.
- Climate zone modeling.
- Transition scheduling and persistence.

## Lifecycle

- Initialize weather zones and climate settings.
- Start weather progression during runtime.
- Emit weather events to other systems.
- Persist or snapshot weather state on shutdown.

## Configuration

- Weather zone definitions.
- Storm frequency and intensity.
- Seasonal variation and regional climate.

## Testing Strategy

- Unit tests for weather state transitions.
- Integration tests for time-based weather progression.
- Validation tests for event notification and persistence.

## Documentation Requirements

- Weather API reference.
- Configuration and climate modeling notes.
- Example integration with world systems.

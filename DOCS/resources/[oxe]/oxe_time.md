# oxe_time

## Purpose

`oxe_time` provides the authoritative world clock for OXE. It manages frame, tick, and world time progression and serves as the timing source for scheduled simulation work.

## Dependencies

- Kernel scheduler for tick progression.
- Service registry for time service discovery.

## Public APIs

- Query world, frame, and tick time.
- Register time-based callbacks.
- Advance world time.

## Private APIs

- Internal time source management.
- Clock synchronization and validation.

## Lifecycle

- Initialize the world clock and time counters.
- Start time progression during runtime.
- Expose time events and notifications.
- Persist or snapshot time state on shutdown.

## Configuration

- Time scale and progression policies.
- Calendar settings and offset.
- Tick interval and frame pacing.

## Testing Strategy

- Unit tests for time progression and boundary conditions.
- Integration tests for scheduler coordination.
- Validation tests for time persistence behavior.

## Documentation Requirements

- Public API reference for time services.
- World clock behavior and configuration notes.
- Examples of scheduled world events.

# Time Manager

## Purpose

The Time Manager is the kernel subsystem that provides authoritative frame, tick, and world time. It supports consistent timing for scheduling, simulation, and diagnostics.

## Responsibilities

- Maintain kernel frame time.
- Maintain deterministic tick time.
- Manage world time and calendar progression.
- Provide time queries for other subsystems.

## Public Interfaces

- `get_frame_time()`
- `get_tick_time()`
- `get_world_time()`
- `set_world_time(time)`
- `advance_world_time(delta)`
- `register_time_source(source)`

## Internal Responsibilities

- Track frame, tick, and world time counters.
- Synchronize time progression with the scheduler.
- Manage calendar and seasonal state if needed.
- Expose time change events.

## Lifecycle

- `startup`
  - Initialize time counters.
  - Register the world clock.
  - Validate timing configuration.
- `runtime`
  - Advance frame and tick time.
  - Advance world time based on kernel policies.
  - Notify scheduling and other subscribers on time changes.
- `shutdown`
  - Persist world time if required.
  - Stop time sources.

## Dependencies

- Depends on the kernel scheduler for tick progression.
- Uses the state manager for time configuration.
- Provides time data to scheduling, profiling, and metrics.

## Performance Concerns

- Time access should be extremely inexpensive.
- The time manager should not incur per-frame allocation.
- Time progression should maintain deterministic behavior for tick jobs.

## Security Concerns

- Control access to world time modifications.
- Validate any external time adjustments.
- Protect authoritative time from unauthorized change.

## Future Evolution

- Add multiple world time domains.
- Support local time contexts for nested simulations.
- Add configurable time dilation and epoch handling.

# Profiler

## Purpose

The Profiler provides runtime insight into kernel and framework performance. It identifies CPU, memory, and latency hotspots across resources and systems.

## Responsibilities

- Measure CPU timing for jobs and resources.
- Track memory usage.
- Record callback and event latency.
- Identify performance hotspots.
- Attribute cost to resources and subsystems.

## Public Interfaces

- `start_profiling()`
- `stop_profiling()`
- `record_scope(name, metadata)`
- `observe_memory(name, value)`
- `query_profile_data(filter)`
- `export_profile_report()`

## Internal Responsibilities

- Collect and store profiling events.
- Aggregate timing and memory data.
- Annotate events with resource metadata.
- Provide efficient query paths for diagnostics.

## Lifecycle

- `startup`
  - Initialize profiler storage.
  - Register profiling sources.
  - Validate profiling configuration.
- `runtime`
  - Collect CPU and latency data.
  - Record event and callback timing.
  - Identify hotspots and anomalous behavior.
- `shutdown`
  - Finalize profiling data.
  - Export reports if requested.
  - Clean up profiling state.

## Dependencies

- Depends on the scheduler and time manager for timing anchors.
- Uses the metrics subsystem for summary data.
- Coordinates with the resource manager for resource cost attribution.

## Performance Concerns

- Profiling should be as lightweight as possible.
- Use sampling for high-frequency observation.
- Avoid profiling overhead in production-critical paths.
- Provide configurable detail levels.

## Security Concerns

- Protect profiling data from unauthorized access.
- Mask or exclude sensitive resource identifiers.
- Ensure profiler hooks cannot be abused to alter runtime state.

## Future Evolution

- Add trace-based profiling and flame graph export.
- Support live profiling dashboards.
- Add configurable profiler zones with different sampling rates.

## Profiling Dimensions

- CPU timing
- Memory usage
- Callback latency
- Event latency
- Hotspots
- Resource cost

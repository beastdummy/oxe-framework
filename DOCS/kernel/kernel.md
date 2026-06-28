# Kernel

## Purpose

The Kernel is the runtime foundation of OXE. It is the engine that powers framework services, manages resource lifecycles, and provides shared runtime infrastructure. It is not gameplay logic; it is the systems layer that makes the framework run predictably and efficiently.

## Responsibilities

- Manage service registration and discovery.
- Coordinate resource startup, shutdown, and reload.
- Resolve dependencies between modules and services.
- Provide scheduling, timers, and frame management.
- Maintain framework-wide state and configuration.
- Expose version and runtime diagnostics.
- Host shared kernel services.

## Subsystem Communication Model

The kernel is composed of dedicated subsystems that collaborate through clearly defined interfaces.

Diagram:

```
        +-----------------+
        | ServiceRegistry |
        +--------+--------+
                 |
                 v
        +---------------------------+
        | DependencyResolution      |
        +--------+--------+--------+
                 |        |
                 v        v
        +-----------------+  +-----------------+
        | ResourceManager |  | StateManager    |
        +--------+--------+  +--------+--------+
                 |                   |
                 v                   |
        +-----------------+         |
        | Scheduler       |         |
        +--------+--------+         |
                 |                   |
                 v                   v
        +-----------------+  +-----------------+
        | TimeManager     |  | FeatureFlags    |
        +--------+--------+  +--------+--------+
                 |                   |
                 v                   v
        +-----------------+  +-----------------+
        | Metrics         |  | Profiler       |
        +--------+--------+  +--------+--------+
                 |                   |
                 v                   v
                +-----------------+
                | Cache           |
                +-----------------+
```

### Who owns service registration

The `ServiceRegistry` owns service registration. It is the authoritative directory for kernel and framework services. Resources and kernel subsystems register their capabilities and interfaces here.

### Who owns scheduling

The `Scheduler` owns scheduling. It manages frame jobs, tick jobs, time jobs, delayed jobs, repeating jobs, priorities, cancellation, and budget enforcement.

### Who owns lifecycle

The `ResourceManager` owns lifecycle orchestration. It coordinates startup, shutdown, reload, and failure recovery for resources and modules.

### Who owns dependency graphs

`DependencyResolution` owns dependency graphs. It computes the ordering required by the `ResourceManager` and validates capability and service dependencies.

### Who owns state

The `StateManager` owns global runtime state and configuration. It provides authoritative access to feature flags, runtime flags, and framework configuration.

### Who publishes metrics

The `Metrics` subsystem publishes runtime metrics. All kernel subsystems contribute metrics for events/sec, callbacks/sec, memory, tick duration, scheduler load, and resource startup time.

### Who provides timing

The `TimeManager` provides authoritative frame, tick, and world time. The `Scheduler` consumes timing information from the `TimeManager`.

### Who can access cache

The `Cache` subsystem provides fast storage. Any kernel subsystem may use it for hot data, but access should be scoped and coherent. The `StateManager` and `ResourceManager` coordinate cache consistency for shared data.

### Avoiding circular dependencies

- Subsystems should use the `ServiceRegistry` and `DependencyResolution` rather than importing each other directly.
- The communication model is directional: `ResourceManager` and `Scheduler` depend on `DependencyResolution`, `TimeManager`, and `StateManager`, but not vice versa.
- Shared state and configuration are provided by `StateManager`; subsystems should not form mutual dependencies by reading each other's internals.
- `Metrics`, `Profiler`, and `Cache` are supporting systems; they should observe and report rather than control primary lifecycle decisions.

## Public Interfaces

- Service registry access for registration and lookup.
- Resource manager APIs for lifecycle control.
- Scheduler interfaces for scheduling jobs and timers.
- State manager APIs for framework state and config.
- Metrics and profiling access for diagnostics.

## Internal Responsibilities

- Enforce kernel invariants and lifecycle order.
- Validate service and resource registration.
- Maintain internal dependency graphs.
- Coordinate bootstrap and shutdown sequences.
- Collect diagnostic data and publish runtime metrics.

## Lifecycle

- `bootstrap`
  - Load kernel configuration.
  - Initialize core kernel services.
  - Build the initial service registry.
- `start`
  - Begin resource loading and service activation.
  - Start the scheduler and timer systems.
  - Publish runtime diagnostics.
- `run`
  - Host the ongoing simulation and framework heartbeat.
  - Manage runtime state and respond to lifecycle requests.
- `shutdown`
  - Gracefully stop services and resources.
  - Persist state if required.
  - Flush metrics and diagnostic data.

## Dependencies

- Kernel services depend on the configuration and state manager.
- Resource lifecycle depends on dependency resolution.
- Scheduling depends on the timer and state subsystems.
- Diagnostics depend on the metrics and profiler subsystems.

## Performance Concerns

- The kernel must minimize its own overhead.
- Scheduler and dependency resolution should avoid expensive per-frame operations.
- Diagnostic collection must be lightweight and non-blocking.
- Service lookup should be efficient for hot paths.

## Security Concerns

- The kernel must validate registration and access to services.
- It must prevent unauthorized lifecycle actions.
- Shared services should enforce isolation and input validation.

## Future Evolution

- Add plugin-aware kernel extension points.
- Expand runtime diagnostics with trace recording.
- Introduce hot reload support for service and resource lifecycles.
- Add configurable runtime policies for performance tuning.

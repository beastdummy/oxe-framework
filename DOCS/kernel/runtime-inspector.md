# Runtime Inspector

## Purpose

The runtime inspector is a diagnostics interface for OXE. It provides visibility into kernel state, loaded resources, runtime health, and performance metrics.

## Responsibilities

- Show loaded resources and their health.
- Display service registry contents.
- Expose capability and feature flag status.
- Surface scheduler job queues and runtime load.
- Display event and callback rates and latency.
- Show memory usage and profiler data.
- Expose metrics, world time, active NPC counts, and active simulation zones.
- Surface recent errors and warnings.

## Future Resource: `oxe_inspector`

`oxe_inspector` is a diagnostics module for developers.

### Purpose

Provide a development-only interface for runtime inspection.

### Integration

- Pull data from Metrics and Profiler.
- Read the service registry and capability declarations.
- Query feature flags and active scheduler data.
- Use the state manager for configuration and visibility.

### Why it Matters

- Enables rapid diagnosis of runtime issues.
- Helps validate subsystem behavior during development.
- Makes kernel and world systems observable.
- Reduces guesswork when debugging complex interactions.

### Security Restrictions

- The inspector is development-only by default.
- Access should be restricted to trusted operators.
- It must not expose sensitive runtime state or private capability details in production.
- It should honor feature flags like `Feature.DebugOverlay` and `Feature.Profiler`.

### UI/NUI Panel

The inspector may be implemented as a developer panel or NUI overlay.

It should expose:

- Loaded resources and status.
- Resource health indicators.
- Service registry and capability graph.
- Active feature flags.
- Scheduler queue overview.
- Event and callback metrics.
- Profiler hotspots and latency data.
- Memory and runtime diagnostics.
- World time and active simulation zones.

### Future Evolution

- Add interactive debugging controls.
- Support remote inspection through secure channels.
- Record historical inspection snapshots.
- Integrate with automated diagnostics and alerting.

# oxe_core

## Purpose

`oxe_core` provides runtime orchestration for world simulation. It coordinates resource initialization, shared lifecycle hooks, player and simulation entry points, and framework-level event integration.

## Dependencies

- `oxe_lib` for shared transport and services.
- Kernel runtime services for lifecycle and scheduling.
- `oxe_time` and `oxe_database` for world state.

## Public APIs

- Core lifecycle hooks.
- Shared event broadcasts.
- Simulation bootstrap and shutdown control.
- Resource coordination utilities.

## Private APIs

- Internal orchestration routines.
- Resource startup sequencing.
- Framework diagnostics and health checks.

## Lifecycle

- Initialize core orchestration services.
- Coordinate startup of world systems.
- Emit shared framework events.
- Manage graceful shutdown and resource dependencies.

## Configuration

- Startup order and dependency policies.
- Shared runtime flags.
- Framework feature toggles.

## Testing Strategy

- Integration tests for startup and shutdown order.
- Unit tests for lifecycle control and event broadcast semantics.
- Failure injection tests for partial startup scenarios.

## Documentation Requirements

- Architecture overview of core orchestration.
- Lifecycle diagrams and service interactions.
- Public API summary.

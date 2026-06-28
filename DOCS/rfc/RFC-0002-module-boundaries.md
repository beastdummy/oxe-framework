# RFC-0002: Module Boundaries

## Problem

Without clear boundaries, framework modules can become tightly coupled, hard to maintain, and difficult to extend. Undefined module ownership leads to duplicate behavior, unclear responsibility, and fragile integration.

## Context

OXE is designed as a modular platform. The long-term success of the framework depends on well-defined module boundaries that separate world systems from player-facing concerns.

## Requirements

- Define ownership for common framework domains.
- Establish rules for inter-module dependencies.
- Prevent cyclic dependencies and accidental coupling.
- Provide a maintainable structure for future growth.

## Proposal

Enforce a layered module model:

- `oxe_lib` provides shared primitives, utilities, validation, and transport.
- Core runtime services (`oxe_core`, `oxe_time`, `oxe_database`) provide foundational world infrastructure.
- World systems (`oxe_weather`, `oxe_settlements`, `oxe_economy`, `oxe_factions`, `oxe_ai`) consume and extend core services.
- Feature modules (`oxe_transport`, `oxe_missions`, `oxe_investigation`) integrate world systems without violating layer boundaries.

Dependency rules:

- Lower-level modules may be consumed by higher-level modules.
- Higher-level modules should not expose implementation details to lower-level modules.
- Each module owns its domain and exposes public APIs through exports, events, and callbacks.

## Alternatives Considered

- Flat module structure with loose boundaries.
- Monolithic core with all systems in a single module.

## Tradeoffs

- Strong boundaries improve maintainability but require upfront architectural work.
- Loose boundaries are more flexible short-term but create long-term technical debt.
- Monolithic design reduces integration overhead but limits extensibility.

## Security

- Clear boundaries help enforce security by minimizing attack surface and limiting where authoritative decisions are made.
- World state ownership should remain within the owning module.

## Performance

- Well-defined boundaries enable focused optimization inside each module.
- Inter-module communication can be optimized through committed APIs and event contracts.
- Avoid cross-module polling by using event-driven coordination.

## Examples

- `oxe_settlements` owns settlement state and emits events consumed by `oxe_economy`.
- `oxe_weather` exposes a weather API that `oxe_ai` can query without depending on weather internals.
- `oxe_transport` uses `oxe_navigation` for path data instead of duplicating route logic.

## Future Work

- Document concrete module dependency graphs.
- Define module initialization and shutdown ordering.
- Create guidelines for module integration patterns.

## Decision Status

Proposed.

## Authors

- OXE Framework Team

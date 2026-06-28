# oxe_navigation

## Purpose

`oxe_navigation` provides pathing and navigation services for world entities. It supports route planning, region graphs, and movement infrastructure for NPCs and transport systems.

## Dependencies

- `oxe_time` for dynamic route updates.
- `oxe_world` for region and environment data.
- `oxe_core` for lifecycle integration.

## Public APIs

- Query navigation paths and waypoints.
- Request route calculations.
- Subscribe to navigation updates.

## Private APIs

- Internal graph construction.
- Pathfinding and route optimization.
- Topology and obstacle management.

## Lifecycle

- Initialize navigation data and region graphs.
- Update navigation state based on world changes.
- Serve path queries to consumers.
- Clean up navigation data on shutdown.

## Configuration

- Navigation mesh and region definitions.
- Movement cost and terrain modifiers.
- Dynamic obstacle policies.

## Testing Strategy

- Unit tests for pathfinding correctness.
- Integration tests with transport and AI.
- Robustness tests for topology changes.

## Documentation Requirements

- Navigation API reference.
- Configuration and pathing model documentation.
- Example scenarios for route planning.

# oxe_editor

## Purpose

`oxe_editor` provides world editing and scenario design tools. It enables designers to place objects, configure entities, and shape the simulation without modifying the core engine.

## Dependencies

- `oxe_world` for world context.
- `oxe_streaming` for active region management.
- `oxe_camera` for editor views.
- `oxe_core` for lifecycle integration.

## Public APIs

- Load and save editor scenes.
- Query editable entities and regions.
- Perform object placement and configuration.

## Private APIs

- Internal scene persistence.
- Editor state and undo/redo handling.
- Validation and constraint enforcement.

## Lifecycle

- Initialize editor tools and metadata.
- Activate editor mode during runtime.
- Manage editor state and object modifications.
- Persist or export editor scenes on shutdown.

## Configuration

- Editor layout and tool definitions.
- Placement rules and constraints.
- Export formats and persistence options.

## Testing Strategy

- Unit tests for editor state management.
- Integration tests with world and streaming systems.
- Validation tests for scene persistence.

## Documentation Requirements

- Editor API reference.
- Tool usage and configuration documentation.
- Example editor workflows.

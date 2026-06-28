# oxe_photo

## Purpose

`oxe_photo` provides in-world photography and capture tools. It supports image capture, metadata recording, and story documentation within the world simulation.

## Dependencies

- `oxe_camera` for capture control.
- `oxe_world` for scene context.
- `oxe_core` for lifecycle and storage integration.

## Public APIs

- Capture screenshots or photo records.
- Query photo metadata.
- Subscribe to photo capture events.

## Private APIs

- Photo metadata and storage management.
- Capture pipeline and formatting.
- Scene and camera binding.

## Lifecycle

- Initialize photo capture metadata.
- Process capture requests during runtime.
- Persist or export captured photos if configured.
- Clean up photo state on shutdown.

## Configuration

- Capture quality and format settings.
- Metadata fields and storage targets.
- Photo access and sharing policies.

## Testing Strategy

- Unit tests for capture metadata handling.
- Integration tests for camera and capture flow.
- Validation tests for storage and export.

## Documentation Requirements

- Photo API reference.
- Capture configuration documentation.
- Example photo capture workflows.

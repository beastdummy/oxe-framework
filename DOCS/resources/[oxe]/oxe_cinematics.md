# oxe_cinematics

## Purpose

`oxe_cinematics` provides cinematic sequences and story presentation tools for the world simulation. It enables scripted camera moves, actor choreography, and event-driven scene capture.

## Dependencies

- `oxe_camera` for camera control.
- `oxe_ai` for actor and NPC coordination.
- `oxe_world` for scene context.

## Public APIs

- Trigger cinematic sequences.
- Query cinematic state.
- Subscribe to cinematic completion events.

## Private APIs

- Sequence orchestration and timing.
- Actor and camera synchronization.
- Scene state management.

## Lifecycle

- Initialize cinematic templates and metadata.
- Execute sequences during runtime.
- Manage sequence interruptions and cleanup.
- Clean up cinematic state on shutdown.

## Configuration

- Cinematic templates and triggers.
- Sequence timing and blending.
- Actor and camera binding rules.

## Testing Strategy

- Unit tests for sequence orchestration.
- Integration tests with camera and AI actors.
- Recovery tests for interrupted cinematics.

## Documentation Requirements

- Cinematic API reference.
- Configuration and template documentation.
- Example cinematic story flows.

# RFC-0006: World Simulation

## Problem

The framework needs a design for a world that operates independently from players and supports persistent simulation.

## Context

OXE is transitioning from a player-first model to a world-centric simulation platform. The framework must define how the world clock, persistence, and autonomous systems work together.

## Requirements

- Support a persistent world clock and timeline.
- Allow simulations to continue without player presence.
- Provide a model for world entities and systems.
- Support scalable activation of world state.

## Proposal

Define a world simulation core with these concepts:

- World clock and time progression.
- Autonomous world entities (NPCs, animals, transport, economy).
- World state persistence and offline updates.
- Relevance-driven simulation activation.

The world simulation core should expose APIs for time queries, event scheduling, and entity activation.

## Alternatives Considered

- Player-triggered world updates only.
- Full continuous simulation without relevance filtering.

## Tradeoffs

- Full continuous simulation is more realistic but harder to scale.
- Relevance filtering improves performance but requires careful state management.
- Player-triggered updates are simple but break world independence.

## Security

- A persistent simulation must validate every world state transition.
- Changes to world state should be authorized by owning systems.
- The world clock should remain authoritative and tamper-resistant.

## Performance

- Use tick scheduling and relevance-based activation.
- Avoid processing inactive regions more than necessary.
- Store world state efficiently and load only required segments.

## Examples

- A settlement economy updates while no players are present.
- NPC schedules move through towns according to the world clock.
- Weather changes and crime incidents progress independently.

## Future Work

- Define world streaming and state activation strategies.
- Document world entity lifecycle and persistence conventions.
- Explore offline simulation batch processing.

## Decision Status

Proposed.

## Authors

- OXE Framework Team

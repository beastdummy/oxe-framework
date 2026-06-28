# RFC-0001: Framework Vision

## Problem

Existing roleplay and game frameworks are largely player-centric. They treat the player as the central actor and design the world around player activity, which makes it difficult to build systems that continue to behave meaningfully when players are absent.

## Context

OXE aims to become a world simulation framework. Its identity is defined by long-term persistence, emergent systems, and a world that exists independently of player connections.

## Requirements

- Define a clear long-term vision for OXE.
- Establish world-first design principles.
- Align future modules and architecture with the world simulation identity.
- Provide a reference for future framework decisions.

## Proposal

Adopt a world-centric vision for OXE:

- The world is the primary system.
- Players are entities within the world.
- World systems own NPCs, animals, weather, economy, crime, reputation, transport, settlements, territories, shops, resources, and time.
- The simulation continues to run even when no players are connected.

## Alternatives Considered

- Continue with a player-centric architecture.
- Build a hybrid architecture where player systems and world systems are equal.

## Tradeoffs

- World-centric architecture requires more initial infrastructure and simulation systems.
- It supports emergent behavior and persistence at the cost of greater complexity.
- Player-centric systems are simpler to implement but limit long-term world continuity.

## Security

- The world-centric model emphasizes server authority.
- It must minimize trust in client input and ensure world state changes are validated.
- Security boundaries become more critical when the world evolves independently.

## Performance

- World simulation requires efficient tick scheduling, state streaming, and level-of-detail management.
- The framework must avoid expensive per-entity processing at scale.
- Performance will be managed through relevance, streaming, and modular activation.

## Examples

- NPC schedules continue while no players are online.
- A settlement grows or declines due to supply and demand.
- Weather, transport, and crime systems progress without player intervention.

## Future Work

- Define the world clock and time progression APIs.
- Establish persistence and offline state management.
- Translate this vision into module boundaries and roadmap milestones.

## Decision Status

Proposed.

## Authors

- OXE Framework Team

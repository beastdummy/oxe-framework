# OXE Framework Roadmap

This roadmap outlines a long-term, world simulation technology strategy. OXE is no longer focused on player-centric resource scripts; it is designing a persistent simulation platform.

## Phase 1 — Foundations

### Stage 1 — oxe_lib
- Establish shared framework utilities.
- Implement logging, configuration, validation, and utility helpers.
- Provide safe transport for events, callbacks, and entity state.
- Define conventions and public API patterns.

### Stage 2 — oxe_core
- Build the core orchestration layer.
- Manage world state lifecycle and service initialization.
- Provide runtime coordination for simulation modules.
- Implement world clock, tick scheduling, and persistence hooks.

### Stage 2a — oxe_kernel
- Build the kernel runtime for OXE, responsible for service discovery, lifecycle orchestration, scheduling, and shared state.
- Implement the capability system and service contract validation.
- Add feature flag support and configurable server profiles.
- Provide runtime profiling, metrics gathering, and lightweight diagnostics hooks.
- Design `oxe_inspector` as a developer diagnostics resource for runtime visibility.
- Enable safe module loading, dependency validation, and runtime inspection.

### Stage 3 — oxe_database
- Add persistence and storage abstraction for world state.
- Implement query, migration, and normalization patterns.
- Support robust serialization for NPCs, settlements, and economy.
- Enable offline world persistence beyond active players.

## Phase 2 — World Systems

### Stage 4 — oxe_time
- Implement a world clock with day/night cycles.
- Add seasonal progression and environmental triggers.
- Provide time-based APIs for schedules and events.
- Support independent world progression and acceleration.

### Stage 5 — oxe_weather
- Simulate regional weather systems and transitions.
- Manage storms, temperature, wind, and precipitation.
- Provide world state for environmental and gameplay effects.

### Stage 6 — oxe_settlements
- Simulate settlements, population growth, and infrastructure.
- Manage buildings, commerce, guard presence, and services.
- Track settlement health, ownership, and evolution.

### Stage 7 — oxe_economy
- Build a dynamic economy with supply, demand, and pricing.
- Model resource flows, trade, and market shifts.
- Integrate settlements, transport, and NPC consumption.
- Support economic shocks, scarcity, and opportunity.

## Phase 3 — Living World

### Stage 8 — oxe_animals
- Simulate animal populations and ecosystem behavior.
- Manage migration, herds, predators, and hunting.
- Provide natural resource generation and ecosystem feedback.

### Stage 9 — oxe_factions
- Model factions, alliances, and territorial influence.
- Track reputation and political relationships.
- Drive world-level conflict, diplomacy, and power shifts.

### Stage 10 — oxe_crime
- Track crime incidents, suspects, and evidence.
- Manage law enforcement, wanted status, and investigation.
- Support escalation based on faction influence and territory.

### Stage 11 — oxe_npc
- Build NPC memory, schedules, and social behavior.
- Provide civilian, lawman, and bandit AI archetypes.
- Manage individual NPC goals, relationships, and reactions.

## Phase 4 — Emergent Simulation

### Stage 12 — oxe_missions
- Generate missions rooted in world state.
- Connect missions to factions, settlements, and events.
- Support procedural and story-driven objectives.

### Stage 13 — oxe_transport
- Simulate transport networks, routes, and logistics.
- Manage wagons, rail, boats, and caravans.
- Provide cargo movement, delays, and route planning.

### Stage 14 — oxe_investigation
- Implement investigative cases, clues, and witness systems.
- Track timelines, suspects, and evidence chains.
- Support procedural investigations with world memory.

### Stage 15 — oxe_events
- Create procedural world events from simulation state.
- Support natural disasters, market shocks, and social unrest.
- Enable the world to generate stories independent of players.

## Phase 5 — Creative Tools and Scale

### Stage 16 — oxe_streaming
- Manage world streaming, entity relevance, and level-of-detail.
- Support large-scale persistent worlds with efficient activation.
- Provide runtime rules for state loading and unloading.

### Stage 17 — oxe_navigation
- Provide navigation and pathing for AI and transport.
- Manage dynamic routes, obstacle avoidance, and region graphs.
- Optimize world movement for large numbers of actors.

### Stage 18 — oxe_audio
- Provide world-driven ambient and event audio.
- Manage environment-based soundscapes and dynamic cues.
- Support audio as a simulation signal for player immersion.

### Stage 19 — oxe_camera
- Offer cinematic camera tools and world observation modes.
- Support scene capture, debug cameras, and narrative presentation.
- Provide a foundation for story-driven visualization.

### Stage 20 — oxe_editor
- Provide world editing and scenario design tools.
- Manage object placement, entity settings, and persistent state.
- Enable designers to shape the simulation without script-level changes.

## Long-Term Vision

- Build a simulation platform rather than a collection of scripts.
- Support world state persistence independent of player sessions.
- Enable emergent behavior across NPCs, economies, and environments.
- Design for scalability, modularity, and long-term evolution.

## Five-Year Goals

- A world that runs when no players are present.
- Rich settlement ecosystems and faction conflict.
- Adaptive weather, seasons, and environmental hazards.
- Dynamic economy and transport systems.
- Procedural investigations, crime, and social consequences.
- Tools for designers to create and iterate on world content.

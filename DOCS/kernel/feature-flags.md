# Feature Flags

## Purpose

Feature flags provide a runtime mechanism to enable or disable optional framework behavior. They allow the OXE kernel to support multiple server profiles and phased rollouts without changing module code.

## Responsibilities

- Declare feature flags with explicit names.
- Allow configuration-driven enablement or disablement.
- Expose feature availability to modules.
- Support server profiles composed of flags.

## What is a Feature Flag?

A feature flag is a named toggle representing an optional capability or mode.

Examples:

- `Feature.WorldSimulation`
- `Feature.DynamicEconomy`
- `Feature.AdvancedAI`
- `Feature.Animals`
- `Feature.Cinematics`
- `Feature.DebugOverlay`
- `Feature.ExperimentalStreaming`
- `Feature.Profiler`

## Declaration

Features are declared by the kernel and by modules that provide optional behavior.

Example:

- `oxe_world` may declare `Feature.WorldSimulation`.
- `oxe_economy` may declare `Feature.DynamicEconomy`.
- `oxe_inspector` may declare `Feature.DebugOverlay` and `Feature.Profiler`.

## Enablement

Feature flags are enabled or disabled through configuration and server profile selection.

- Global configuration sets default flag values.
- Server profiles can override feature settings.
- Runtime flags may be adjustable in development mode.

## Checking Availability

Modules query feature availability through the state manager or a feature service.

Example checks:

- `is_feature_enabled('Feature.DynamicEconomy')`
- `assert_feature_available('Feature.AdvancedAI')`

Modules should gate optional systems and gracefully degrade when features are disabled.

## Server Profiles

Feature flags make server profiles possible by grouping toggles.

Example profiles:

- `minimal` — Basic runtime with essential kernel services only.
- `roleplay` — Adds social systems, UI integration, and core world features.
- `survival` — Enables economy, dynamic weather, and resource scarcity.
- `tactical` — Enables advanced AI, reputation, and crime systems.
- `full_simulation` — Enables all world systems and emergent behavior.
- `development` — Enables debugging, profiling, and experimental systems.

## Benefits

Feature flags help by:

- Reducing complexity for small or specialized deployments.
- Allowing staged rollout of experimental systems.
- Supporting different server modes from the same codebase.
- Making optional behavior explicit and configurable.

## Future Evolution

- Add feature dependencies and guard chains.
- Support runtime toggling in development mode.
- Expose active feature sets in the runtime inspector.
- Use feature flags for canary releases and experiment management.

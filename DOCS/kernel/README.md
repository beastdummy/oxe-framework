# Kernel Documentation

## What the Kernel Is

The Kernel is the runtime engine for OXE. It is the coordination layer that provides shared services, lifecycle management, scheduling, dependency resolution, and runtime diagnostics.

The Kernel is not gameplay logic. It is the foundational runtime that supports all OXE subsystems.

## Main Subsystems

- `ServiceRegistry` — manages service registration and discovery.
- `Scheduler` — manages timed and prioritized jobs.
- `ResourceManager` — governs resource lifecycles.
- `DependencyResolution` — resolves and validates dependencies.
- `StateManager` — stores global runtime state and configuration.
- `TimeManager` — provides authoritative frame, tick, and world time.
- `Metrics` — collects runtime observability data.
- `Profiler` — measures performance and latency.
- `Cache` — provides fast temporary storage.

## How to Read the Kernel Documentation

Start with `kernel.md` for the overall architecture. Then read individual subsystem documents for the details of each component.

## The Role of Capabilities

Capabilities describe what a module can do and how it integrates with other systems. They are a finer-grained contract than resource names and help the Kernel validate dependencies and permission boundaries.

Read `capability-system.md` for the formal capability architecture.

## The Role of Feature Flags

Feature flags provide configurable runtime behavior and server profiles. They allow the Kernel to enable or disable optional systems cleanly.

Read `feature-flags.md` for feature declaration and profile design.

## The Future Role of `oxe_inspector`

`oxe_inspector` is the planned runtime diagnostics module. It will expose loaded resources, runtime health, metrics, profiler data, and other kernel insights.

Read `runtime-inspector.md` for the proposed inspector design.

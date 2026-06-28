# OXE Repository Architecture

## Purpose

This document describes the structure and architecture of the OXE repository. The repository is organized to support a mature open-source world simulation framework with clear boundaries between documentation, runtime modules, tests, tools, and examples.

## Top-Level Structure

- `.github/` - GitHub workflow and contribution metadata.
- `.vscode/` - Shared Visual Studio Code settings and launch definitions.
- `docs/` - Primary user-facing and architecture documentation.
- `docs/rfc/` - RFCs for architectural decisions.
- `docs/kernel/` - Kernel and runtime architecture documents.
- `docs/world/` - World simulation design and system analysis.
- `resources/` - Resource packages, including the OXE resource namespace.
- `resources/[oxe]/` - OXE resource definitions and future resource design.
- `tests/` - Automated tests and testing infrastructure.
- `tools/` - Developer utilities for code generation, validation, and automation.
- `scripts/` - Shell and platform scripts for build, deployment, and maintenance.
- `examples/` - Example configurations, resource setups, and usage scenarios.
- `templates/` - Templates for resources, documentation, and CI workflows.
- `benchmarks/` - Performance benchmark definitions and results.
- `profiling/` - Profiling guides, captures, and performance diagnostics.

## Principles

- Separate architecture and implementation.
- Keep documentation close to design.
- Organize runtime code under `resources/` with a clear resource namespace.
- Provide dedicated directories for testing, tools, and performance work.
- Support open-source contribution with community guidance, code style, and security policies.

## Resource Namespace

The `resources/[oxe]` directory is the canonical home for OXE framework resources. Each resource is designed as a modular package with its own lifecycle, configuration, and documentation.

## Documentation Layers

- `docs/` contains high-level project documentation and guides.
- `docs/rfc/` records design decisions as formal proposals.
- `docs/kernel/` describes the runtime kernel architecture.
- `docs/world/` captures the world simulation architecture and system design.

## Development and Contribution

- Root documentation files provide contribution, security, and development guidance.
- The repository layout is intentionally structured for discoverability and long-term maintainability.

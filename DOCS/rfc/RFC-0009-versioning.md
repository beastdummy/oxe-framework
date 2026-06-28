# RFC-0009: Versioning

## Problem

As OXE evolves, the framework needs a clear versioning policy for modules, APIs, and compatibility guarantees. Without it, changes can break dependent systems unexpectedly.

## Context

OXE is designed to be modular and long-lived. Versioning must support safe evolution of public APIs, exports, and world systems.

## Requirements

- Define versioning rules for modules and public APIs.
- Support backward compatibility when feasible.
- Provide upgrade guidance for breaking changes.

## Proposal

Adopt semantic versioning principles with module-level version metadata.

- Use major/minor/patch semantics for resource APIs.
- Treat breaking public API changes as major revisions.
- Document compatibility expectations in module release notes.
- Keep internal implementation changes separate from public API versioning.

## Alternatives Considered

- No versioning policy.
- Ad hoc version numbers per module.

## Tradeoffs

- Strict versioning adds process overhead but improves confidence.
- Loose versioning is easier short-term but increases upgrade risk.

## Security

- Versioning helps avoid accidental security regressions by making API changes explicit.
- It supports controlled rollout of security-critical fixes.

## Performance

- Versioning has minimal performance impact.
- It may require compatibility layers for older client expectations.

## Examples

- `oxe_economy` v1.2.0 adds a new price query export.
- `oxe_settlements` v2.0.0 changes settlement data structure.

## Future Work

- Define compatibility guidelines for resource interdependencies.
- Add automation for version metadata and release notes.
- Establish a deprecation policy.

## Decision Status

Proposed.

## Authors

- OXE Framework Team

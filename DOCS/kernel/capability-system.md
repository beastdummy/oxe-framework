# Capability System

## Purpose

The capability system defines a declarative contract for what each module can do. It decouples system integration from resource names and enables more precise compatibility, permission, and plugin safety checks.

## Responsibilities

- Define capabilities as named abilities or access rights.
- Allow resources to declare which capabilities they provide.
- Allow resources to declare which capabilities they require.
- Validate capability dependencies during startup.
- Enable runtime capability discovery and inspection.

## What is a Capability?

A capability is a named contract describing a feature or permission set.

Examples:

- `World.Weather.Read`
- `World.Weather.Write`
- `World.Weather.Events`
- `World.Time.Read`
- `World.Time.Write`
- `World.Economy.Read`
- `World.Economy.Write`
- `AI.NPC.Read`
- `AI.NPC.Control`
- `Crime.Report.Create`
- `Crime.Investigation.Read`

Capabilities are not resource identifiers; they are orthogonal properties that describe what a module can do.

## Resource Declaration

### Provided Capabilities

Resources declare capabilities they provide so that other modules can depend on behavior instead of names.

Example:

- `oxe_weather` provides `World.Weather.Read`, `World.Weather.Write`, and `World.Weather.Events`.
- `oxe_time` provides `World.Time.Read` and `World.Time.Write`.

### Required Capabilities

Resources declare capabilities they require in order to function.

Example:

- `oxe_ai` requires `World.Time.Read` and `AI.NPC.Read`.
- `oxe_crime` requires `Crime.Report.Create` and `World.Time.Read`.
- `oxe_missions` may require `World.Economy.Read` and `AI.NPC.Control`.

## Capability Validation

During startup, the kernel validates capability dependencies before resources are activated.

Validation steps:

- Collect declared provided and required capabilities for each resource.
- Build a capability dependency graph.
- Confirm every required capability is provided by at least one active resource.
- Detect missing or conflicting capability requirements.
- Fail early if a required capability is not satisfied.

Validation happens as part of the dependency resolution phase and before service activation.

## Modular Benefits

Capabilities improve modularity by:

- Allowing resources to depend on functionality rather than specific modules.
- Making substitution easier when multiple providers can fulfill the same capability.
- Reducing tight coupling between resource names.
- Enabling safer plugin insertion and extension.

## Permissions and Plugin Safety

Capabilities can also form the basis of runtime permissions.

- Plugins can request capabilities they require.
- The kernel can grant or deny capabilities based on policy.
- Capability checks can enforce limited access to sensitive systems.

Examples:

- A plugin may be allowed `World.Weather.Read` but not `World.Weather.Write`.
- A debugging tool may receive `AI.NPC.Read` but not `AI.NPC.Control`.

## Future Evolution

- Add capability versioning.
- Support optional capabilities and fallback behavior.
- Expose capability discovery through the runtime inspector.
- Integrate capabilities with feature flags for gated behavior.

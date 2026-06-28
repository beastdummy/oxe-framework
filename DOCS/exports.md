# OXE Framework Exports

## Purpose

Exports define public service contracts for cross-resource integration. They should be stable, minimal, and clearly documented.

## Design Principles

- Expose high-level operations, not internal implementation details.
- Keep export APIs small and specific.
- Avoid using exports to share private state or helpers.

## Naming

- Use descriptive names that reflect the operation.
- Avoid generic or ambiguous identifiers.
- Prefer resource-scoped names when appropriate.
- Example: `exports('get_player_data', get_player_data)`.

## Validation

- Validate all arguments at the export boundary.
- Use explicit type and range checks.
- Fail fast on invalid input.

## Return Contracts

- Return explicit values.
- Prefer structured tables for complex responses.
- Document whether the export may return `nil`.

Example:

```lua
return {
  ok = true,
  data = player_data
}
```

## Compatibility

- Maintain backward compatibility wherever possible.
- Add new exports instead of changing existing signatures.
- When breaking changes are unavoidable, update resource versioning and document the change.

## Security

- Do not expose exports that permit arbitrary execution or access to internal state.
- Keep sensitive operations behind server-side permission checks.
- Use exports only as part of a controlled integration surface.

## Best Practices

- Use exports for integration points between resources.
- Prefer events and callbacks for asynchronous or complex workflows.
- Keep the public API surface shallow and stable.

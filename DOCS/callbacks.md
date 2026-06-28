# OXE Framework Callback Rules

## Purpose

Callbacks provide a request/response pattern for client-server interactions when a direct return value is required. They must be explicit, secure, and deterministic.

## Naming

- Use the `oxe:callback:` prefix.
- Use descriptive, domain-oriented names.
- Example: `oxe:callback:player_get_profile`, `oxe:callback:inventory_transfer`.

## Registration

- Register callbacks explicitly on the server.
- Do not accept arbitrary callback names from untrusted input.
- Keep callback handlers scoped to their owning resource.

## Request/Response Contract

Responses should use a consistent structure:

```lua
{
  ok = true,
  data = result
}
```

Failure responses should be explicit:

```lua
{
  ok = false,
  error = 'invalid_parameters'
}
```

- `ok` indicates success.
- `data` contains the result payload.
- `error` describes expected failure conditions.

## Request IDs

- Assign a unique request ID for each callback call.
- Use the request ID to correlate responses.
- Keep request IDs concise and collision-resistant.

## Timeout Behavior

- Implement client-side timeouts for pending callback requests.
- Clean up pending requests after response or timeout.
- Notify the caller if a request exceeds its timeout.

## Error Handling

- Validate callback inputs before execution.
- Use `pcall` or equivalent inside server handlers.
- Return guarded error objects rather than throwing raw errors.
- Do not expose internal stack traces or sensitive data to clients.

## Transport Safety

- Use safe transport helpers from `oxe_lib` rather than raw network trigger functions.
- Avoid sending callback payloads containing internal references or large binary data.
- Keep callback payloads structured and minimal.

## Security

- Never execute callbacks based solely on untrusted names.
- Validate callback names against a registry before invoking handlers.
- Ensure the server enforces permission checks for sensitive callbacks.
- Reject invalid or unsupported callback requests gracefully.

## Best Practice

Use callbacks when a direct response is required. Use events for broadcast or notification flows. Keep each callback focused on a single purpose and document its input/output schema.

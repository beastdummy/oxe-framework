# OXE Framework Event Rules

## Event Namespace

All OXE events must use the `oxe:` prefix to make ownership explicit and avoid collisions.

Examples:

- `oxe:player:loaded`
- `oxe:inventory:item_used`
- `oxe:world:zone_entered`

## Naming Pattern

Use colon-separated segments with a clear domain and action.

Pattern:

`oxe:<domain>:<action>`

Examples:

- `oxe:character:loaded`
- `oxe:target:interaction_started`
- `oxe:ui:menu_closed`

## Event Transport

- Local events: `OXE.Events.emit` / `OXE.Events.on`
- Client-to-server events: `OXE.Events.emitServer`
- Server-to-client events: `OXE.Events.emitClient`

Use transport helpers in `oxe_lib` rather than raw `TriggerEvent` or `TriggerServerEvent` calls.

## Design Guidelines

- Keep event payloads small and explicit.
- Prefer named fields in tables over positional arguments.
- Do not use events to transfer large data payloads.
- Avoid using events for transactional or stateful logic.
- Use events for notifications, not direct command flows.

## Registration Rules

- Validate event names before registering or emitting.
- Avoid literal strings throughout the codebase; centralize event names when possible.
- Do not expose internal transport event names outside `oxe_lib`.

## Security and Safety

- Treat event payloads as untrusted input when crossing the client/server boundary.
- Sanitize all fields and validate required properties.
- Do not execute arbitrary callbacks or handlers based on untrusted event content.

## Example Pattern

```lua
local event_name = 'oxe:inventory:item_used'

OXE.Events.on(event_name, function(payload)
  if type(payload) ~= 'table' then
    return
  end

  OXE.Logger.info('Item used', payload)
end)
```

## Best Practice

Use events to decouple systems and communicate state changes, while keeping the protocol predictable and auditable.

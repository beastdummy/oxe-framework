# OXE Framework Naming Conventions

## Resource Names

- Use `oxe_` prefix for all OXE resources.
- Keep names lowercase and use underscores.
- Example: `oxe_lib`, `oxe_core`, `oxe_inventory`.

## File Names

- Use lowercase with underscores.
- Lua modules should reflect their responsibility.
- Example: `events.lua`, `callbacks.lua`, `player_data.lua`.

## Variables

- Use `snake_case` for local variables.
- Use descriptive names.
- Avoid abbreviations unless commonly understood.

Example:

```lua
local player_id = source
local event_name = 'oxe:player:loaded'
```

## Constants

- Use uppercase with underscores.
- Store in config or constant modules.

Example:

```lua
local MAX_INVENTORY_SLOTS = 40
```

## Functions

- Use `snake_case` for functions.
- Name functions by behavior.

Example:

```lua
function OXE.Utils.safe_json_encode(value)
```

## Classes / Tables

- Use `PascalCase` for table-based classes or constructors.
- Keep class-like structures limited and explicit.

Example:

```lua
local PlayerState = {}
```

## Exports

- Use clear, explicit export names.
- Avoid generic or ambiguous identifiers.
- Prefer resource-scoped names when appropriate.

Example:

```lua
exports('get_player_data', get_player_data)
```

## Events

- Use the `oxe:` namespace for all public events.
- Use colon-separated domain and action segments.
- Use `resource:action` style naming.

Example:

- `oxe:character:loaded`
- `oxe:inventory:item_used`

## Callbacks

- Use the `oxe:callback:` namespace for callback identifiers.
- Keep names descriptive and resource-oriented.

Example:

- `oxe:callback:player_get_profile`
- `oxe:callback:inventory_transfer`

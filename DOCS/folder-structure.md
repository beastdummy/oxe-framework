# OXE Framework Folder Structure

A consistent folder structure makes OXE resources easier to understand, test, and maintain. Every resource should reflect the same pattern.

## Recommended Layout

- `client/`
  - Client-side entry scripts and feature modules.
- `server/`
  - Server-side entry scripts and backend logic.
- `shared/`
  - Code shared by client and server.
- `config/`
  - Default configuration values and constants.
- `locales/`
  - Translation tables and localization strings.
- `docs/`
  - Resource documentation and design notes.
- `fxmanifest.lua`
  - Resource manifest and dependency declaration.

Example structure:

```
resource_name/
  client/
    init.lua
    events.lua
  server/
    init.lua
    handlers.lua
  shared/
    init.lua
    utils.lua
  config/
    default.lua
  locales/
    en.lua
    es.lua
  docs/
    usage.md
    design.md
  fxmanifest.lua
```

## Structure Guidelines

- Keep runtime state out of `config/`; use it only for defaults.
- Avoid placing shared runtime logic in `client/` or `server/`.
- Use `shared/` for helpers, schemas, and validation logic reused by both sides.
- Add resource-specific documentation to `docs/`.
- Keep `fxmanifest.lua` at the resource root.

## Resource Rules

- `client/` must contain UI, input handling, and game-side behavior.
- `server/` must contain authoritative logic, database access, and permission checks.
- `shared/` must contain transport-safe utilities, types, and common helpers.
- `config/` should expose plain tables and constants, not stateful objects.
- `locales/` should be a simple map of keys to translated strings.

## File Responsibilities

- `client/init.lua` and `server/init.lua` are the entry points.
- Use descriptive file names for feature modules, such as `player.lua`, `inventory.lua`, or `events.lua`.
- Avoid mixing unrelated concerns in a single file.

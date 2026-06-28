# OXE Framework Research

This research document captures design decisions and trade-offs for the OXE Framework.

## Transport Safety

- Favor explicit event and callback namespaces.
- Avoid raw network trigger functions outside `oxe_lib`.
- Validate transport identifiers to prevent unintended execution.

## Separation of Concerns

- Keep shared infrastructure separate from feature logic.
- Use `oxe_lib` for foundation services and avoid mixing gameplay code into it.
- Domain resources should own their data and interactions.

## Lua 5.4 Compatibility

- Use Lua 5.4 features only when supported by the target runtime.
- Keep code compatible with RedM conventions and standard APIs.

## Maintainability

- Prefer small modules and clear contracts.
- Document public APIs and dependencies.
- Use consistent naming and folder conventions across resources.

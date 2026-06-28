# OXE Framework Coding Standard

## Formatting

- Use 4 spaces per indentation level.
- Do not use tabs.
- Keep lines under 100 characters when practical.
- Separate logical sections with blank lines.
- Group related local declarations at the top of the file.

## Naming and Style

- Use `snake_case` for local variables and functions.
- Use `PascalCase` for class-like tables or constructors.
- Use `UPPER_SNAKE_CASE` for constants.
- Prefer expressive names over abbreviations.
- Keep private helper names clearly distinct from public APIs.

## Function Design

- Keep functions focused and short.
- Aim for no more than 30 lines per function.
- Return early on invalid input.
- Avoid deep nesting by extracting helper functions.
- Validate arguments at the start of every public function.

## Comments and Documentation

- Use comments to explain intent, not implementation.
- Do not document obvious code.
- Use block comments only for file-level summaries or complex algorithms.
- Keep inline comments minimal and meaningful.

## Error Handling

- Validate inputs early with guard clauses.
- Return clear error objects or boolean flags.
- Use logs for recoverable errors and warnings.
- Reserve exceptions for truly unrecoverable failures.

## Module Structure

- Keep each module focused on a single concern.
- Use local tables for internal state.
- Expose only the public API from each module.
- Prefer small helper modules over large monolithic files.

## Globals and Scope

- Only the root `OXE` table is permitted as a global.
- Avoid additional globals.
- Use `local` for all module variables and functions.
- Keep runtime state inside module tables or local closures.

## Validation and Safety

- Use explicit type checks for external inputs.
- Avoid implicit conversions.
- Handle nil values gracefully.
- Fail fast when required invariants are violated.

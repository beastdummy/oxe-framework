# OXE Framework Logging

## Purpose

Logging is the primary mechanism for tracing framework behavior and diagnosing issues. Logs should be consistent, informative, and safe.

## Log Levels

- `Info` - normal runtime state and lifecycle events.
- `Warn` - recoverable issues or unexpected conditions.
- `Error` - failures that prevent an operation from completing.
- `Debug` - developer diagnostics and internal state.
- `Trace` - verbose low-level information for deep troubleshooting.

## Formatting

- Prefix each log with the resource marker and level.
- Example: `[OXE_LIB] [INFO] Resource initialized.`
- Keep log messages concise and readable.

## Usage

- Use `Info` for startup, shutdown, and standard workflow milestones.
- Use `Warn` for invalid input or recoverable edge cases.
- Use `Error` for errors that require investigation.
- Use `Debug` for conditionally enabled diagnostics.
- Use `Trace` only when detailed execution insight is necessary.

## Safety

- Do not log sensitive or private data.
- Avoid printing entire payloads unless necessary for debugging.
- Prefer structured message content over raw tables when possible.

## Best Practices

- Use logs to document intent and failure modes.
- Avoid excessive logging in hot loops.
- Enable debug and trace output only during development or troubleshooting.
- Keep log level behavior consistent across resources.

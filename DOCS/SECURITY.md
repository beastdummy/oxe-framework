# OXE Security Policy

## Reporting a Vulnerability

Please report security issues privately to the project maintainers. Do not disclose exploit details in public issue trackers.

## Security Practices

- Validate all external input.
- Use server-authoritative validation for runtime state.
- Keep sensitive data out of logs and metrics unless explicitly sanitized.
- Review changes to public API surfaces carefully.

## Security Responsibilities

- Document security-sensitive behavior in `docs/`.
- Protect runtime and resource lifecycle operations.
- Enforce authorization for capability-sensitive actions.

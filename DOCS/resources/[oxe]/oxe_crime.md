# oxe_crime

## Purpose

`oxe_crime` tracks criminal activity, incidents, suspects, and law enforcement response. It forms the foundation for investigation, reputation, and justice systems.

## Dependencies

- `oxe_factions` for gang and faction crime influence.
- `oxe_law` for law enforcement and justice procedures.
- `oxe_reputation` for reputation impact.
- `oxe_database` for incident persistence.

## Public APIs

- Query crime incidents and status.
- Subscribe to crime events.
- Report incidents or request enforcement.

## Private APIs

- Incident generation and classification.
- Suspect tracking and evidence modeling.
- Enforcement response orchestration.

## Lifecycle

- Initialize crime tracking at startup.
- Monitor world events and generate incidents.
- Emit crime alerts and status changes.
- Persist crime data on shutdown.

## Configuration

- Crime severity and classification.
- Response rules and incident escalation.
- Evidence handling and resolution policies.

## Testing Strategy

- Unit tests for incident tracking.
- Integration tests with factions and law systems.
- Persistence validation tests.

## Documentation Requirements

- Crime API reference.
- Configuration and response model documentation.
- Example investigation scenarios.

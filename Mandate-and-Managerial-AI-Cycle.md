# Mandate and Managerial AI Cycle

```mermaid
flowchart TD
    Create[OrgMandateManager create_mandate] --> State[world_state org_mandates]
    Create --> SQL[(SQLite org_mandates)]
    State --> Guard[Direct-intervention guard]
    Guard --> Auth[Lock/assistance authorization]
    Auth -->|unauthorized| Friction[loyalty/stress and excuse]
    Auth -->|authorized| Allow[intervention allowed]
    State --> Boundary[Week or staggered month close]
    Boundary --> Collision[Dyadic 4-axis scope collision]
    Boundary --> Report[OCEAN manager report/escalation]
    Boundary --> Subsidiary[ARMS_LENGTH macro remittance cycle]
    Collision --> Memo[collision event and diary memo]
    Report --> Memo
    Subsidiary --> Memo
```

Mandate scope matching covers spatial district, premises/establishment, item
category, and verb axes. Direct interventions are governed by commitment locks
and solicited assistance windows. Horizon rollover evaluates pairwise
collisions, reporting/escalation, and `ARMS_LENGTH` remittance exceptions.

# Persistence and Audit Flow

```mermaid
flowchart TD
    State[GameState] --> Save[SaveManager]
    DB[DBManager / SQLite] --> Save
    Layout[CityCrafter visual layout] --> Save
    Save --> Slot[user://saves/<slot>]
    Slot --> Load[SaveManager.load_game]
    Load --> State
    Load --> DB

    Modules[Scenario and catalog modules] --> Validator[CatalogValidator]
    State --> SystemAudit[SystemAuditor]
    DB --> SystemAudit
    DB --> CityAudit[CityAuditor]
    Queries[SocietyQueries audit methods] --> CityAudit
    Validator --> Reports[audit logs / reports]
    SystemAudit --> Reports
    CityAudit --> Reports
```

`CatalogValidator` checks authored catalog and cross-manifest integrity.
`SystemAuditor` checks generated runtime health, while `CityAuditor` combines
world-state and read-only SQL checks. `CityAuditor` delegates those queries to
the typed audit methods in `systems/society_queries.gd`, requires the database
to already be open, and writes a Markdown report under
`user://city_audits/`; it is not an independent mutation layer.

For folder ownership boundaries, see [[Systems-Reference]].

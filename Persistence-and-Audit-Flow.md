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
    Ops[OperationsController] --> Records[OrgRecordLedger]
    Records --> DB
    DB --> Records
    Records --> Inbox[DesktopSlipStack]
    Inbox --> Commands[File / discard UI commands]
    Commands --> Records
    Records --> Views[Filed inscriptions in domain views]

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

## Organizational paper trail

`org_records` is part of the slot's SQLite database, not `game_state.json`.
After a turn, `OperationsController` saves translated feedback cards as
`PENDING` records and diary memos as `FILED` records scoped to that simulation
day. When the city inbox is mounted, `hydrate_pending_slips()` reloads pending
cards for the crew organization. Filing a card changes its record to `FILED`
with a domain/scope; discarding it marks it `DISCARDED` using the `BINNED`
disposal method.

Diary, finance, district dossier, and operative dossier opens query filed or
archived records for their supported scope and bind them as inscriptions.
The live inbox path uses persistence, filing, and binning; retention purges,
storage-medium conversion, premises summaries, and seizure are ledger APIs
that are not currently invoked by this UI flow. See
[[Database-Schema#org_records]] for the schema and indexes, and
[[UI-Contracts#viewhost-and-inbox]] for the UI path.

For folder ownership boundaries, see [[Systems-Reference]].

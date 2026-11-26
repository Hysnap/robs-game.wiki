# Boot, Scenario, and State Initialization

This flow documents how the active scenario and authored modules become the
canonical runtime state. See [[Scenario-Flavour-and-Module-Loading]] for how
optional flavour modules are selected and mounted.

```mermaid
flowchart TD
    Project[Godot project startup] --> Rules[business_rules.cfg]
    Rules --> Manifest[ScenarioManifestManager]
    Manifest --> Scenario[society manifest and modules]
    Scenario --> Labels[db_labels dictionaries]
    Scenario --> Catalog[CommodityManager]
    Scenario --> Calendar[CalendarHelper]
    Scenario --> Config[Game configuration]
    Labels --> DB
    Calendar --> DB
    Config --> State[GameState]
    Catalog --> State
    DB --> State
```

`ScenarioManifestManager` is the authoritative module resolver. Consumers
should load registered modules through it instead of reading scenario files
directly. `DBManager` loads the manifest's `db_labels` dictionary and any
active flavour label overlays into `system_labels`; it does not harvest labels
from taxonomy modules at runtime. `TaxonomyHarvester` is used by the
`tools/sync_db_labels.gd` authoring utility. `GameState` owns the in-memory
canonical state.

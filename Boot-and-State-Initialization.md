# Boot, Scenario, and State Initialization

This flow documents how the active scenario and authored modules become the
canonical runtime state. See [[Scenario-Flavour-and-Module-Loading]] for how
optional flavour modules are selected and mounted.

```mermaid
flowchart TD
    Project[Godot project startup] --> Rules[business_rules.cfg]
    Rules --> Manifest[ScenarioManifestManager]
    Manifest --> Scenario[society manifest and modules]
    Scenario --> Taxonomy[TaxonomyHarvester]
    Scenario --> Catalog[CommodityManager]
    Scenario --> Calendar[CalendarHelper]
    Scenario --> Config[Game configuration]
    Taxonomy --> DB[DBManager]
    Calendar --> DB
    Config --> State[GameState]
    Catalog --> State
    DB --> State
```

`ScenarioManifestManager` is the authoritative module resolver. Consumers
should load registered modules through it instead of reading scenario files
directly. `TaxonomyHarvester` and `DBManager` turn authored labels and metadata
into runtime services; `GameState` owns the in-memory canonical state.

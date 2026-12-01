# Boot, Scenario, and State Initialization

This flow documents how the active scenario and authored modules become the
canonical runtime state. See [[Scenario-Flavour-and-Module-Loading]] for how
optional flavour modules are selected and mounted.

```mermaid
flowchart TD
    Project[Godot project startup] --> Rules[business_rules.cfg]
    Selection[New-game selection or saved active_flavours] --> Flavours[set_active_flavours]
    Rules --> Base[base society manifest]
    Rules --> Manifest[ScenarioManifestManager: effective manifest]
    Base --> Manifest
    Flavours --> FlavourFiles[ordered flavour_manifest.json files]
    FlavourFiles --> Manifest
    Manifest --> Scenario[effective society modules]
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
canonical state. New-city selection and save loading set the active flavour
chain before manifest-dependent setup; the base manifest is then transformed
by ordered flavour overrides, replacements, and overlays. Some consumers still
read `core/business_rules.cfg` directly rather than using the manager's merged
configuration accessor; see [[Scenario-Flavour-and-Module-Loading]].

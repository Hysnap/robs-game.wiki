# Architecture

## Runtime relationship diagram

This is the current production path, based on the controller, system, scene,
and data-module entry points. `OperationsController` is the bridge from the
city UI's staged queue to the simulation and feedback inbox.

For the expanded generation, society, directive, ambient, perception, and
persistence diagrams, see [[Process-Flows]].

```mermaid
flowchart TD
    Map[MapMenu] --> Loader[CityGeneratorLoader]
    Loader --> Gen[CityGenerationController]
    Gen --> Crafter[CustomCityCrafter]
    Gen --> GS[GameState]
    Gen --> Society[SocialNetworkGenerator]
    Gen --> Save[SaveManager]
    Society --> DB[DBManager / SQLite]
    Save --> DB
    Save --> Slot[user://saves/<slot>]

    City[CityView] --> ViewHost[ViewHost]
    City --> GS
    City --> Ops[OperationsController]
    ViewHost --> Generated[Generated UI views]
    ViewHost --> Roster[Generated roster docket]
    ViewHost --> Pad[StickyOrderPad]
    ViewHost --> Inbox[DesktopSlipStack]
    Ops --> Commands[Disk-scanned UI command handlers]
    Ops --> Sim[SimController]
    Ops --> Inbox
    Ops --> ViewHost

    Sim --> Verbs[VerbRouter]
    Verbs --> Pipeline[ActionPipelineRunner]
    Pipeline --> Primitives[ActionPrimitives]
    Verbs --> Alias[data_modules/*/verb_mappings.json]
    Pipeline --> Catalog[CommodityManager registries]
    Pipeline --> Result[EngineResult / Dictionary]
    Sim --> Impact[ImpactRouter]
    Impact --> Universal[UniversalMetricSink]
    Universal --> Profiles[data_modules/*/impacts/*/profile.json]
    Universal --> GS
    Impact --> Ambient[Ambient heartbeat]
    Ambient --> GS

    GS --> Queries[SocietyQueries]
    Queries --> DB
    GS --> Filter[DistrictPerceptionFilter]
    Filter --> Fow[data_modules/core/spatial/districts/fog_of_war_rules.json]
    Filter --> MetricProfiles[Impact profiles with perception rules]
    Filter --> ViewHost
    Workbench[Dev Workbench] --> Authoring[DevAuthoringController]
    Authoring --> Validator[DevAuthoringValidator]
    Authoring --> Writer[DevAuthoringWriter]
    Writer --> DataModules[data_modules/]
    Intel[IntelManager] --> Impact
    Intel --> Knowledge[knowledge_pools]
    Crew --> Intel
    Crew --> CrewQueries[SocietyQueries]
    CrewQueries --> DB
    Family[FamilyTreeWeaver] --> Radius[SpatialRadiusIndex]
    Radius --> Rules

    Manifest[ScenarioManifestManager] --> Rules[data_modules/core/business_rules.cfg]
    Manifest --> Scenario[data_modules/core/spatial/society/society_manifest_na_1970_2000.json]
    Manifest --> Era[optional era manifest]
    Manifest --> Flavour[optional flavour manifest]
    Era --> Scenario
    Flavour --> Era
    Manifest --> GS
    Manifest --> Gen
```

The roster path is schema-driven: `roster_docket.json` is compiled into the
active shell's generated view variant, `ViewHost` registers it for the
`ROSTER` domain, and the roster command prepares staff records from
`GameState.world_state` into the `crew_members` payload. Operative selection
returns to `ViewHost` as an `OPERATIVE_DETAIL` command.

## Runtime layers

```text
scene/view
  -> controller
  -> model/system
  -> canonical state or persistence
  -> prepared view payload
```

`GameState` owns live state and assembles district projections. `DBManager`
owns SQLite persistence. `SocietyQueries` reads authoritative society
records; `DistrictPerceptionFilter` applies the player-knowledge policy before
the projection reaches a view. `systems/impacts/` applies metric changes
through universal profile-driven sinks.

## City generation and save flow

```mermaid
sequenceDiagram
    participant Map as MapMenu
    participant Loader as CityGeneratorLoader
    participant Gen as CityGenerationController
    participant State as GameState
    participant Society as SocialNetworkGenerator
    participant DB as DBManager / SQLite
    participant Save as SaveManager

    Map->>Loader: pending_city_settings
    Loader->>Gen: run_pipeline(seed, slot, settings)
    Gen->>Save: prepare_new_slot(slot)
    Gen->>Gen: generate_city_async(seed)
    Gen->>State: initialize_fresh_state()
    Gen->>State: ingest spatial generation
    Gen->>Society: generate_city_society()
    Society->>DB: create and populate society.db
    Gen->>State: set_home_district()
    Gen->>Save: save_game(slot, city_crafter)
    Save-->>Loader: success/failure
    Loader->>Loader: change_scene(node_3d.tscn)
```

`SaveManager` stores `game_state.json`, `meta.json`, `city_layout.json`, and
the slot's `society.db` under `user://saves/<slot>`. Loading restores the
state/layout and mounts the slot database. `MapMenu` writes the submitted city
settings under `user://cities/` and to `last_generated.json`; the current menu
does not provide a preset-loading control. The city-name input is saved in
those settings but is not currently copied into world metadata, so save-list
display names come from world metadata or fall back to the slot ID. See
[[Creating-a-New-Environment-City]] for the player workflow.

The city view loads the active `sky_environment` module through
`SkyEnvironmentController`. The module supplies location, horizon pull,
night-floor, and named lighting phases for the procedural sky, ambient
environment, and directional sun/moon light. `uk_1870_1914` and
`uk_1970_2000` replace this module with era-specific profiles.

Each completed `SimController.process_turn_cycle()` advances the canonical
simulation day, updates the in-memory metadata, synchronizes
`world_metadata.current_sim_day` in SQLite, and writes a turn snapshot for the
active slot. The lifecycle contract therefore covers state JSON, mounted
SQLite contracts, and temporal metadata together rather than treating a save
as a JSON-only operation.

## Current city-generation performance path

The active `[city_generation] pipeline_mode` is
`REWORKED_DEFERRED_INDEX`. `SocialNetworkGenerator` executes the configured
`stage_order`:

1. districts and civic entities;
2. residential premises and households;
3. household/resident index wave;
4. commercial and industrial premises/job slots;
5. establishment/slot index wave;
6. role and housing allocation;
7. social/Dunbar graph construction;
8. remaining index wave.

`DBManager` defers secondary SQLite indexes while bulk records are inserted,
then applies the named index waves. Districts, SQL statements, and household
hydration are flushed in configured batches. `PremisesWorkplaceBuilder` retains
`run()` as a convenience entry point that delegates to the phased builders.
`SocialNetworkGenerator` also retains a separate `LEGACY_ORDER` orchestration;
it uses a fixed sequence and does not execute the configured `stage_order` or
the explicit index waves. See [[Society-Generation-Flow]] for both paths.

## Directive and feedback flow

```mermaid
sequenceDiagram
    participant User as Planner / composer
    participant Host as ViewHost
    participant City as CityView
    participant Ops as OperationsController
    participant Sim as SimController
    participant Router as VerbRouter
    participant Pipeline as ActionPipelineRunner
    participant Primitives as ActionPrimitives
    participant Impact as ImpactRouter
    participant Sink as UniversalMetricSink
    participant Inbox as DesktopSlipStack

    User->>Host: directive_committed
    Host->>City: staged directive queue
    City->>Ops: execute_staged_cycle(queue, host)
    Ops->>Sim: process_turn_cycle()
    Sim->>Router: dispatch(world_state, directive)
    Router->>Pipeline: run_action_pipeline(world_state, directive)
    Pipeline->>Primitives: execute registered steps
    Primitives-->>Pipeline: EngineResult / Dictionary
    Sim->>Impact: dispatch_delta(metric, target, delta)
    Impact->>Sink: apply_delta()
    Sink-->>Sim: mutate canonical state
    Sim-->>Ops: cycle report
    Ops->>Inbox: push_cards(feedback)
    Ops->>Host: update_active_view_data()
```

`OperationsController` also handles idle cycles, diary memos, card filing, and
active-docket refresh. A failed directive can halt later staged directives
when `turn_execution.strict_fifo_halt_on_failure` is enabled.

## Organization and management surface

The navigation bar includes a `MANAGEMENT` route emitted by
`cmd_open_management.gd`. The route opens
`data_modules/core/ui_schemas/views/org_management_docket.json`, compiled to
`generated/ui/core/gen_org_management_docket.gd`. The generated view exposes
organization nodes, active four-axis mandates, dyadic collisions, and manager
memos.

The management UI is driven by disk-scanned command handlers:

* `open_management` builds a perception-independent management summary from
  `world_state["organizations"]`, `world_state["org_mandates"]`, and resident
  records.
* `create_org_mandate` delegates to `OrgMandateManager.create_mandate()`.
* `grant_mandate_assistance` opens a bounded assistance window.
* `revoke_org_mandate` deactivates and persists the mandate.

`OrgMandateManager` mirrors active records to the SQLite `org_mandates` table
when the database is mounted. `ManagerAIResolver` consumes
`data_modules/core/economy/manager_adaptation_rules.json` to evaluate
standardization, span of control, reporting, and dyadic collisions. These
mechanics are tested by `test_ui_pipeline_management.gd` and
`test_mandates_and_manager_ai.gd`.

The staged queue is owned by the action planner. The current commit command
passes the entire staged queue to `OperationsController`, regardless of each
directive's selection flag, and the controller clears the queue after the
cycle. `ActionQueuePresenter.consume_selected_directives()` can preserve
unchecked drafts, but the active commit path does not call it; selection is
therefore not currently an execution filter. `SimController` executes the
passed array in order, routes actor-scoped deltas to the directive author,
routes environmental deltas to the target node, and returns event/memo data
for the feedback pipeline. If strict FIFO halting is enabled, later
directives assigned to the failed agent become explicit `ACTION_ABORTED`
events; other agents continue.

The declarative verb definition and primitive pipeline do not own global
metric state. `VerbRouter` resolves JSON definitions and aliases;
profile-driven sinks own metric mutation and ambient behavior.

UI commands are discovered from `systems/ui_commands/cmd_*.gd` and dispatched
by normalized action code. Each handler receives the `ViewHost` plus explicit
context references; handlers perform navigation, projection, modal, or
feedback actions without embedding those concerns in generated views.

## Shell and feedback configuration

`ShellRegistry` discovers shell manifests under `scenes/ui/shells/` and
resolves the shell selected by the scenario manifest. The selected shell
provides its spread scene, generated-view variant, inbox manifest, and order
composer manifest. `StationeryRegistry` loads the selected inbox manifest and
its allowed stationery definitions; `FeedbackTranslator` converts simulation
events into normalized cards. `OperationsController` persists those cards as
pending `org_records` and diary memos as filed records before sending cards to
`DesktopSlipStack`. The city bootstrap reloads pending cards for the crew
organization after mounting the inbox. `StationeryRenderer` builds the card
presentation from the selected definition and palette, keeping visual
stationery in authored data rather than the feedback scene.

The Dev Workbench is an editor-facing authoring path only. It validates against
registered catalogs and writes WIP or live source data; it does not replace
runtime loaders or permit drafts into the live composer. `IntelManager`
maintains compartmentalized observer-to-target scores and exposure thresholds;
`DistrictPerceptionFilter` remains the mandatory final boundary before views.

During generation, `CrewScoutBootstrapper` hydrates the active crew, records
the crew organization and headquarters establishment in `world_state["operations"]`,
and seeds each operative's personal knowledge. It then shares known targets
upward into the crew organization using the disclosure tiers in
`intel_exposure_rules.json`; public landmarks and headquarters-radius
commercial venues are seeded directly into the organization pool.

`FamilyTreeWeaver` uses `SpatialRadiusIndex` to restrict extended-family
matching to the configured kinship radius in `business_rules.cfg`. The index
is an in-memory generation aid; SQLite relationship rows remain authoritative.

`RouteRoundSeeder` is part of citizen hydration post-processing. It reads the
manifest-registered `route_rounds` module and seeds contract-backed depot
rounds, depot-catchment secondary rounds, and un-premised operators into
`service_routes`. Pool-round configuration can also seed concessionaire
organization memberships. It does not execute delivery or collection actions;
it creates schedules consumed by later runtime work.

## Catalog and scenario loading

`GameState.initialize_fresh_state()` loads the core commodity and recipe
registries through `CommodityManager`. `ScenarioManifestManager` reads the
manifest selected by `business_rules.cfg`, validates registered paths, parses
JSON (and the city configuration resource), and caches modules.
At runtime, catalog loaders and society builders consume registered modules;
`DBManager` loads authored `db_labels` dictionaries and stores generated
society data in the active save slot database. `TaxonomyHarvester` is used by
the offline label-synchronization tool, not by runtime database initialization.

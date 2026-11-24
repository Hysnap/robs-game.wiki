# Core Process Flows

This page documents the runtime paths that connect the system services listed in
[[Systems-Reference]]. The diagrams describe ownership and hand-off points;
they do not replace the per-file contracts in that reference.

## Boot, scenario, and state initialization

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
directly. `TaxonomyHarvester` and `DBManager` turn authored labels and
metadata into runtime services; `GameState` owns the in-memory canonical state.

## Complete city-generation pipeline

```mermaid
sequenceDiagram
    participant Map as MapMenu
    participant Loader as CityGeneratorLoader
    participant Gen as CityGenerationController
    participant Save as SaveManager
    participant Crafter as CustomCityCrafter
    participant State as GameState
    participant Adapter as CitySpatialAdapter
    participant Society as SocialNetworkGenerator
    participant DB as DBManager / SQLite
    participant Crew as CrewScoutBootstrapper

    Map->>Save: write city settings under user://cities/
    Map->>Loader: pending_city_settings
    Loader->>Gen: run_pipeline(seed, next slot, settings)
    Gen->>Save: prepare_new_slot(slot)
    Gen->>Crafter: generate_city_async(seed)
    Gen->>Crafter: apply settings matching CityConfiguration properties
    Crafter-->>Gen: generated streets and wards
    Gen->>State: initialize_fresh_state()
    Gen->>Adapter: ingest_citycrafter_generation()
    Adapter-->>State: canonical districts and spatial metadata
    Gen->>Society: generate_city_society()
    Society->>DB: schema, labels, premises, people, contracts, ties
    Society-->>Gen: society generation complete
    Gen->>Adapter: resolve_verified_home_district()
    Adapter-->>State: home district
    Gen->>Crew: scout_and_bind_starting_crew()
    Crew->>Queries: resolve crew contacts and establishment anchors
    Crew->>Intel: seed personal knowledge and share to crew organization
    Intel->>State: persist knowledge_pools and crew affiliations
    Crew->>DB: bind operative contracts
    Gen->>Save: save_game(slot, city layout)
    Save-->>Loader: completed or failed
    Loader->>Loader: open city view on success
```

Progress callbacks are emitted by `CityGenerationController`; society
generation supplies nested progress for its population stages. The temporary
city-crafter node is attached to the scene tree only while asynchronous
generation requires it and is removed before completion.

The map-menu settings and the generated save are separate: settings are
written before generation starts, while the loader chooses the next available
save slot. See [[Creating-a-New-Environment-City]] for the current controls,
validation, and save-name limitation.

## Society-generation passes

```mermaid
flowchart LR
    Input[World state + scenario modules + seed] --> Borough[BoroughClusterer]
    Borough --> Planner[ParcelCivicPlanner]
    Planner --> Premises[PremisesWorkplaceBuilder]
    Premises --> DB1[(SQLite society.db)]
    Premises --> Hydrator[CitizenDemographicsHydrator]
    Hydrator --> DB2[(Residents, households, contracts)]
    Hydrator --> Dunbar[DunbarGraphWeaver]
    Dunbar --> DB3[(Relationships)]
    DB3 --> Crew[ CrewScoutBootstrapper ]
    Crew --> Queries[SocietyQueries]
```

The generated records are authoritative in SQLite. In-memory slot, household,
and district dictionaries are intermediate generation inputs and are not a
replacement for the persisted tables.

### District and workplace detail

```mermaid
flowchart TD
    Archetypes[District archetypes] --> Metrics[precalculate_district_metrics]
    Metrics --> Percent[res_com_ind_perc and unit ranges]
    Percent --> Alloc[per-building allocation]
    Alloc --> Civic[run_civic_cadence_pass]
    Civic --> Workplace[PremisesWorkplaceBuilder]
    Classes[Building classes] --> Workplace
    Jobs[job_definitions] --> Workplace
    Workplace --> Slots[workplace_job_slots]
    Slots --> Hydrate[CitizenDemographicsHydrator]
    Hydrate --> Contracts[livelihood_contracts]
    Hydrate --> Routes[RouteRoundSeeder]
    Routes --> ServiceRoutes[(service_routes)]
```

`ParcelCivicPlanner` applies authored residential/commercial/industrial values
as independent per-building probabilities when creating unit allocations.
`PremisesWorkplaceBuilder` then expands authored staffing rosters into job
slots; `CitizenDemographicsHydrator` assigns residents and contracts.

`FamilyTreeWeaver` applies the configured `[spatial_influence]`
`kinship_clan_radius_m` through `SpatialRadiusIndex` when matching extended
family members. This keeps surname/ethnicity matching spatially bounded while
writing the resulting relationship edges to SQLite.

### Deferred-index and batch boundaries

The default reworked pipeline deliberately places secondary-index work between
bulk generation stages. `district_batch_size`, `sql_flush_batch_size`, and
`household_flush_batch_size` control transaction/queue boundaries; they do not
change authored population rules. `INDEX_WAVE_HOUSEHOLDS_RESIDENTS`,
`INDEX_WAVE_ESTABS_SLOTS`, and `INDEX_WAVE_REMAINING` are explicit
`DBManager.apply_index_wave()` calls. A missing or unknown stage is a
configuration error, not a request to silently use the legacy order.

### Service-route round seeding

After residents and livelihood contracts exist, `RouteRoundSeeder` identifies
roundsmen, insurance collectors, rent collectors, and eligible depot
establishments. The manifest's `route_rounds.json` defines delivery/collection
windows, fixed versus rotating patches, districts per worker, seasonal
multipliers, absence coverage, and anti-collision penalties. The seeder writes
`service_routes` rows keyed by worker, service, district, and day; it skips
when no eligible workers or residential districts exist. This is schedule
seeding only and is separate from turn-time route execution.

## Directive execution and impacts

```mermaid
sequenceDiagram
    participant View as ViewHost / CityView
    participant Ops as OperationsController
    participant Sim as SimController
    participant Registry as TargetDomainRegistry
    participant Resolver as Pluggable target resolver
    participant Router as VerbRouter
    participant Pipeline as ActionPipelineRunner
    participant Primitive as ActionPrimitives
    participant Result as EngineResult
    participant Impact as ImpactRouter
    participant Sink as UniversalMetricSink
    participant State as GameState

    View->>Ops: execute_staged_cycle(queue)
    Ops->>Sim: process_turn_cycle()
    Sim->>Registry: resolve targets and scopes
    Registry->>Resolver: resolve category candidates
    Sim->>Router: dispatch directive
    Router->>Pipeline: run action pipeline
    Pipeline->>Primitive: execute registered steps
    Primitive-->>Result: success/failure and deltas
    Sim->>Impact: dispatch_delta()
    Impact->>Sink: apply_delta()
    Sink->>State: mutate canonical metric
    Sim-->>Ops: cycle report and feedback payload
    Ops-->>View: refreshed views and filed slips
```

`ConditionEvaluator` is used during target/directive validation and gate
evaluation. `DocketManager` handles scheduled staff work separately from the
staged directive queue. `EngineResult` is the normalized action result passed
through the feedback pipeline.

`TargetDomainRegistry` scans verb `target_scope.json` files and mounts
resolvers from `systems/target_resolvers/`. Resolver scripts return normalized
candidate dictionaries for catalog, obligation, obligation-type, and static
domains; they do not execute actions or mutate simulation state.

### Weekly economy rollover

```mermaid
flowchart TD
    Week[Calendar week boundary] --> Economy[MacroEconomyProcessor]
    Economy --> Fiscal[FiscalCalculator active historical regime]
    Fiscal --> District[District cohort wages, benefits, housing, and spending]
    Fiscal --> Residents[Active resident payroll or benefits]
    Residents --> Pocket[Pocket CASH]
    Residents --> Household[HOUSEHOLD cache CASH]
    Residents --> Bank[Demand-deposit obligation]
    Economy --> Tags[Behavioural-tag detail actors]
    Tags --> Drains[Pocket, household, or bank drains]
    Tags --> Debt[Optional shortfall obligation]
    District --> Report[Economy rollover report]
    Drains --> Report
```

When `SimController` crosses a week boundary, it distinguishes active districts
from the remaining coarse cohort districts and passes both sets to
`MacroEconomyProcessor.process_cycle()`. The processor resolves the correct
historical fiscal regime, calculates payroll and statutory benefits, splits
household disposable income according to socioeconomic profiles, and evaluates
behavioural-tag actors across the city.

Active residents receive a dual-layer cash update: pocket cash on the resident
and household cash in `world_state["caches"]`. Banked residents also add a
change to their formal demand-deposit obligation. A tag with economic effects
can draw from each custody layer according to its severity and authored ratios.
If an authored profile creates debt on a shortfall, the processor may add a
weekly recurring informal obligation to the resident/household.

## Organization mandates and management UI

```mermaid
sequenceDiagram
    participant Nav as Navigation bar
    participant Host as ViewHost
    participant City as CityView
    participant Ops as OperationsController
    participant Open as cmd_open_management
    participant CreateCMD as cmd_create_org_mandate
    participant Assist as cmd_grant_mandate_assistance
    participant Revoke as cmd_revoke_org_mandate
    participant Mandates as OrgMandateManager
    participant AI as ManagerAIResolver
    participant Cohort as MandateCohortCatalog
    participant State as GameState.world_state
    participant DB as SQLite org_mandates
    participant Docket as Org management generated view

    Nav->>Host: action_clicked("NAV_ROUTE", MANAGEMENT)
    Host->>City: UIActionCommand(ROUTE_REQUEST)
    City->>Ops: dispatch_ui_command(command, view_host, context_refs)
    Ops->>Open: execute(payload, view_host, context_refs)
    Open->>Host: switch_to_domain("MANAGEMENT")
    Open->>State: read organizations, mandates, residents
    Open->>AI: evaluate dyadic collisions
    Open->>Cohort: build allocator catalog and mandate review
    Open->>Docket: bind prepared management payload

    Docket->>Host: action_clicked(action_code, payload)
    Host->>City: UIActionCommand(ACTION_CLICKED)
    City->>Ops: dispatch_ui_command(command, view_host, context_refs)
    Ops->>CreateCMD: execute(create_org_mandate payload)
    CreateCMD->>Mandates: create_mandate(world_state, spec)
    Mandates->>State: mirror mandate record
    Mandates->>DB: insert active mandate
    CreateCMD->>Open: refresh with keep_domain=true

    Ops->>Assist: execute(grant_mandate_assistance payload)
    Assist->>Mandates: grant_assistance_window(world_state, id, expiry)
    Mandates->>State: update assistance expiry
    Mandates->>DB: update active mandate
    Assist->>Open: refresh with keep_domain=true

    Ops->>Revoke: execute(revoke_org_mandate payload)
    Revoke->>Mandates: revoke_mandate(world_state, id, current_day)
    Mandates->>State: deactivate mandate
    Mandates->>DB: update active mandate
    Revoke->>Open: refresh with keep_domain=true
```

A mandate has a four-axis scope filter: `spatial`, `premises`, `commodities`,
and `verbs`. `*` is the wildcard for an axis. Planning horizons are `DAY`,
`WEEK`, `MONTH`, or `QUARTER`. The management view is a presentation projection:
it does not decide intervention authorization or mutate mandate state.
`OrgMandateManager` owns mandate normalization, persistence, assistance
windows, revocation, and remittance behavior. `ManagerAIResolver` owns
managerial policy decisions based on the adaptation-rules catalog.

### Operative planning and return-to-base

```mermaid
sequenceDiagram
    participant Planner as Generated action planner
    participant Queue as ActionQueuePresenter
    participant Cmd as UI command handlers
    participant State as GameState.world_state
    participant Ops as OperationsController
    participant Sim as SimController
    participant Route as SpatialRoutePlanner

    Planner->>Cmd: cycle_planner_operative
    Cmd->>Queue: set_active_operative_filter(operative_id)
    Queue-->>Planner: filtered staged queue and active operative display
    Planner->>Cmd: toggle_return_to_base
    Cmd->>State: mutate residents[operative].auto_return_to_base
    Planner->>Ops: execute_staged_cycle(selected directives)
    Ops->>Sim: process_turn_cycle()
    Sim->>Sim: execute selected directives in order
    Sim->>Route: plan automatic return for enabled operatives
    Route-->>Sim: route plan or explicit travel failure
    Sim->>State: advance the canonical day and persist snapshot
```

The planner filter is a presentation filter over the shared staged queue:
reordering and selection changes apply to the active operative's visible
sequence, while consuming selected directives removes selected entries for all
operatives and preserves unselected drafts. Cycling advances through sorted
active crew IDs and then returns to the all-operatives view. Return-to-base can
only be toggled for a selected operative; the setting is stored on that
operative's canonical resident record.

At the end of every turn cycle, after staged directives (including failures and
strict-FIFO halts) and before the daily ledger tick, each crew resident with
`auto_return_to_base` enabled is routed to `base_district_id`, falling back to
the enterprise home district. A return is skipped when the operative is
already at base or no base is configured. Automatic returns are recorded as
ordinary travel resolution events and do not bypass route validation.

### Standing-order hydration and queue conflict

```mermaid
flowchart TD
    Save[SaveStandingOrder UI command] --> SQL[(SQLite standing_orders)]
    Save --> Flag[world_state standing-order resident flag]
    Turn[SimController day queue] --> Load[StandingOrderProcessor hydrate_for_day]
    SQL --> Load
    Load --> Pause[Exact-day pause check]
    Pause --> Due[Cadence and validity checks]
    Due --> Steps[Parse steps_json and clone directives]
    Steps --> Plan[Planning-fat and OCEAN/cognitive resolver]
    Adhoc[Staged ad-hoc directives] --> Plan
    Plan --> Queue[Combined or conflict-resolved queue]
    Queue --> Execute[execute_directive]
    Rollover[Multi-day horizon rollover] --> Load
```

Cadence rules are `DAILY`, `WEEKDAYS`, `SPECIFIC_DAYS`, and
`ON_STOCK_BELOW_THRESHOLD`. A due order contributes one task per step, stamped
with its standing-order identity. When a resident's ad-hoc and standing hours
fit the shift limit, both run together. If they do not fit, the resolver can
manage both, escalate to a boss, favor routine, or prioritize the new ad-hoc
order and drop standing tasks depending on OCEAN traits, IQ/agility, and
behavioral tags. `PAUSE_STANDING_ORDERS` stamps one exact simulation day only.

### Mandate and managerial AI cycle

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

### Transit and transport route planning

```mermaid
sequenceDiagram
    participant City as CitySpatialAdapter
    participant Planner as SpatialRoutePlanner
    participant Modes as transport_modes.json
    participant State as GameState.world_state
    participant Catalog as CommodityManager
    participant Primitive as ActionPrimitives
    participant Impact as ImpactRouter

    City->>Planner: deploy_transit_stops(world_state)
    Planner->>Modes: load road, mode, and stop-placement rules
    Planner->>State: store transit_stops
    State->>Catalog: load transport_profile.json leaves
    Primitive->>Planner: plan_route(origin, destination, options)
    Planner->>State: build district/road graph
    Planner->>Planner: select service and run policy-weighted A*
    Planner->>Planner: calculate access, wait, fare, time, and fatigue
    Planner-->>Primitive: route_plan
    Primitive->>State: move actor and retain route_plan in directive context
    Primitive->>Impact: dispatch travel-route impact
```

`GameState.initialize_fresh_state()` reads the three catalog roots from
`business_rules.cfg` and loads transport leaves separately from commodities and
recipes. `CitySpatialAdapter` deploys stops after ingesting districts; stop
placement is deterministic and is driven by each mode's strategy, eligible
road classes, minimum spacing, and district-density multiplier.

`MOVE_ACTOR` rejects an invalid destination or an unreachable route before
changing the resident's district. `AUTO` tries the configured fallback
hierarchy (`SERVICE_BLACK_CAB`, `SERVICE_MINI_CAB`, `SERVICE_BUS_TRANSIT`,
`SERVICE_WALK`), skipping services outside the calendar era, unavailable
required items, or unaffordable fares. An explicit service is validated
strictly and does not silently fall back.

The planner builds a graph from district anchors, junctions, road edges, and
access links. `SHORTEST`, `FASTEST`, `LEAST_POPULATED`, and `LEAST_POLICED`
change the A* edge cost; waypoint routing splits the journey into ordered
segments. Walk/bike-style modes use a direct graph journey. Stop-based modes
use origin access, service travel, and destination access legs. The returned
plan contains per-leg and total distance, duration, operational time, fare,
fatigue, crowd exposure, and police exposure.

Travel impact files under each service's `travel/` directory are evaluated
against distance units. Waiting time contributes operational time, while fare
and fatigue are applied through the route-plan impact contract. The route plan
is retained in directive context so feedback and later impact processing can
use the same computed journey.

### Obligation and settlement lifecycle

```mermaid
sequenceDiagram
    participant Directive as Directive
    participant Sim as SimController
    participant Verb as VerbRouter / JSON verb
    participant Ledger as ObligationLedger
    participant DB as SQLite obligations
    participant Clock as CalendarHelper

    Directive->>Sim: execute_directive()
    Sim->>Verb: dispatch CREATE/COLLECT/SETTLE_OBLIGATION
    Verb-->>Sim: transfer result
    Sim->>Ledger: process_verb_impact()
    Ledger->>DB: create or adjust obligation
    Ledger->>Clock: validate rail and working-day clearance
    Ledger-->>Sim: immediate or pending settlement outcome
    Sim->>Ledger: process_daily_tick(next_sim_day)
    Ledger->>DB: deliver mail, clear floats, accrue, flag overdue
```

`CREATE_OBLIGATION` and `COLLECT_OBLIGATION` require a co-located target and
transfer `CASH` through the declarative verb pipeline. `SETTLE_OBLIGATION`
transfers the requested item and delegates financial timing to the ledger.
Physical cash can settle immediately; clearing rails create a
`PENDING_CLEARANCE` record until `process_daily_tick()` matures it. Rail
availability is era-windowed by the active scenario, and banking/postal
working days come from the same civic calendar.

### Diary calendar flow

```mermaid
sequenceDiagram
    participant View as Generated Diary / CalendarNavigator
    participant Host as ViewHost
    participant Cmd as cmd_diary_select_date
    participant Agenda as DiaryAgendaBuilder
    participant Ledger as ObligationLedger
    participant Queries as SocietyQueries
    participant DB as SQLite

    View->>Host: diary_select_date(sim_day or month_offset)
    Host->>Cmd: dispatch UIActionCommand
    Cmd->>Agenda: build_calendar_payload(world_state, current_day, payload)
    Agenda->>Ledger: read calendar events
    Agenda->>Queries: read crew-linked obligations
    Ledger->>DB: query event window
    Queries->>DB: query linked and standalone obligations
    Agenda-->>Host: perception-scoped month and selected-day payload
    Host-->>View: bind_calendar(payload)
```

`CalendarHelper` owns date, holiday, and working-day rules. `DiaryAgendaBuilder`
owns the prepared payload; `CalendarNavigator` only renders it and emits intent.
Private events are omitted unless linked to the active crew, and event
attendance re-enters the standard order-composer path.

## Ambient simulation and perception

```mermaid
flowchart LR
    Tick[SimController turn/tick] --> Ambient[ImpactRouter.dispatch_ambient_tick]
    Ambient --> Sink[UniversalMetricSink.process_ambient]
    Ambient --> Decay[AmbientDecayProcessor]
    Sink --> State[GameState canonical truth]
    Decay --> State
    State --> Queries[SocietyQueries / state queries]
    State --> Filter[DistrictPerceptionFilter]
    Rules[fog_of_war_rules.json] --> Filter
    Profiles[metric profile perception rules] --> Filter
    Filter --> Projection[player-facing district projection]
```

The perception layer must be applied before raw district truth reaches a player
view. It can delay, fuzz, redact, or channel metrics according to authored
rules.

```mermaid
sequenceDiagram
    participant Action as Observation/action
    participant Intel as IntelManager
    participant Router as ImpactRouter
    participant Sink as UniversalMetricSink
    participant State as knowledge_pools
    participant Filter as DistrictPerceptionFilter
    participant View as Prepared view payload

    Action->>Intel: apply_effort_impulse(observer, target, context)
    Intel->>Intel: distance/access/org-size saturation
    Intel->>Router: dispatch_delta(INTEL_SCORE)
    Router->>Sink: apply knowledge delta
    Sink->>State: store compartmentalized score
    Intel-->>Filter: effective score and exposed fields
    Filter-->>View: masked/projected record
```

Starting-crew knowledge is initialized before the first save. Each operative
receives home-district, personal-anchor, direct-contact, and local-venue
knowledge. `IntelManager.share_actor_intel_with_org()` expands configured
share scopes and applies the selected disclosure tier (share ratio and score
cap) before writing organization knowledge. Public civic landmarks,
city-centre venues, and commercial establishments within the configured HQ
radius are seeded directly for the crew organization.

## Persistence and audit flow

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

## Script-folder boundaries

| Folder | Boundary |
| --- | --- |
| `systems/` | Runtime domain services, state transitions, routing, persistence, and validation |
| `systems/society/` | City, district, premise, population, relationship, and crew generation |
| `systems/impacts/` | Direct and ambient metric mutation |
| `systems/multilayer_info_loop/` | Raw-to-player information filtering and fog-of-war perception |
| `systems/dev_authoring/` | Validated WIP/live source-data authoring |

For the complete current systems inventory and function contracts, see
[[Systems-Reference]].

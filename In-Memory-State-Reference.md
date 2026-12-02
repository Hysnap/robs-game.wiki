# In-Memory State & Data Dictionary Reference

This page is the runtime data dictionary for the canonical state owned by
`GameState`, the service caches used by `systems/`, and the normalized result
objects exchanged during a turn. It is derived from the current GDScript
implementations and the active scenario manifest.

The authoritative runtime object is `GameState.world_state`. SQLite is
authoritative for generated society records; `world_state` contains the
simulation state, projections, registries, and references needed by systems.
Save files persist `world_state` as `game_state.json`, while
`SaveManager` separately persists the city layout, metadata header, snapshots,
and the mounted slot database.

## Maintenance rules

Update this page in the same change when a key is added, removed, renamed, or
changes shape. The primary implementation sources are
`systems/game_state.gd`, `systems/sim_controller.gd`,
`systems/action_pipeline/action_pipeline_helpers.gd`,
`systems/condition_evaluator.gd`, `systems/db_manager.gd`, and
`systems/scenario_manifest_manager.gd`.

Use the following notation:

* `Dictionary<String, T>` means a dictionary whose keys are string IDs.
* `Array<T>` means an array of values with the stated shape.
* `Variant` means the implementation accepts more than one runtime type.
* A default shown with `??` is the fallback used by the reader, not
  necessarily a key initialized in every save.
* IDs are strings unless explicitly marked `int`.

## Ownership and persistence summary

| Container | Initialized by | Mutated by | Persisted by |
| --- | --- | --- | --- |
| `GameState.world_state` | `GameState.initialize_fresh_state()` from the active `startpoint`, core `business_rules.cfg`, and selected flavour chain | Generation adapters, actions, `ActionPipelineRunner`, `UniversalMetricSink`, docket/order systems, controllers, and UI selection helpers | `SaveManager.save_game()` and turn snapshots; `metadata.active_flavours` records the chain |
| Society records | `DBManager` schema plus society-generation systems | Society builders and SQL writers | Slot `society.db`; queried through `SocietyQueries` |
| Scenario module cache | `ScenarioManifestManager` | `load_module()` and `reset_cache()` | Not persisted; rebuilt from `res://` |
| SQLite connection and label cache | `DBManager.initialize_database()` | DB queries, loading `db_labels` dictionaries, `close_database()` | Database file is persisted; connection/cache are not |
| Impact sink registry | `ImpactRouter.autoload_sinks()` | `register_sink()` and `reset()` | Not persisted; rebuilt from impact profiles |
| District archetype cache | `CitySpatialAdapter.load_archetypes()` | `load_archetypes()` and process reset | Not persisted; rebuilt from the manifest |

## Society database ownership

`DBManager.initialize_database()` obtains schema directories from the active
scenario manifest: `db_schema` is required and `extra_schema_dir` is optional.
Every `.sql` file is collected recursively, sorted by numeric tier prefix, and
executed in a deterministic order. This means the database schema is source
configuration, not a copied monolith embedded in `DBManager`.

The society database owns:

* `world_metadata` and `system_labels`
* borough, district, organization, and establishment records
* households and residents
* OCEAN personality values on residents
* livelihood contracts and social relationships
* events, obligations, clearing settlements, and mail
* standing orders and organization mandates
* service-round schedules in `service_routes`, seeded from the active
  `route_rounds` module
* census and entity overview views

Runtime society truth must not be duplicated into `world_state` as a competing
authoritative copy. `world_state["districts"]`, `["residents"]`, and
`["establishments"]` may hold prepared/runtime projections or active-crew
convenience records, but generated society identity and census data remain in
SQLite and should be queried through `SocietyQueries` or the owning system.

`world_state["staff"]` and `world_state["counterparties"]` are initialized by
`GameState`. The staff roster supports roster/economy code, but canonical
action actors and resident-scoped metrics use `world_state["residents"]`;
there is no staff fallback in the action inventory helper or the resident
impact route. `counterparties` is not a canonical actor pool for those
operations. Active crew identity, contracts, households, and generated
resident records remain SQLite-owned and are hydrated into `residents` when
needed. New systems must not add another alias or copy of those records.

## Canonical `world_state` specification

The following is the baseline shape created by
`GameState.initialize_fresh_state()`. Scenario modules and runtime systems may
add keys, so readers must preserve unknown keys when saving and loading.

```gdscript
world_state: Dictionary = {
    "metadata": Dictionary,
    "operations": Dictionary,
    "debug_rules": Dictionary,
    "player_knowledge": Dictionary,
    "knowledge_pools": Dictionary,
    "staff": Dictionary,
    "inventory": Dictionary,
    "obligations": Variant, # cloned from startpoint.starting_obligations
    "commodity_registry": Dictionary,
    "recipe_registry": Dictionary,
    "transport_registry": Dictionary,
    "pending_orders": Dictionary,
    "districts": Dictionary,
    "counterparties": Dictionary,
    "selected_district_id": String,
}
```

The code block lists keys inserted by `GameState.initialize_fresh_state()`;
the state containers are `Dictionary` except `selected_district_id`, which is
a `String`, and `obligations`, whose type follows the active startpoint.
The current street-crew startpoint supplies a dictionary of starting balance
values, not an array of live obligation records. The remaining keys below are
created by the systems that own them and are not part of this baseline.

### Top-level containers

| Path | Type and schema | Lifecycle, access, and persistence |
| --- | --- | --- |
| `world_state["metadata"]` | `Dictionary`: `calendar_year: int`, `calendar_month: int` (scenario baseline), `current_sim_day: int` (canonical monotonic day), `current_week_tick: int`, `current_day_tick: int`, `current_day_of_week: int`, `active_seed: String`, `active_slot_id: String`, `time_horizon: String` (`"day"`, `"shift"`, or `"week"`). Unknown metadata keys are allowed. | Initialized from `startpoint.json` and `[starting_metadata]`; `GameState` overlays `business_rules.cfg`. `SimController` advances the day/week fields and `CityGenerationController` sets `active_seed`. `SaveManager` writes it to JSON and mirrors `current_sim_day` to SQLite `world_metadata`. |
| `world_state["operations"]` | `Dictionary`; commonly `fatigue: float`, `active_device: String`, `home_district_id: String`, `police_evidence_weight: float`, optional `crew_org_id: String`, `hq_establishment_id: int`, and `paused_standing_orders_day: Dictionary<resident_id, int current_sim_day>`. | Initialized from `starting_operations`; `GameState.set_home_district()` and `CrewScoutBootstrapper` write the home ID, while `CrewScoutBootstrapper` also records the active crew organization and headquarters establishment. `StandingOrderProcessor`/the `OPERATIONS_STAMP` sink manage single-day pause stamps. |
| `world_state["obligations"]` | `Variant` copied from `startpoint.starting_obligations`; for the current street-crew startpoint it is a `Dictionary<String, float>` of opening balance values. | Initialized by `GameState`; the live obligation ledger and settlements are owned by SQLite through `ObligationLedger`. Do not treat this startup field as a runtime obligation-record list. |
| `world_state["standing_orders"]` | `Dictionary<String, bool-or-record>` used for resident flags and optional fallback records. `standing_order_id`, assigned/issuer resident IDs, organization ID, title, cadence rule and parameters, JSON steps, estimated hours, priority, and active state are the record shape. | SQLite `standing_orders` is authoritative. `StandingOrderProcessor` reads it first, then hydrates due canonical directives. The UI save command stamps a resident flag as an in-memory fast indicator. `paused_standing_orders_day` under `operations` is a separate exact-day pause stamp. |
| `world_state["org_mandates"]` | `Dictionary<int, OrgMandateRecord>` containing mandate identity, issuing/target organizations, manager/reporting residents, title and mode, normalized 4-axis scope, planning horizon, lock day, heat ceiling, target metrics, linked obligations, assistance expiry, and active state. | Initialized by `OrgMandateManager`; mirrored to SQLite `org_mandates` when the table is open. `SimController` applies intervention guards and evaluates weekly/boundary cycles. |
| `world_state["organizations"]` | `Dictionary<String, OrganizationRuntimeRecord>` with organization identity plus runtime fields such as `autonomy_mode`, `police_heat`, and `loyalty` when used by mandate evaluation. | SQLite organization records remain authoritative for society identity; runtime mandate and subsidiary values may be held here for turn evaluation and persist with JSON state. |
| `world_state["debug_rules"]` | `Dictionary<String, Variant>`; active keys include `all_items_in_all_stores: bool`, `infinite_stock: bool`, `infinite_funds: bool`, and `crew_cognition: bool`. | Initialized from the scenario startpoint. `CommodityManager` reads stocking/debug flags. Debug behavior is explicit and should not be used as a production fallback. |
| `world_state["selected_district_id"]` | `String`; empty until a district is selected. | `GameState.set_selected_district()` updates this and the node-level `selected_district_id` pointer. `CityView`, `OperationsController`, and dossier routing read it. Persisted in JSON. |
| `world_state["commodity_registry"]` | `Dictionary<String, CommodityProfile>`; each profile is authored catalog data containing at least `display_name: String`, `base_cost: float`, `category: String`, and optional storage, decay, stocking, impact, and taxonomy dictionaries. | Loaded by `CommodityManager` during fresh-state initialization; `CatalogValidator` validates and may replace it with a filtered valid registry. Read by target resolution, pricing, venue availability, actions, and UI preparation. Persisted in save JSON and repaired on load when absent/empty. |
| `world_state["recipe_registry"]` | `Dictionary<String, RecipeProfile>`; recipe profile dictionaries contain authored IDs, inputs, outputs, costs, and optional impact metadata. | Loaded and validated like commodities. `CommodityManager`, `CatalogValidator`, actions, and composer systems read it. `SaveManager` persists and rehydrates it. |
| `world_state["transport_registry"]` | `Dictionary<String, TransportProfile>` keyed by service ID, loaded from `transport_profile.json` leaves under the configured transports root. Profiles contain `mode_id`, era bounds, allowed road classes, stop strategy, speed/headway settings, fare, capacity, and `travel` impact activations. | Loaded by `CommodityManager.load_hierarchical_transports()` during fresh-state initialization. `SpatialRoutePlanner` reads it to select services and calculate route legs. It is rebuilt from authored data and persisted with the state JSON when the world is saved. |
| `world_state["transit_stops"]` | `Dictionary<String, TransitStop>` keyed as `STOP:<mode>:<edge-or-node>`. A stop contains `stop_id`, `mode_id`, `strategy`, `position`, node/edge references, district/sector, and `active`. | Generated by `SpatialRoutePlanner.deploy_transit_stops()` after city spatial ingestion. It is lazily regenerated when a planner needs stops and is consumed by stop-based route planning. |
| `world_state["staff"]` | `Dictionary<String, StaffRecord>`; see the nested schema below. | Initialized from `starting_staff` by `GameState` and still read by roster/economy support code. It is not the canonical action-actor pool: action inventory helpers and resident-scoped impact routes do not fall back to it. Active crew are hydrated separately into `residents`. |
| `world_state["residents"]` | `Dictionary<int, ResidentRecord>` for SQLite-backed resident IDs. | Hydrated by `CrewScoutBootstrapper` and may be hydrated on demand by `ActionPipelineHelpers` for integer IDs. Action primitives, `SimController`, and intelligence queries use this pool; SQLite remains authoritative for generated society identity. |
| `world_state["resident_health_conditions"]` | `Dictionary<int, Array<Dictionary>>` keyed by resident primary key. | Hydrated according to the active `health_conditions` memory priority. `ACTIVE_KEY_ONLY` includes active/crew-linked records, `FINE_IN_MEMORY` includes all active records, and `SQLITE_BACKGROUND` leaves this dictionary empty. SQLite `resident_health_conditions` remains authoritative. |
| `world_state["establishments"]` | `Dictionary<int, EstablishmentRecord>` keyed by SQLite establishment primary key. | Hydrated alongside starting crew and may be hydrated on demand by `ActionPipelineHelpers`; used for establishment inventory/state access. SQLite remains authoritative for generated society records. |
| `world_state["caches"]` | `Dictionary` keyed by the cache identifier, with `CacheRecord` values. | Read by action-pipeline inventory helpers for physical inventory; owning economy/gameplay systems create and mutate cache records. |
| `world_state["counterparties"]` | `Dictionary`; initialized empty by `GameState`. | Not an actor pool for action primitives or resident-scoped impact routes. Action inventory helpers resolve residents, establishments, and caches. |
| `world_state["districts"]` | `Dictionary<String, DistrictRecord>`; see the nested schema below. | Created by `CitySpatialAdapter.ingest_citycrafter_generation()` and updated by impact sinks, civic/society builders, auditors, and `GameState.set_district()`. `GameState.get_district_view()` copies/enriches it before applying perception filtering. Persisted in JSON; SQLite contains the authoritative generated society census. |
| `world_state["pending_orders"]` | `Dictionary<String, OrderRecord>`; order IDs map to buyer/seller, item, quantity, price, location, and status fields. | Initialized empty; `OrderManager` creates and maintains orders. Composer, action systems, and market readers consume it. Persisted with state JSON. |
| `world_state["player_knowledge"]` | `PlayerKnowledge` below. | Initialized by `GameState`, enriched by spatial surveying and home-district resolution, and read by composer/perception systems. It represents player knowledge, not raw society truth; persisted with state JSON. |
| `world_state["knowledge_pools"]` | `Dictionary<ObserverScope, Dictionary<ObserverID, Dictionary<TargetScope:TargetID, {"score": float, "last_updated_day": int}>>>`. | Maintained by `IntelManager` and the knowledge impact sink. Scores are compartmentalized by observer and target, bounded to 0–100, and persisted with the state JSON. Starting-crew bootstrap seeds resident pools and disclosure-capped organization pools; perception services read them and views must not mutate them. |
| `world_state["standings"]` | Lazily created `Dictionary<ObserverScope, Dictionary<ObserverID, Dictionary<TargetScope:TargetID, Dictionary<String, float-or-int>>>>`; entries hold `reputation` and/or `standing` values plus `last_updated_day: int`. | Created/mutated by the `STANDINGS` routes for `REPUTATION` and `STANDING`; `IntelManager.get_cascading_value()` reads direct observer values, ordered affiliations, then the `GLOBAL:PUBLIC` baseline. |

### Nested record schemas

#### `ObligationRecord`

```gdscript
ObligationRecord = {
    "obligation_id": int,        # SQLite primary key
    "debtor_scope": String,      # RESIDENT, ESTABLISHMENT, or ORG
    "debtor_id": String,
    "creditor_scope": String,
    "creditor_id": String,
    "obligation_type": String,
    "balance": float,
    "principal": float,
    "interest_rate": float,
    "periodic_amount": float,
    "recurrence_days": int,
    "next_accrual_day": int,     # -1 when no accrual is scheduled
    "due_day": int,              # -1 when no due date is set
    "accepted_rails_json": String,
    "status": String,            # ACTIVE or SETTLED
    "created_day": int,
    "updated_day": int,
}
```

Pending clearing is stored separately in SQLite as a settlement record with
the obligation ID, scoped payer/payee, rail code, amount, initiated/presented
days, settlement day, and `PENDING_CLEARANCE`, `SETTLED`, or `DISHONOURED`
status. It is not a second canonical obligation container in `world_state`.

#### `StaffRecord`

```gdscript
StaffRecord = {
    "slot_id": String,
    "resident_id": int,                 # added by crew bootstrap
    "name": String,                     # may be absent before binding
    "role": String,
    "tier": String,
    "stress": float,
    "fatigue": float,
    "loyalty": float,
    "inventory": Dictionary<String, float>, # Physical stock including "CASH"; no pocket_cash
    "current_district_id": String,
    "is_crew": bool,
    "base_district_id": String,          # falls back to operations.home_district_id
    "auto_return_to_base": bool,
    "daily_operational_limit_hours": float,
    "shift_time_spent": float,
    "intoxication": float,
    "assigned_tasks": Array<Dictionary>,
}
```

Active crew records in `world_state["residents"]` use the same operational
fields; actor-scoped impact profiles read and write these resident records.
`base_district_id` identifies the operative's return destination;
when absent, turn execution uses `world_state["operations"]["home_district_id"]`.
`auto_return_to_base` defaults to disabled and is toggled by the action planner
for one selected operative at a time. At the end of a turn cycle,
`SimController` plans and executes a normal `TRAVEL` directive for each enabled
operative not already at base.

#### `DistrictRecord`

```gdscript
DistrictRecord = {
    "district_id": String,
    "display_name": String,
    "district_type": String,
    "spatial_anchor": Vector2,
    "grid_coords": Vector2i,
    "grid_size": Vector2i,
    "spatial_radius": float,
    "population": int,
    "building_capacity": int,
    "unemployment_rate": float,       # Percent points, e.g. 14.0 means 14%
    "avg_disposable_income": float,
    "zone_health_index": float,
    "actual_police_heat": float,      # Severity points, 0-100
    "consumer_desperation_index": float,
    "corruption_tolerance": float,    # Profile points, -100 to 100
    "local_reputation": float,
    "local_influence": float,
    "assigned_manager_id": String,
    "last_audited_tick": int,
    "building_ids": Array[String],
    "venues": Dictionary<String, VenueRecord>,
    # society/civic builders may add:
    "total_habitable_units": int,
    "initial_sector": String,
    "res_com_ind_perc": Dictionary,
    "establishments_summary": Array[Dictionary],
}
```

`VenueRecord` is authored/generated data and is intentionally open-ended. In
current readers it may contain `display_name`, `category`, `category_title`,
`establishment_id`, `venue_id`, `prices: Dictionary<String, float>`,
`stock: Dictionary<String, InventoryEntry>`, and staffing/location metadata.

#### `PlayerKnowledge`

```gdscript
PlayerKnowledge = {
    "home_district_id": String,
    "known_outlets": Array[String],
    "district_survey_ticks": Dictionary<String, int>,
    "transacted_prices": Dictionary<String, Dictionary<String, float>>,
    "reported_cash": float,        # Optional display total; otherwise cmd_open_finance sums HQ and crew-owned establishment cash
    "total_filed_expenses": float, # Optional display value; defaults to 0 and is not calculated from filed slips
}
```

`current_sim_day` is added to the separate `player_context` passed to
`DistrictPerceptionFilter`; it is not a `PlayerKnowledge` field.

#### Transport records and route plans

```gdscript
TransportProfile = {
    "id": String,
    "mode_id": String,
    "fallback_tier": int,
    "valid_from_year": int,
    "valid_to_year": int,
    "allowed_road_classes": Array[String],
    "stop_strategy_filter": String,
    "speed_multiplier": float,
    "headway_minutes_by_sector": Dictionary,
    "off_peak_wait_multiplier": float,
    "base_fare_drop": float,
    "capacity": Dictionary,
    "impact_activations": Dictionary,
}

RoutePlan = {
    "reachable": bool,
    "service_id": String,
    "mode_id": String,
    "routing_policy": String,
    "legs": Array[Dictionary],
    "total_distance_m": float,
    "total_distance_units": float,
    "total_duration_minutes": float,
    "total_operational_time": float,
    "total_fare": float,
    "total_fatigue": float,
    "police_exposure": float,
    "crowd_exposure": float,
}
```

Each route leg additionally records its service/mode, endpoints, distance,
wait, duration, operational time, fare, fatigue, and graph path nodes.
`ActionPrimitives.MOVE_ACTOR` stores the plan under
`directive["context"]["route_plan"]` before committing the new district.

Resident and establishment pools use integer primary-key dictionary keys at
runtime. `ActionPipelineHelpers.normalize_entity_key()` preserves integer IDs
and converts numeric strings to integers. Its inventory lookup searches
residents, establishments, then caches; it creates an empty `inventory`
dictionary on a found record when absent, and logs an error and returns an
empty dictionary for an unknown entity. Before reading a missing integer
resident/establishment, it may hydrate that record from SQLite. Lookup pools
are limited to residents, establishments, and caches; `staff` and
`counterparties` are not searched. `SaveManager` restores integer keys after
JSON deserialization so loaded saves match fresh-state lookups.

### Verb and impact mutation ownership

| Operation | Owner and exact contract |
| --- | --- |
| Fresh-state root keys | `GameState.initialize_fresh_state()` creates the baseline shown above. Scenario and runtime systems add their own keys; preserve unknown keys during save/load. |
| Verb dispatch | `VerbRouter.dispatch(world_state, directive)` resolves the verb token/alias and passes the same dictionaries to `ActionPipelineRunner`; registered primitives may mutate state before a result is returned. |
| Physical inventory | `ActionPipelineHelpers.get_entity_inventory()` resolves `residents -> establishments -> caches`; the transfer/deduct/credit primitives mutate the found record's `inventory` quantities and clamp them at zero. |
| Returned metric deltas | On successful directives, `SimController.execute_directive()` sends `EngineResult.impact_deltas` through `ImpactRouter`. Only a sink reporting scope `ACTOR` receives the initiator ID; other scopes receive the target node ID. |
| Verb impact files | `SimController` reads the active verb's mounted impact directories after success. It routes supported metric deltas through `ImpactRouter`, knowledge impacts through `IntelManager`, and obligation impacts through `ObligationLedger`. |
| Metric mutation | `ImpactRouter` is the registry/dispatcher; `UniversalMetricSink` resolves the profile's route in `routing_manifest.json` and mutates the selected `world_state` path. Missing sinks are no-ops; unmapped profile scopes emit an error and have no route. |
| Ambient metric mutation | `ImpactRouter.dispatch_ambient_tick()` calls each sink's `process_ambient(world_state)`; the sink walks its configured route and changes existing leaves according to tuning. |

#### Docket, memo, and order containers

| Path | Exact runtime shape |
| --- | --- |
| `world_state["todo_backlog"]` | `Array<Dictionary>` of queued directives/tasks. `DocketManager.enqueue_task()` appends entries. |
| `world_state["active_docket"]` | `Dictionary<String, Dictionary>` mapping staff/slot IDs to currently assigned tasks. |
| `world_state["completed_task_ids"]` | `Array<String>`; task IDs are appended once and used to reject duplicate execution. |
| `world_state["memo_backlog"]` | `Array<Dictionary>`; memo dictionaries include message/author/time and are consumed by feedback/UI code. |
| `world_state["pending_orders"]` | `Dictionary<String, Dictionary>`; `OrderManager` owns the order fields and lifecycle. |

These containers are lazily created by `DocketManager`, so a reader must use
an empty array/dictionary fallback when loading older saves.

## Access patterns by system

| System | Reads | Writes |
| --- | --- | --- |
| `GameState` | All canonical containers; district and knowledge data | Initializes baseline; selection, home district, and district records |
| `CityGenerationController` / `CitySpatialAdapter` | metadata, districts, player knowledge, knowledge pools | seed, layout, districts, home district, and public-landmark intelligence |
| `ConditionEvaluator` | Scalar values and resolved gate dictionaries supplied by callers | None; it is a stateless evaluator and does not traverse `world_state` |
| `SimController` | metadata, directives, residents, roster data | directive side effects through router, metadata clock, DB day, snapshots |
| `UniversalMetricSink` / `ImpactRouter` | target container selected by metric profile | operations, residents, establishments, districts, inventory, and other metric targets |
| `VerbRouter` / `ActionPipelineRunner` / `ActionPrimitives` | verb definitions, residents, establishments, districts, inventory | action-specific primitive mutations; returns an `EngineResult` dictionary |
| `DocketManager` | staff/task records, completed IDs, task backlog, operations | backlog, active docket, completed IDs, memo backlog, staff task state |
| `DirectiveComposerController` | verbs, districts, player knowledge, society queries, registries | No canonical mutation; returns prepared directives |
| `IntelManager` / `DistrictPerceptionFilter` | knowledge pools, rules modules, raw district/entity data | knowledge score updates through the impact path; filtered projections only |
| `SocietyQueries` | SQLite society tables | None |
| `CatalogValidator` | commodity/recipe registries and manifest modules | May replace invalid registries with validated dictionaries |
| `SaveManager` | complete world state and metadata | JSON files, SQLite metadata, snapshots; load replaces `GameState.world_state` |
| `ViewHost` / UI controllers | prepared projections and selected IDs | UI-only state; should not mutate canonical domain state directly |

## Special tokens, aliases, and fallback behavior

| Token or mode | Meaning |
| --- | --- |
| `"PLAYER"`, `""`, `"HQ"` | Reserved actor identifiers resolved by `ActionPipelineHelpers` and directive execution; they are not special state lookups inside `ConditionEvaluator`. |
| `"WHOLESALER"`, `"MARKET_CONSUMERS"` | Domain actor identifiers interpreted by action/market systems; they are not handled by `ConditionEvaluator`. |
| `"INFINITE_FUNDS"` / `"INFINITE_SUPPLY"` | Debug or gate tokens interpreted by the action/condition-resolution layer when configured; `ConditionEvaluator` only evaluates the resolved values it receives. |
| `world_state["counterparties"]` | Optional counterparty records used by systems that explicitly address external entities; there is no `npcs` alias in the current contract. |
| Missing numeric metric | Callers resolve absent state values before passing them to `ConditionEvaluator`; the evaluator applies the supplied fallback values and comparison rules. |
| Missing district | `GameState.get_district_view()` creates a minimal display projection, then applies the perception pipeline. |
| Unknown comparison operator | `ConditionEvaluator.evaluate()` logs an error and returns `false`. |
| Missing manifest/module/config | Scenario and database loaders assert or return explicit failure; they do not silently invent scenario content. |

## Non-`world_state` runtime caches

| Owner | Container | Schema and lifecycle |
| --- | --- | --- |
| `ScenarioManifestManager` | `_cached_manifest: Dictionary`, `_cached_modules: Dictionary<String, Dictionary>`, `_active_manifest_path: String`, `_active_flavours: Array[String]`, `_flavour_overlays: Dictionary`, `_cached_business_rules: ConfigFile`, `_cached_memory_priorities: Dictionary` | Holds the effective manifest and ordered flavour overlays; `set_active_flavours()` invalidates the caches, and `reset_cache()` clears them and the active chain. |
| `DBManager` | `_db: SQLite`, `active_db_path: String`, `_label_cache: Dictionary<String, int>` | Opened by `initialize_database()`, rebuilt after `db_labels` dictionaries are loaded, closed by `close_database()`. |
| `CitySpatialAdapter` | `_archetypes: Dictionary` | Lazy-loaded from the manifest's archetypes module; reused for city ingestion and home selection. |
| `ImpactRouter` | `_sinks: Dictionary<String, UniversalMetricSink>`, `_metric_scopes: Dictionary<String, String>` | Mounted from `profile.json` files; `reset()` is required between registries/tests. |
| `CalendarHelper` | Static temporal configuration values | Initialized from the demographics temporal anchor; used by `SimController` and DB metadata synchronization. |
| `CommodityManager` / `CatalogValidator` | Local registry and validation dictionaries | Per-call working state; not canonical until assigned to `world_state["commodity_registry"]` or `["recipe_registry"]`. |

## Turn result and action result dictionaries

`SimController.process_turn_cycle()` returns:

```gdscript
{
    "current_sim_day": int,
    "calendar_date": String,
    "week": int,
    "day_of_week": int,
    "week_rollover": bool,
    "executed_events": Array[Dictionary],
    "diary_memos": Array[String],
}
```

Callers may pass a `Callable` as the third
`process_turn_cycle(world_state, staged_directives, progress_callback)` argument.
The callback receives timeline-slice dictionaries containing `sim_day`,
`calendar_date`, `week`, `day_of_week`, `hour_of_day`, `hour_bucket`, `phase`,
`actor_id`, `actor_name`, `verb`, `from_district_id`, `to_district_id`,
`step_index`, `total_steps`, and `progress_ratio`.

Each event contains `trigger_type: String` (`"ACTION_RESOLUTION"`,
`"ACTION_ABORTED"`, or `"IDLE"`), `day_offset: int`, `calendar_date: String`,
`week: int`, `day_of_week: int`, `verb: String`, `target_item: String`,
`success: bool`, `message: String`, `author: String`, `target_node_id: String`,
and `directive_snapshot: Dictionary` when sourced from a directive.

`EngineResult` normalizes action output:

```gdscript
{
    "success": bool,
    "code": String,
    "message": String,
    "impact_deltas": Dictionary<String, float>,
    "context": Dictionary,
    # optional action-specific fields:
    "target_node_id": String,
}
```

Actions should return this shape (or use `EngineResult`) so that
`SimController`, `ImpactRouter`, feedback translation, and persistence do not
need action-specific knowledge.

## Persistence boundary

| Data | Durable location | Notes |
| --- | --- | --- |
| Canonical simulation state | `user://saves/<slot>/game_state.json` | Includes registries, operational state, districts, staff, knowledge, and runtime queues. |
| Save menu metadata | `user://saves/<slot>/meta.json` | Header only; not a replacement for `game_state.json`. |
| Visual city layout | `user://saves/<slot>/city_layout.json` | Exported by the CityCrafter node when available. |
| Society truth and relationships | `user://saves/<slot>/society.db` | SQLite tables/views owned by `DBManager`; query through `SocietyQueries`. |
| Turn snapshots | `user://saves/<slot>/snapshots/` | Written by `SimController` through `SaveManager.save_turn_snapshot()`. |
| Scenario/module definitions | `res://data_modules/` and `res://resources/` | Authored source, not runtime save state. |

Never use a UI projection, `player_knowledge`, or a generated view payload as
the source of raw society truth. Query SQLite for society records and pass
them through `DistrictPerceptionFilter` before exposing them to a player view.

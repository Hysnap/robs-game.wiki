# Systems Reference

This page documents the runtime system groups under `systems/` and its
subfolders. It is organized by mechanic and by the point in game progress
where each service participates. It is not an exhaustively generated file
listing: use [[Function-Directory]] for callable signatures and
[[Core-Configuration-and-System-Function-Library]] for catalog/function
discovery. Function signatures and declared return types below are taken from
the current GDScript sources; `Variant` means the function does not declare a
more specific return type.

> **Maintenance rule:** When a system function is added, removed, or its contract changes, update this page in the same change. Keep presentation logic in scenes and authored rules in `data_modules/`.
>
> **State dictionary:** For the canonical `GameState.world_state` schema, ownership, access patterns, runtime caches, and persistence boundary, see [[In-Memory-State-Reference]]. Update both pages when a state contract changes.
>
> **Current function directory:** The recently changed calendar, obligation, audit, intelligence, and turn-execution files are indexed with their current parameters in [[Function-Directory]]. Use that page instead of relying on historical line numbers.

## Game-progress map

| Phase | What happens | Primary system groups |
| --- | --- | --- |
| 1 | Boot/load: resolve scenario modules, time, labels, catalogs, and save/database services. | Scenario, time, and persistence |
| 2 | Generation: build spatial data, society records, relationships, and starting crew. | City generation and society construction |
| 3 | Planning: resolve legal targets, gates, locations, estimates, dockets, and orders. | Planning, targeting, and action contracts |
| 4 | Turn: dispatch directives, calculate deltas, mutate metrics, and apply ambient effects. | Turn execution and economic impacts |
| 5 | Feedback: prepare projections, perception-filtered views, dialogue, memos, and inbox updates. | Feedback, perception, and player progress |
| 6 | Query/support: answer spatial and society questions used by planning and views. | Spatial demand and runtime society queries |
| 7 | Verification: inspect catalogs, generated worlds, database health, and runtime diagnostics. | Auditing and diagnostics |

## Logical mechanic groups

### 1. Scenario, time, and persistence

| File | Responsibility | Progress involvement |
| --- | --- | --- |
| `systems/scenario_manifest_manager.gd` | Resolves and caches scenario JSON/resource modules selected by configuration. | Boot/load: resolve scenario modules, time, labels, catalogs, and save/database services. |
| `systems/calendar_helper.gd` | Central calendar and simulation-time conversion service. | Boot/load: resolve scenario modules, time, labels, catalogs, and save/database services. |
| `systems/db_manager.gd` | Owns SQLite lifecycle, society schema, labels, metadata, and query execution. | Boot/load: resolve scenario modules, time, labels, catalogs, and save/database services. |
| `systems/save_manager.gd` | Creates, saves, loads, snapshots, and enumerates game slots. | Boot/load: resolve scenario modules, time, labels, catalogs, and save/database services. |
| `systems/taxonomy_harvester.gd` | Harvests canonical taxonomy labels from scenario modules. | Boot/load: resolve scenario modules, time, labels, catalogs, and save/database services. |
| `systems/commodity_manager.gd` | Loads hierarchical commodity, recipe, and transport catalogs and resolves venue availability and verb activations. | Boot/load: resolve scenario modules, time, labels, catalogs, and save/database services. |

### 2. City generation and society construction

| File | Responsibility | Progress involvement |
| --- | --- | --- |
| `systems/city_generation_controller.gd` | Coordinates the complete city-generation lifecycle and reports progress. | Generation: build spatial data, society records, relationships, and starting crew. |
| `systems/generation_telemetry.gd` | Calibrates generation-stage progress with baseline and EMA weights; persists measured wall-clock stage shares. | Generation: report stable 0–100% progress across generation stages. |
| `systems/city_spatial_adapter.gd` | Converts CityCrafter output into canonical world-state spatial data. | Generation: build spatial data, society records, relationships, and starting crew. |
| `systems/social_network_generator.gd` | Coordinates database-backed society generation from authored configuration. | Generation: build spatial data, society records, relationships, and starting crew. |
| `systems/society/parcel_civic_planner.gd` | Plans civic parcel allocation and district-level population cadence. | Generation: build spatial data, society records, relationships, and starting crew. |
| `systems/society/premises_workplace_builder.gd` | Builds premises, housing, workplace slots, tenancies, and establishment indexes. | Generation: build spatial data, society records, relationships, and starting crew. |
| `systems/society/citizen_demographics_hydrator.gd` | Generates household, demographic, education, employment, and culture assignments. | Generation: build spatial data, society records, relationships, and starting crew. |
| `systems/society/household_composition_generator.gd` | Generates head/spouse/child/peer compositions and config-driven education/name selections. | Generation: compose households and residents. |
| `systems/society/unified_anchor_allocator.gd` | Matches residents to jobs, schools/enclaves, churches, pubs, and gravity establishments. | Generation: bind citizens to spatial and institutional anchors. |
| `systems/society/citizen_personality_hydrator.gd` | Generates OCEAN traits and role affinity multipliers from district, education, and inheritance rules. | Generation: add personality and job-fit data to residents. |
| `systems/society/family_tree_weaver.gd` | Writes nuclear and spatially bounded extended-family relationship edges using the configured radius horizon. | Generation: weave kinship relationships. |
| `systems/society/spatial_radius_index.gd` | Provides partitioned in-memory radius queries for family and spatial generation; it is not authoritative persistence. | Generation: accelerate bounded spatial matching. |
| `systems/society/society_generation_auditor.gd` | Reports tied-housing and education/job allocation generation diagnostics. | Verification: diagnose generation imbalances. |
| `systems/society/social_group_query_helper.gd` | Provides named church, pub, and workplace resident-group queries used by society support code. | Query/support: reusable society grouping reads. |
| `systems/society/route_round_seeder.gd` | Converts authored service-round rules and eligible livelihood contracts into anti-collision `service_routes` schedule rows. | Generation: seed recurring delivery and collection rounds. |
| `systems/society/borough_clusterer.gd` | Clusters districts into borough-level spatial groupings. | Generation: build spatial data, society records, relationships, and starting crew. |
| `systems/society/dunbar_graph_weaver.gd` | Builds social, kinship, workplace, faith, and cultural graph ties. | Generation: build spatial data, society records, relationships, and starting crew. |
| `systems/society/crew_scout_bootstrapper.gd` | Finds and binds starting crew, anchors contracts and inventory, and seeds personal and organization intelligence through configured disclosure and spatial-influence rules. | Generation: build spatial data, society records, relationships, and starting crew. |
| `systems/society/crew_selection/crew_selection_strategy.gd` | Base strategy contract for selecting crew candidates. | Generation: build spatial data, society records, relationships, and starting crew. |
| `systems/society/crew_selection/strategy_affinity_triad.gd` | Selects crew using affinity-triad relationships. | Generation: build spatial data, society records, relationships, and starting crew. |
| `systems/society/crew_selection/strategy_household_pair_district.gd` | Selects a household pair within a district. | Generation: build spatial data, society records, relationships, and starting crew. |
| `systems/society/crew_selection/strategy_same_household_kin.gd` | Selects kin from the same household. | Generation: build spatial data, society records, relationships, and starting crew. |

### 3. Planning, targeting, and action contracts

| File | Responsibility | Progress involvement |
| --- | --- | --- |
| `systems/directive_composer_controller.gd` | Builds, filters, estimates, and validates player directives for the composer UI. | Planning: resolve legal targets, gates, locations, estimates, dockets, and orders. |
| `systems/target_domain_registry.gd` | Resolves verb scopes, target categories, and concrete directive targets. | Planning: resolve legal targets, gates, locations, estimates, dockets, and orders. |
| `systems/target_resolvers/` | Provides pluggable resolvers for catalog, obligation, obligation-type, and static target domains. | Planning: resolve legal targets, gates, locations, estimates, dockets, and orders. |
| `systems/spatial_route_planner.gd` | Deploys configured transit stops, builds the city road graph, selects transport services, and returns multi-leg route plans with exposure and impact totals. | Planning/turn: plan and execute travel between district anchors. |
| `systems/condition_evaluator.gd` | Evaluates action gates, inventory requirements, relational metrics, fuzzing, and statistics. | Planning: resolve legal targets, gates, locations, estimates, dockets, and orders. |
| `systems/verb_router.gd` | Loads verb implementations/mappings and dispatches directives to them. | Planning: resolve legal targets, gates, locations, estimates, dockets, and orders. |
| `systems/docket_manager.gd` | Manages staff task queues, scheduling, runnable checks, and shift execution. | Planning: resolve legal targets, gates, locations, estimates, dockets, and orders. |
| `systems/standing_order_processor.gd` | Hydrates due recurring standing orders and resolves manual/standing task conflicts from cadence, shift capacity, and operative traits. | Planning/turn: recurring shift routines and queue composition. |
| `systems/economy/org_mandate_manager.gd` | Creates and mirrors four-axis mandates, matches operation scope, evaluates intervention authorization, and reconciles ARMS_LENGTH remittance cycles. | Planning/delegation and turn-boundary mandate governance. |
| `systems/economy/manager_ai_resolver.gd` | Uses resident OCEAN/IQ/agility data plus authored adaptation rules to choose standardization, span of control, reporting, and dyadic collision outcomes. | Managerial AI and mandate reporting. |
| `systems/economy/mandate_cohort_catalog.gd` | Builds perception-aware assignees and four-axis mandate options, including unscouted planning targets, and prepares selected-mandate review data. | Planning/delegation UI and reconnaissance-aware mandate authoring. |
| `systems/action_pipeline/action_pipeline_runner.gd` | Runs a declarative verb pipeline in ordered primitive steps. | Planning/turn: execute registered action definitions. |
| `systems/action_pipeline/action_pipeline_helpers.gd` | Normalizes entity keys and values, resolves actor/commodity state, and loads impact profiles for primitive execution. | Planning/turn: provide typed action-pipeline helpers. |
| `systems/action_pipeline/action_primitives.gd` | Registers and executes require, move, and transfer/credit/deduct inventory primitives. | Turn: implement reusable primitive behavior. |

### 4. Turn execution and economic impacts

| File | Responsibility | Progress involvement |
| --- | --- | --- |
| `systems/sim_controller.gd` | Executes directives and processes an ordered turn cycle. | Turn: dispatch directives, calculate deltas, mutate metrics, and apply ambient effects. |
| `systems/impacts/impact_router.gd` | Routes direct and ambient metric changes to registered sinks. | Turn: dispatch directives, calculate deltas, mutate metrics, and apply ambient effects. |
| `systems/impacts/impact_calculator.gd` | Calculates reusable numeric impact operations. | Turn: dispatch directives, calculate deltas, mutate metrics, and apply ambient effects. |
| `systems/impacts/universal_metric_sink.gd` | Applies profile-driven metric deltas to canonical state and ambient behavior. | Turn: dispatch directives, calculate deltas, mutate metrics, and apply ambient effects. |
| `systems/impacts/ambient_decay_processor.gd` | Applies inventory decay during ambient simulation ticks. | Turn: dispatch directives, calculate deltas, mutate metrics, and apply ambient effects. |
| `systems/economy/fiscal_calculator.gd` | Resolves the active year-specific UK regime and calculates payroll, benefits, housing, VAT/excise, liquidity splits, and crime-victimization effects. | Turn/boundary: apply era-specific taxes, welfare, housing, and household cash rules. |
| `systems/economy/macro_economy_processor.gd` | Processes district cohorts and active residents on weekly rollovers, including pocket, household-cache, bank-deposit, behavioural-drain, and informal-debt flows. | Turn/boundary: update district and resident economic liquidity. |
| `systems/economy/obligation_ledger.gd` | Owns SQLite obligation creation, balance changes, settlement rails, mail, and daily rollover. | Turn: dispatch directives, settle obligations, advance clearance, and report overdue balances. |
| `systems/engine_result.gd` | Standardizes success/failure results returned by runtime actions. | Turn: dispatch directives, calculate deltas, mutate metrics, and apply ambient effects. |

### 5. Feedback, perception, and player progress

| File | Responsibility | Progress involvement |
| --- | --- | --- |
| `systems/operations_controller.gd` | Bridges staged UI orders to turn execution and feedback filing. | Feedback: prepare projections, perception-filtered views, dialogue, memos, and inbox updates. |
| `systems/ui_commands/` | Disk-scanned `cmd_*.gd` handlers for navigation, domain projection, composer actions, shell changes, feedback filing, standing orders, and management mandates. | Feedback: translate generic UI commands into controller/view operations. |
| `systems/file_system_crawler.gd` | Recursively scans directories for runtime discovery with extension or basename filters. | Boot/discovery: index UI commands, resolvers, and schema/tool assets. |
| `systems/dialogue_resolver.gd` | Renders action results into dialect-aware feedback text. | Feedback: prepare projections, perception-filtered views, dialogue, memos, and inbox updates. |
| `systems/feedback_manager.gd` | Loads shared and verb-specific feedback configuration. | Feedback: prepare projections, perception-filtered views, dialogue, memos, and inbox updates. |
| `systems/memo_generator.gd` | Converts shift reports into staff-facing diary/memo text. | Feedback: prepare projections, perception-filtered views, dialogue, memos, and inbox updates. |
| `systems/audio/tactile_sfx.gd` | Loads tactile cue metadata and synthesized or custom AudioStreamWAV cues; suppresses playback in headless mode. | Feedback: provide tactile UI and shell sound cues. |
| `systems/multilayer_info_loop/district_perception_filter.gd` | Transforms raw district truth into player-perceived, delayed/fuzzed information. | Feedback: prepare projections, perception-filtered views, dialogue, memos, and inbox updates. |
| `systems/game_state.gd` | Stores live canonical state and exposes district truth and player-facing projections. | Feedback: prepare projections, perception-filtered views, dialogue, memos, and inbox updates. |
| `systems/multilayer_info_loop/map_overlay_projector.gd` | Converts perceived district views and active mandates into normalized overlay colors, patterns, and legend entries from authored profiles. | Feedback: prepare map-overlay projections without bypassing perception. |
| `systems/multilayer_info_loop/hierarchy_tree_projector.gd` | Builds player and external organization trees with stale, unknown, and contracted TBC hierarchy states plus aggregated personnel metrics. | Feedback: prepare intelligence-gated organization drill-down data. |

### 6. Authoring and intelligence

| File | Responsibility | Progress involvement |
|---|---|---|
| `systems/dev_authoring/dev_authoring_controller.gd` | Coordinates workbench catalogs, definition loading, validation, and persistence requests. | Verification: author and validate source data before runtime use. |
| `systems/dev_authoring/dev_authoring_validator.gd` | Enforces domain schemas, registered whitelists, draft/live gates, and branch safety. | Verification: reject invalid or incomplete authored definitions. |
| `systems/dev_authoring/dev_authoring_writer.gd` | Writes commodity, recipe, and macro-verb source files with explicit I/O errors. | Verification: persist WIP drafts or publishable live definitions. |
| `systems/dev_authoring/city_demographics_report_model.gd` | Builds expected-versus-actual population, OCEAN, IQ, agility, dark-trait, clinical-tag, education, ethnicity, and religion report data. | Verification: diagnose generated society distributions. |
| `systems/multilayer_info_loop/intel_manager.gd` | Applies saturating observer-to-target scores, clearance inheritance, disclosure-capped organization sharing, exposure thresholds, projection, and fuzz attenuation. | Turn/feedback: update knowledge and prepare information available to the player. |

### 7. Spatial demand and runtime society queries

| File | Responsibility | Progress involvement |
| --- | --- | --- |
| `systems/spatial_demand_resolver.gd` | Matches residents, services, education, jobs, and anchors using spatial demand rules. | Query/support: answer spatial and society questions used by planning and views. |
| `systems/society_queries.gd` | Provides runtime reads, crew-contract writes, intelligence-share target expansion, and radius-based establishment queries against generated society data. | Query/support: answer spatial and society questions used by planning and views. |

### 8. Auditing and diagnostics

| File | Responsibility | Progress involvement |
| --- | --- | --- |
| `systems/catalog_validator.gd` | Integrity, hierarchy, property-usage, and manifest validation for authored catalogs. | Verification: inspect catalogs, generated worlds, database health, and runtime diagnostics. |
| `systems/city_auditor.gd` | Read-only post-generation audit that turns world/database checks into Markdown. | Verification: inspect catalogs, generated worlds, database health, and runtime diagnostics. |
| `systems/system_auditor.gd` | Runs generation-health checks across world state and the society database. | Verification: inspect catalogs, generated worlds, database health, and runtime diagnostics. |
| `systems/logger.gd` | Configures structured runtime logging and severity helpers. | Verification: inspect catalogs, generated worlds, database health, and runtime diagnostics. |

### Generation performance contract

`DBManager.get_city_generation_config()` exposes the active pipeline mode,
batch sizes, deferred-index flag, and ordered stage list. The default is
`REWORKED_DEFERRED_INDEX`; `SocialNetworkGenerator` owns stage dispatch and
`DBManager.apply_index_wave()` owns deferred index creation. The
`LEGACY_ORDER` branch remains for controlled comparison only.

## Per-file function contracts

The tables use the following contract vocabulary: **Inputs** lists the declared parameters (including defaults); **Output** is the declared return type; private helpers are included because they are part of the file's implementation responsibility. A `void` function changes state or emits effects without returning a value.

### 1. Scenario, time, and persistence file details

#### `systems/scenario_manifest_manager.gd`

Resolves and caches scenario JSON/resource modules selected by configuration.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `get_manifest_path` (L13) | `none` | `String` | Resolves the scenario manifest path from business_rules.cfg |
| `get_manifest` (L32) | `none` | `Dictionary` | Parses and caches the root scenario manifest JSON |
| `has_module` (L47) | `module_key: String` | `bool` | Checks whether a named module key is registered in the active manifest |
| `get_module_path` (L53) | `module_key: String` | `String` | Resolves the file path for a named module declared in the manifest |
| `load_module` (L65) | `module_key: String` | `Dictionary` | Loads and caches a module JSON directly by its registered key |
| `load_json_file` (L77) | `file_path: String` | `Dictionary` | Universal JSON Reader enforcing strict syntax validation and hard assertions |
| `reset_cache` (L101) | `none` | `void` | Flushes cached dictionaries (used during testing or when switching scenarios) |
| `load_resource_module` (L107) | `module_key: String` | `Resource` | Universal module loader: Dispatches to JSON parser or Engine Resource loader based on extension |
| `load_any` (L115) | `module_key: String` | `Variant` | Smart loader that detects file extension |
| `get_city_configuration` (L123) | `none` | `Resource` | Typed accessor returning the manifest-selected CustomCityConfiguration / CityConfiguration resource |
| `get_game_state` (L132) | `none` | `Node` | Centralized system accessor: safely resolves the active GameState node Works across editor runtime, live play, and headless test harnesses without compile errors |

#### `systems/calendar_helper.gd`

Central calendar and simulation-time conversion service.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `initialize` (L13) | `temporal_config: Dictionary` | `void` | Initializes temporal constants dynamically from the loaded demographic config |
| `get_epoch_date` (L32) | `none` | `String` | Implements `get_epoch_date` within this file's responsibility. |
| `get_simulation_start_day` (L36) | `none` | `int` | Implements `get_simulation_start_day` within this file's responsibility. |
| `get_days_per_tick` (L40) | `none` | `int` | Implements `get_days_per_tick` within this file's responsibility. |
| `tick_to_day` (L45) | `tick: int` | `int` | Converts simulation tick into integer day offset |
| `day_to_week` (L50) | `day_offset: int` | `int` | Returns the current elapsed simulation week (1-indexed) based on day offset |
| `day_of_week` (L56) | `day_offset: int` | `int` | Returns the current day of the week (1 to 7) based on day offset |
| `crosses_week_boundary` (L62) | `current_day: int, advance_days: int` | `bool` | Determines if advancing by days crosses a week boundary |
| `day_to_calendar_date` (L69) | `day_offset: int` | `String` | Formats any day offset into a localized UK date (e.g., "14 Apr 1984") |
| `format_day_localized` (L90) | `day_offset: int` | `String` | Formats an epoch day integer using the localized date pattern from ui_strings.csv |

#### `systems/db_manager.gd`

Owns SQLite lifecycle, society schema, labels, metadata, and query execution.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `initialize_database` (L15) | `reset_existing: bool = false, custom_path: String = ""` | `bool` | Initializes connection and builds the relational society schema |
| `_drop_society_schema` (L71) | `none` | `void` | Drops existing tables if resetting a seed |
| `_create_society_schema` (L95) | `none` | `void` | Collects, tier-sorts, and executes modular core and scenario-overlay SQL schema files |
| `populate_core_system_labels` (L708) | `custom_labels_path: String = ""` | `void` | 1. Populates core engine labels from external localized JSON dictionary |
| `harvest_scenario_taxonomies` (L746) | `none` | `void` | 2. Ingests scenario-specific taxonomies extracted by TaxonomyHarvester |
| `_append_label_sql` (L765) | `out_array: Array[String], domain: String, code: String, title: String` | `void` | Implements `_append_label_sql` within this file's responsibility. |
| `_init_temporal_metadata` (L773) | `none` | `void` | Follows the Single Source of Truth Chain to seed epoch, temporal, and demographic metadata |
| `_rebuild_label_cache` (L810) | `none` | `void` | Fast RAM cache for label IDs to avoid recurring SELECT queries during generation |
| `get_label_id` (L818) | `domain: String, code: String` | `int` | Returns the cached integer label_id for any domain/code pairing, strictly failing if absent |
| `query_rows` (L836) | `sql: String` | `Array` | Universal Query Runner |
| `execute_batch` (L843) | `sql_statements: Array[String]` | `bool` | High-Performance Transaction Batch Runner (Wraps thousands of inserts into 1 commit) |
| `is_society_populated` (L868) | `expected_seed: String = ""` | `bool` | Checks if society exists AND matches the requested seed |
| `set_metadata` (L892) | `key: String, value: String` | `void` | Stores arbitrary system metadata key-value pairs (seed, epoch_date, sim_start_date) |
| `get_metadata` (L900) | `key: String, default_value: String = ""` | `String` | Retrieves metadata values dynamically |
| `record_active_seed` (L907) | `seed_id: String` | `void` | Stashes the active seed in metadata |
| `close_database` (L911) | `none` | `void` | Clean shutdown of the open database channel |
| `is_database_open` (L919) | `none` | `bool` | Returns true if the internal SQLite instance exists and has an open connection |

#### `systems/save_manager.gd`

Creates, saves, loads, snapshots, and enumerates game slots.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `get_slot_dir` (L11) | `slot_id: String` | `String` | Returns the full directory path for a given slot |
| `get_snapshots_dir` (L15) | `slot_id: String` | `String` | Returns the snapshots directory for a specific slot |
| `ensure_slot_dir` (L19) | `slot_id: String` | `bool` | Ensures the base saves directory and slot directory exist |
| `prepare_new_slot` (L35) | `slot_id: String` | `bool` | Prepares a slot for a new game: ensures folder exists and opens fresh SQLite DB inside it |
| `_resolve_world_state` (L42) | `explicit_state: Dictionary = {}` | `Dictionary` | Safely resolves world_state dictionary across both runtime and headless test runners |
| `save_game` (L52) | `slot_id: String, city_crafter_node: Node3D = null, custom_world_state: Dictionary = {}` | `bool` | Packages current GameState and SQLite database into the slot directory |
| `load_game` (L103) | `slot_id: String` | `bool` | Loads an existing save slot into GameState and mounts SQLite DB directly |
| `_ensure_catalog_registries` (L174) | `state: Dictionary, slot_id: String` | `Variant` | Restores missing catalog registries in incomplete saves before runtime use. |
| `save_turn_snapshot` (L209) | `slot_id: String, turn_index: int, state: Dictionary` | `String` | Serializes the active turn's world state into an indented, human-readable snapshot JSON |
| `load_turn_snapshot` (L233) | `slot_id: String, turn_index: int` | `Dictionary` | Loads a specific turn snapshot back into GameState memory |
| `list_turn_snapshots` (L260) | `slot_id: String` | `Array[String]` | Lists all snapshot paths in a given slot in chronological turn order |
| `get_next_available_slot` (L283) | `none` | `String` | Helper to find the next available auto-numbered slot (e.g. slot_01, slot_02) |
| `get_latest_save_slot` (L290) | `none` | `String` | Returns the slot_id of the most recently modified save folder, or "" if none exist |

#### `systems/taxonomy_harvester.gd`

Harvests canonical taxonomy labels from scenario modules.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `harvest_all_taxonomies` (L10) | `none` | `Array[Dictionary]` | Harvests all domain taxonomies from active scenario files into a normalized array of dictionaries: Returns: Array[Dictionary] where each element is: { "domain": String, "code": String, "title": String } |
| `_harvest_archetypes` (L22) | `out_list: Array[Dictionary], seen: Dictionary` | `void` | Implements `_harvest_archetypes` within this file's responsibility. |
| `_harvest_cultural_demographics` (L72) | `out_list: Array[Dictionary], seen: Dictionary` | `void` | Implements `_harvest_cultural_demographics` within this file's responsibility. |
| `_harvest_civic_hierarchy` (L85) | `out_list: Array[Dictionary], seen: Dictionary` | `void` | Implements `_harvest_civic_hierarchy` within this file's responsibility. |
| `_harvest_demographics` (L106) | `out_list: Array[Dictionary], seen: Dictionary` | `void` | Implements `_harvest_demographics` within this file's responsibility. |
| `_add_token` (L132) | `out_list: Array[Dictionary], seen: Dictionary, domain: String, code: String, title: String` | `void` | Implements `_add_token` within this file's responsibility. |
| `_harvest_building_classes` (L149) | `out_list: Array[Dictionary], seen: Dictionary` | `void` | Implements `_harvest_building_classes` within this file's responsibility. |

#### `systems/commodity_manager.gd`

Loads hierarchical commodity catalogs and resolves venue availability and verb activations.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `load_hierarchical_commodities` (L5) | `root_dir_path: String` | `Dictionary` | Recursively scans folders and builds the inheritance registry |
| `_scan_directory_recursive` (L10) | `root_path: String, current_path: String, inherited_traits: Dictionary, inherited_activations: Dictionary, out_registry: Dictionary` | `void` | Implements `_scan_directory_recursive` within this file's responsibility. |
| `_apply_path_taxonomy` (L100) | `item: Dictionary, raw_segments: Array[String], source_file_path: String` | `void` | Derives category and taxonomy path from directory segments if not explicitly authored in JSON |
| `_tag_stocking_provenance` (L141) | `data: Dictionary, file_path: String` | `void` | Stamps stocking_rules blocks with their declaring file path for developer forensics |
| `get_available_commodities_for_venue` (L151) | `venue_data: Dictionary, world_state: Dictionary, include_off_book: bool = false` | `Array[Dictionary]` | Retrieves all commodities available for a specific venue or store. Pure, lean runtime evaluation. |
| `_matches_role` (L214) | `rule_definition, venue_roles: Array[String]` | `bool` | Implements `_matches_role` within this file's responsibility. |
| `_merge_activations` (L230) | `target: Dictionary, source: Dictionary` | `void` | Merges verb activations: child impact files overwrite parent impact files for matching metrics |
| `_load_verb_impact_files` (L248) | `path: String` | `Dictionary` | Implements `_load_verb_impact_files` within this file's responsibility. |
| `_read_impacts_in_dir` (L266) | `verb_path: String` | `Array` | Implements `_read_impacts_in_dir` within this file's responsibility. |
| `_deep_merge_dict` (L284) | `target: Dictionary, source: Dictionary` | `void` | Implements `_deep_merge_dict` within this file's responsibility. |
| `_read_json` (L293) | `path: String` | `Dictionary` | Implements `_read_json` within this file's responsibility. |

### 2. City generation and society construction file details

#### `systems/city_generation_controller.gd`

Coordinates the complete city-generation lifecycle and reports progress.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `run_pipeline` (L12) | `gen_seed: String, target_slot_id: String, settings_override: Dictionary = {}, on_progress: Callable = Callable()` | `bool` | Executes the complete city generation lifecycle |

#### `systems/city_spatial_adapter.gd`

Converts CityCrafter output into canonical world-state spatial data.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `load_archetypes` (L7) | `none` | `void` | Implements `load_archetypes` within this file's responsibility. |
| `ingest_citycrafter_generation` (L18) | `citycrafter_node: Node3D, out_world_state: Dictionary, seed_id: String` | `void` | Implements `ingest_citycrafter_generation` within this file's responsibility. |
| `resolve_verified_home_district` (L127) | `world_state: Dictionary, seed_id: String` | `String` | Evaluates finalized districts to find a valid, populated residential neighborhood and seeds public landmarks into `knowledge_pools` through `IntelManager`. |
| `_calculate_district_scale_factor` (L199) | `archetype: Dictionary, block_size: Vector2i, standard_lot_sqm: float` | `float` | Implements `_calculate_district_scale_factor` within this file's responsibility. |

#### `systems/social_network_generator.gd`

Coordinates database-backed society generation from authored configuration.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `_load_configs` (L23) | `none` | `void` | Implements `_load_configs` within this file's responsibility. |
| `generate_city_society` (L36) | `world_state: Dictionary, seed_id: String, force_regenerate: bool = false, on_progress: Callable = Callable()` | `void` | Main Generation Pipeline Facade |

#### `systems/society/parcel_civic_planner.gd`

Plans civic parcel allocation and district-level population cadence.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `precalculate_district_metrics` (L8) | `world_state: Dictionary, archetypes: Dictionary, rng: RandomNumberGenerator` | `void` | Pass 0.5: Precalculates surface area, typical building sizes, initial vacancy, and population bounds |
| `calculate_city_expected_population` (L119) | `world_state: Dictionary, archetypes: Dictionary` | `float` | Calculates the initial macro expected population of the city before civics are allocated |
| `run_civic_cadence_pass` (L176) | `world_state: Dictionary, archetypes: Dictionary, rng: RandomNumberGenerator` | `void` | Pass 1: Dynamically places all population-ratio civic facilities and absorbs vacant plots |
| `_amass_contiguous_blocks` (L306) | `districts: Dictionary, seed_dist_id: String, target_sqm: float, archetypes: Dictionary` | `Array[String]` | Amasses adjacent orthogonal districts until the cumulative area satisfies target_sqm |
| `_apply_sub_block_carveout` (L364) | `chosen_d: Dictionary, spec: Dictionary, total_city_est_pop: float, block_estimates: Dictionary, archetypes: Dictionary, rng: RandomNumberGenerator` | `void` | Implements `_apply_sub_block_carveout` within this file's responsibility. |
| `_harvest_all_civic_rules` (L473) | `archetypes: Dictionary` | `Array[Dictionary]` | Harvests all civic and institutional rules declaring spatial_rules |
| `_reclassify_surplus_vacant_parcels` (L514) | `districts: Dictionary` | `void` | Implements `_reclassify_surplus_vacant_parcels` within this file's responsibility. |
| `_log_civic_cadence_audit` (L542) | `audit_stats: Array[Dictionary], macro_pop: float` | `void` | Implements `_log_civic_cadence_audit` within this file's responsibility. |
| `get_district_area_sqm` (L573) | `district: Dictionary, _archetypes: Dictionary` | `float` | Implements `get_district_area_sqm` within this file's responsibility. |

#### `systems/society/premises_workplace_builder.gd`

Builds premises, housing, workplace slots, tenancies, and establishment indexes.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `run` (L10) | `world_state: Dictionary, archetypes: Dictionary, building_classes: Dictionary, job_definitions: Dictionary, cultural: Dictionary, lexicon: Dictionary, rng: RandomNumberGenerator, on_progress: Callable` | `Dictionary` | Pass 2: Populates physical establishments, households, and job slots with authentic UK addresses |
| `_extract_housing_profiles` (L455) | `arch: Dictionary` | `Array[Dictionary]` | Implements `_extract_housing_profiles` within this file's responsibility. |
| `expand_staffing_slots` (L468) | `slots_array: Array[Dictionary], sql_inserts: Array[String], starting_slot_id: int, estab_id: int, dist_id: String, category_code: String, host_def: Dictionary, job_definitions: Dictionary, sim_start_day: int, reason_id: int, rng: RandomNumberGenerator` | `int` | Implements `expand_staffing_slots` within this file's responsibility. |
| `pick_tenancy` (L602) | `rng: RandomNumberGenerator, primary_classes: Dictionary, secondary_classes: Dictionary, district_type: String` | `Dictionary` | Implements `pick_tenancy` within this file's responsibility. |
| `_register_est_cat` (L634) | `by_cat: Dictionary, cat_name: String, est_id: int, dist_id: String` | `void` | Implements `_register_est_cat` within this file's responsibility. |
| `roll_household_culture` (L639) | `cultural: Dictionary, rng: RandomNumberGenerator, district_type: String` | `Dictionary` | Implements `roll_household_culture` within this file's responsibility. |

#### `systems/society/citizen_demographics_hydrator.gd`

Generates household, demographic, education, employment, and culture assignments.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `run` (L10) | `physical_state: Dictionary, demographics: Dictionary, lexicon: Dictionary, job_definitions: Dictionary, cultural: Dictionary, rng: RandomNumberGenerator, on_progress: Callable` | `void` | Pass 3: Generates realistic family structures, allocates labor, and populates tied accommodation |
| `_log_tied_housing_audit` (L473) | `available_tied: Dictionary, local_count: int, external_count: int` | `void` | Logs an audit breakdown of tied accommodation occupancy |
| `_generate_household_composition` (L490) | `demographics: Dictionary, rng: RandomNumberGenerator` | `Array[Dictionary]` | ----------------------------------------------------------------------------- GENERATIVE HOUSEHOLD COMPOSITION ENGINE ----------------------------------------------------------------------------- |
| `_sample_from_population_pyramid` (L574) | `demographics: Dictionary, rng: RandomNumberGenerator, min_allowed_age: int = 0` | `Dictionary` | Implements `_sample_from_population_pyramid` within this file's responsibility. |
| `_sample_typology` (L610) | `typology_model: Dictionary, head_age: int, rng: RandomNumberGenerator` | `String` | Implements `_sample_typology` within this file's responsibility. |
| `_sample_marital_status` (L636) | `typology_model: Dictionary, head_age: int, rng: RandomNumberGenerator` | `String` | Implements `_sample_marital_status` within this file's responsibility. |
| `_calculate_spouse_age` (L654) | `typology_model: Dictionary, head_age: int, head_is_male: bool, rng: RandomNumberGenerator` | `int` | Implements `_calculate_spouse_age` within this file's responsibility. |
| `_generate_children` (L672) | `demographics: Dictionary, mother_age: int, rng: RandomNumberGenerator` | `Array[Dictionary]` | Implements `_generate_children` within this file's responsibility. |
| `resolve_citizen_demographics` (L765) | `demographics: Dictionary, rng: RandomNumberGenerator, age_years: int, is_male: bool, unemp_rate: float, edu_code: String, is_married: bool, has_child_under_5: bool, has_child_5_to_15: bool` | `Dictionary` | ----------------------------------------------------------------------------- DEMOGRAPHIC PROFILE, EDUCATION & CONTRACT RESOLUTION ----------------------------------------------------------------------------- |
| `resolve_citizen_education` (L848) | `demographics: Dictionary, rng: RandomNumberGenerator, age_years: int, is_male: bool, is_high_density: bool` | `String` | Implements `resolve_citizen_education` within this file's responsibility. |
| `_transition_to_dole` (L886) | `by_cat: Dictionary, fallback_estab_id: int, rng: RandomNumberGenerator` | `int` | ----------------------------------------------------------------------------- ANCHORS & CIVIC ROUTING ----------------------------------------------------------------------------- |
| `pick_anchor` (L902) | `demographics: Dictionary, by_cat: Dictionary, by_cat_and_district: Dictionary, requested_category: String, dist_id: String, rng: RandomNumberGenerator` | `int` | Implements `pick_anchor` within this file's responsibility. |
| `audit_generated_jobs_by_education` (L941) | `none` | `void` | ----------------------------------------------------------------------------- CENSUS & LABOR AUDIT ----------------------------------------------------------------------------- |

#### `systems/society/borough_clusterer.gd`

Clusters districts into borough-level spatial groupings.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `cluster_districts_into_boroughs` (L10) | `world_state: Dictionary, civic_hierarchy: Dictionary, lexicon_data: Dictionary, _rng: RandomNumberGenerator` | `void` | Pass 2.5: Clusters districts into realistic British municipal boroughs/wards |

#### `systems/society/dunbar_graph_weaver.gd`

Builds social, kinship, workplace, faith, and cultural graph ties.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `run` (L9) | `physical_state: Dictionary, rng: RandomNumberGenerator` | `void` | Pass 4: Weaves multi-tier Dunbar social relationships across SQLite |
| `_generate_extended_kinship` (L44) | `rng: RandomNumberGenerator, sim_start_day: int, reason_id: int` | `int` | Implements `_generate_extended_kinship` within this file's responsibility. |
| `_generate_establishment_peer_ties` (L97) | `rng: RandomNumberGenerator, sim_start_day: int, reason_id: int` | `int` | Implements `_generate_establishment_peer_ties` within this file's responsibility. |
| `_generate_faith_and_cultural_ties` (L140) | `rng: RandomNumberGenerator, sim_start_day: int, reason_id: int` | `int` | Implements `_generate_faith_and_cultural_ties` within this file's responsibility. |

#### `systems/society/crew_scout_bootstrapper.gd`

Finds and binds starting crew through configured selection strategies.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `scout_and_bind_starting_crew` (L11) | `world_state: Dictionary, home_district_id: String` | `bool` | Scouts related young adults in the home district using the configured strategy pipeline, binds secondary grey-economy contracts in SQLite, and hydrates operative profiles into `world_state["residents"]` and their home establishments into `world_state["establishments"]`. |
| `_execute_pipeline` (L133) | `pipeline: Array, base_context: Dictionary` | `Array[int]` | Iterates through the strategy pipeline, instantiating each strategy file dynamically |

#### `systems/society/crew_selection/crew_selection_strategy.gd`

Base strategy contract for selecting crew candidates.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `resolve_candidates` (L8) | `_context: Dictionary` | `Array[int]` | Pure virtual base strategy for scouting starting crew candidates. Concrete strategies implement this method to evaluate candidate clusters. Returns an Array[int] of resident_ids matching target_count, or empty if unsatisfiable. |

#### `systems/society/crew_selection/strategy_affinity_triad.gd`

Selects crew using affinity-triad relationships.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `resolve_candidates` (L6) | `context: Dictionary` | `Array[int]` | Priority 3 Fallback: Selects candidates in the district based on highest mutual affinity/connectivity. |

#### `systems/society/crew_selection/strategy_household_pair_district.gd`

Selects a household pair within a district.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `resolve_candidates` (L6) | `context: Dictionary` | `Array[int]` | Priority 2: Finds a household pair of kin and links them to an external kin candidate in the district. |

#### `systems/society/crew_selection/strategy_same_household_kin.gd`

Selects kin from the same household.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `resolve_candidates` (L6) | `context: Dictionary` | `Array[int]` | Priority 1: Finds target_count eligible young adults living under the same household roof. |

### 3. Planning, targeting, and action contracts file details

#### `systems/directive_composer_controller.gd`

Builds, filters, estimates, and validates player directives for the composer UI.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `get_registered_verbs` (L11) | `none` | `Array[String]` | Returns all registered verbs from VerbRouter |
| `resolve_targets_for_verb` (L15) | `verb_token: String, world_state: Dictionary` | `Array[Dictionary]` | Resolves raw targets for an active verb |
| `extract_target_categories` (L21) | `targets: Array[Dictionary]` | `Array[String]` | Extracts unique category tokens from a list of targets |
| `filter_targets_by_category` (L32) | `targets: Array[Dictionary], selected_category: String` | `Array[Dictionary]` | Filters targets by selected category ('ALL' returns all targets) |
| `get_allowed_scopes` (L45) | `verb_token: String` | `Array[String]` | Resolves allowed location scopes from target_scope.json |
| `build_locations_cache` (L51) | `verb_token: String, active_district_id: String, world_state: Dictionary` | `Array[Dictionary]` | Builds normalized location list based on player knowledge and active district |
| `filter_locations` (L110) | `cached_locations: Array[Dictionary], filter_type: String` | `Array[Dictionary]` | Filters cached locations by sector/type |
| `resolve_contacts_for_location` (L124) | `location_meta: Dictionary` | `Array[Dictionary]` | Queries establishment dockets and extracts contacts |
| `calculate_estimate_with_intel` (L159) | `qty: float, target_meta: Dictionary, location_meta: Dictionary, world_state: Dictionary` | `Dictionary` | Calculates cost estimate incorporating player knowledge and perception fuzzing |
| `build_and_validate_directive` (L203) | `form_data: Dictionary` | `Dictionary` | Validates and constructs normalized directive packet |

#### `systems/target_domain_registry.gd`

Resolves verb scopes, target categories, and concrete directive targets.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `clear_cache` (L10) | `none` | `void` | Clears in-memory cached scopes (useful during testing or live-reloading) |
| `get_verb_scope_definition` (L14) | `verb_code: String` | `Dictionary` | Loads and validates the colocated target_scope.json for a given verb |
| `get_allowed_scopes` (L40) | `verb_code: String` | `Array[String]` | Returns the array of allowed spatial/entity scopes (e.g. ["DISTRICT", "ESTABLISHMENT"]) |
| `get_target_categories` (L49) | `verb_code: String` | `Array[Dictionary]` | Returns the declared target categories for a given verb |
| `resolve_targets` (L60) | `verb_code: String, world_state: Dictionary, category_id: String = ""` | `Array[Dictionary]` | Resolves a normalized list of target candidates [{ "id": String, "label_token": String, "unit_cost": float, ... }] Emits pure semantic tokens; translation via tr() is deferred to the presentation layer. |

#### `systems/condition_evaluator.gd`

Evaluates action gates, inventory requirements, relational metrics, fuzzing, and statistics.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `evaluate` (L11) | `current_val: float, threshold_val: float, operator: String = ">="` | `bool` | Evaluates numeric comparison operators and fails closed on unknown operators |
| `evaluate_between` (L24) | `current_val: float, lower_bound: float, upper_bound: float, inclusive: bool = true` | `bool` | Tests whether a value falls within an inclusive or exclusive range |
| `evaluate_string` (L32) | `current_str: String, target_str: String, operator: String = "=="` | `bool` | Evaluates string equality, inequality, or containment |
| `evaluate_gate` (L45) | `gate: Dictionary` | `bool` | Evaluates one resolved scalar, range, or string gate |
| `has_all` / `has_any` / `has_nand` / `has_none` / `has_xor` (L69-L117) | `resolved_gates: Array` | `bool` | Applies compound logic to already-resolved gate dictionaries |
| `evaluate_logic_block` (L120) | `logic_gate: String, resolved_gates: Array` | `bool` | Dispatches AND, OR, NAND, NOR, and XOR gate evaluation |
| `evaluate_decision_branch` (L123) | `logic_gate: String, resolved_gates: Array, on_true_step: String = "", on_false_step: String = "", default_error_code: String = "INSUFFICIENT_RESOURCE"` | `Dictionary` | Returns the next step or a halt/error result for a decision branch |
| `evaluate_curve_gate` (L160) | `raw_input_value: float, model_type: String, factor: float, params: Dictionary, threshold_val: float, operator: String = ">="` | `bool` | Transforms a value with `ImpactCalculator` and compares the result |
| `evaluate_mean` / `evaluate_median` / `evaluate_mode` (L176-L207) | values and optional fallback/rounding parameters | `float` | Computes common descriptive statistics |
| `calculate_quantile_thresholds` / `evaluate_quantile_bucket` (L233-L257) | values, bucket count, and thresholds | `Array[float]` / `int` | Calculates and evaluates equal-frequency quantile boundaries |
| `partition_into_equal_frequency_buckets` (L264) | `values: Array, num_buckets: int` | `Array` | Partitions values into equal-frequency buckets |
| `evaluate_n_bucket` (L291) | `val: float, buckets: Array, fallback_token: String = ""` | `String` | Maps a value to the first matching configured bucket token |
| `calculate_fuzzed_ratio` (L305) | `base_val: float, is_home_turf: bool, jitter_min: float = -0.15, jitter_max: float = 0.15, home_fuzz_modifier: float = 0.10, min_floor: float = 0.03` | `float` | Applies bounded perception noise and home-territory attenuation |
| `round_adaptive` (L322) | `raw_count: int, tiers: Array = [], default_step: int = 1` | `int` | Rounds counts using thresholded step sizes |
| `transform_measure` (L341) | `raw_val: float, spec: Dictionary, is_home_turf: bool = false` | `Variant` | Applies configured fuzzing, bucketing, rounding, curves, gates, or direct output |
| `evaluate_weighted_sum` (L402) | `quantities: Dictionary, weights: Dictionary, default_weight: float = 1.0` | `float` | Calculates a weighted sum of positive quantities |
| `evaluate_hyperbolic_saturation` / `invert_hyperbolic_saturation` (L413-L423) | effort/score, half-saturation, and optional cap | `float` | Converts between cumulative effort and a bounded saturating score |
| `calculate_quantile_thresholds` (L453) | `values: Array, num_buckets: int` | `Array[float]` | Calculates (num_buckets - 1) boundary thresholds that divide a population into N equal-count groups (quantiles). Example: For 100 values and 5 buckets (quintiles), returns 4 cutoff values [Q1, Q2, Q3, Q4]. |
| `evaluate_quantile_bucket` (L478) | `val: float, thresholds: Array[float]` | `int` | Evaluates which quantile bucket index a value belongs to, given sorted quantile boundary thresholds. Returns index k in [0, thresholds.size()]. |
| `partition_into_equal_frequency_buckets` (L485) | `values: Array, num_buckets: int` | `Array` | Partitions an array of values into N sub-arrays, each containing an equal count of items (+/- 1). |

#### `systems/verb_router.gd`

Loads declarative verb definitions and mappings, then dispatches directives
through the action pipeline.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `initialize` (L9) | `active_variant: String = ""` | `void` | Initializes and mounts verbs from core and optional active variant overlays |
| `dispatch` (L31) | `world_state: Dictionary, action_directive: Dictionary` | `Dictionary` | Executes an action directive safely through the registered verb |
| `_scan_and_mount_verbs` (L78) | `verbs_root_dir: String` | `void` | Scans directories recursively for `verb_definition.json` files |
| `_load_verb_mappings` (L101) | `path: String` | `void` | Ingests alias translations from JSON |
| `get_registered_verbs` (L111) | `none` | `Array[String]` | Returns a sorted list of all active mounted verb tokens |
| `get_verb_mappings` (L121) | `none` | `Dictionary` | Returns active alias verb mappings |

#### `systems/docket_manager.gd`

Manages staff task queues, scheduling, runnable checks, and shift execution.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `duplicate_task` (L9) | `source_task: Dictionary` | `Dictionary` | Clones any task (from history or active docket) into a fresh, mutable directive |
| `add_to_backlog` (L19) | `world_state: Dictionary, directive: Dictionary` | `void` | Adds an intention to the general To-Do Backlog |
| `schedule_to_slot` (L25) | `world_state: Dictionary, task: Dictionary, slot_id: String` | `bool` | Assigns a task from backlog (or directly) into an operational time slot |
| `execute_scheduled_task` (L34) | `world_state: Dictionary, task: Dictionary` | `Dictionary` | Executes a task at its scheduled time, handling 'planning on margin' (bounces) |
| `hydrate_standing_orders_for_day` | `world_state: Dictionary, sim_day: int, resident_filter: Variant = null` | `Array[Dictionary]` | Delegates due-recurring hydration to `StandingOrderProcessor` |
| `resolve_operative_shift_plan` | `world_state: Dictionary, resident_id: Variant, adhoc_tasks: Array, standing_tasks: Array` | `Dictionary` | Delegates planning-fat and OCEAN/cognitive queue resolution |
| `_penalize_aborted_attempt` (L56) | `world_state: Dictionary, task: Dictionary, reason: String` | `void` | Implements `_penalize_aborted_attempt` within this file's responsibility. |
| `is_task_runnable` (L63) | `world_state: Dictionary, task: Dictionary, current_time_tick: int` | `Dictionary` | Evaluates whether a task is eligible to run right now |
| `get_next_executable_task` (L89) | `world_state: Dictionary, task_pool: Array, current_time_tick: int` | `Dictionary` | Resolves the single best task to execute from a candidate pool |
| `mark_task_completed` (L108) | `world_state: Dictionary, task: Dictionary` | `void` | Marks a task complete and logs its ID into world_state |
| `get_next_task_for_staff` (L118) | `world_state: Dictionary, task_pool: Array, current_time_tick: int, staff_profile: Dictionary` | `Dictionary` | Resolves the next executable task, strictly bounded by the assigned staff member's cognitive limits |
| `execute_staff_shift` (L161) | `world_state: Dictionary, staff: Dictionary, assigned_tasks: Array, current_day_tick: int` | `Dictionary` | Implements `execute_staff_shift` within this file's responsibility. |

#### `systems/economy/obligation_ledger.gd`

Owns the authoritative SQLite obligation and settlement lifecycle.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `create_obligation` | `params: Dictionary` | `int` | Inserts an active obligation |
| `get_obligations_for_entity` | `scoped_ref: String, role: String = "ANY", status_filter: String = "ACTIVE"` | `Array` | Reads obligations for a scoped entity |
| `adjust_obligation_balance` | `obligation_id: int, delta: float, current_day: int, auto_settle_zero: bool = true` | `Dictionary` | Applies a balance change and settles zero balances when configured |
| `initiate_settlement` | `obligation_id: int, payer_ref: String, payee_ref: String, amount: float, rail_code: String, initiated_day: int, presented_day: int = -1, drawer_bank_org_id: String = ""` | `Dictionary` | Settles immediately or creates pending clearance |
| `process_daily_tick` | `current_sim_day: int` | `Dictionary` | Delivers mail, clears settlements, accrues balances, and reports overdue obligations |
| `process_verb_impact` | `world_state: Dictionary, directive: Dictionary, impact_cfg: Dictionary` | `Dictionary` | Applies obligation impact models from the declarative verb pipeline |

### 4. Turn execution and economic impacts file details

#### `systems/sim_controller.gd`

Executes directives and processes an ordered turn cycle.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `execute_directive` (L11) | `world_state: Dictionary, action_directive: Dictionary` | `Dictionary` | Dispatches an action command through VerbRouter and routes resulting impacts |
| `process_turn_cycle` (L37) | `world_state: Dictionary, staged_directives: Array` | `Dictionary` | Processes complete operational cycle: resolves directives, advances time via CalendarHelper, triggers ambient drift, and returns structured cycle report. |
| `_resolve_directive_author` (L158) | `world_state: Dictionary, directive: Dictionary` | `String` | Implements `_resolve_directive_author` within this file's responsibility. |

#### `systems/impacts/impact_router.gd`

Routes direct and ambient metric changes to registered sinks.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `reset` (L12) | `none` | `void` | Clears all mounted sinks |
| `register_sink` (L17) | `metric_key: String, sink: Variant` | `void` | Registers a sink instance manually under a metric key |
| `has_sink` (L25) | `metric_key: String` | `bool` | Returns whether a metric has a registered sink |
| `get_metric_scope` (L29) | `metric_key: String` | `String` | Returns the declared target scope ("SPATIAL", "ACTOR", "GLOBAL") |
| `dispatch_delta` (L33) | `world_state: Dictionary, target_id: String, metric_key: String, delta: float` | `void` | Dispatches an immediate action impulse delta to the registered sink |
| `dispatch_ambient_tick` (L41) | `world_state: Dictionary` | `void` | Ambient turn-boundary heartbeat: ticks all registered sinks |
| `autoload_sinks` (L48) | `root_dir: String` | `void` | Scans the directory tree recursively, mounting UniversalMetricSink instances from profile.json |
| `_scan_and_mount_profiles` (L53) | `dir_path: String` | `void` | Implements `_scan_and_mount_profiles` within this file's responsibility. |
| `_mount_profile_file` (L75) | `profile_path: String` | `void` | Implements `_mount_profile_file` within this file's responsibility. |

#### `systems/impacts/impact_calculator.gd`

Calculates reusable numeric impact operations.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `calculate` (L5) | `calc_type: String, quantity: float, factor: float, params: Dictionary = {}` | `float` | Evaluates quantitative impact deltas based on standardized calculation archetypes |

#### `systems/impacts/universal_metric_sink.gd`

Applies profile-driven metric deltas to canonical state and ambient behavior.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `_init` (L27) | `profile: Dictionary` | `void` | Implements `_init` within this file's responsibility. |
| `get_metric_key` (L70) | `none` | `String` | 1. IDENTITY CONTRACT |
| `get_target_scope` (L73) | `none` | `String` | Implements `get_target_scope` within this file's responsibility. |
| `apply_delta` (L77) | `world_state: Dictionary, target_id: String, delta: float` | `void` | 2. ACTION IMPULSE (Delta Application) |
| `process_ambient` (L94) | `world_state: Dictionary` | `void` | 3. AMBIENT HEARTBEAT CONTRACT |
| `_apply_direct` (L111) | `world_state: Dictionary, target_id: String, delta: float` | `void` | Implements `_apply_direct` within this file's responsibility. |
| `_apply_actor_fallback` (L126) | `world_state: Dictionary, target_id: String, delta: float` | `void` | Implements `_apply_actor_fallback` within this file's responsibility. |
| `_apply_multi_container` (L143) | `world_state: Dictionary, target_id: String, delta: float` | `void` | Implements `_apply_multi_container` within this file's responsibility. |
| `_apply_inventory` (L164) | `world_state: Dictionary, target_id: String, delta: float` | `void` | Implements `_apply_inventory` within this file's responsibility. |
| `_apply_global_scalar` (L182) | `world_state: Dictionary, delta: float` | `void` | Implements `_apply_global_scalar` within this file's responsibility. |
| `_ambient_cooling` (L191) | `world_state: Dictionary` | `void` | Implements `_ambient_cooling` within this file's responsibility. |
| `_ambient_drift_ceiling` (L202) | `world_state: Dictionary` | `void` | Implements `_ambient_drift_ceiling` within this file's responsibility. |
| `_ambient_towards_baseline` (L210) | `world_state: Dictionary` | `void` | Implements `_ambient_towards_baseline` within this file's responsibility. |
| `_ambient_reset` (L222) | `world_state: Dictionary` | `void` | Implements `_ambient_reset` within this file's responsibility. |
| `_ambient_conditional_creep` (L230) | `world_state: Dictionary` | `void` | Implements `_ambient_conditional_creep` within this file's responsibility. |

#### `systems/impacts/ambient_decay_processor.gd`

Applies inventory decay during ambient simulation ticks.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `process_inventory_decay` (L8) | `world_state: Dictionary` | `void` | Evaluates natural commodity decay across all inventory lanes on ambient tick |

#### `systems/engine_result.gd`

Standardizes success/failure results returned by runtime actions.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `_init` (L30) | `p_success: bool = true, p_error_code: int = ErrorCode.OK, p_verb: String = "", p_message: String = "", p_deltas: Dictionary = {}, p_amount: float = 0.0, p_target_node: String = "", p_context: Dictionary = {}` | `void` | Implements `_init` within this file's responsibility. |
| `get_code_string` (L54) | `none` | `String` | Returns the uppercase string name of the error code for JSON feedback lookup |
| `to_dict` (L62) | `none` | `Dictionary` | Preserves backward-compatibility with Dictionary-expecting callers |
| `ok` (L77) | `p_verb: String, p_message: String = "", p_deltas: Dictionary = {}, p_amount: float = 0.0, p_target_node: String = "", p_extra_context: Dictionary = {}` | `EngineResult` | Implements `ok` within this file's responsibility. |
| `fail` (L87) | `p_error_code: int, p_verb: String, p_message: String = "", p_target_node: String = "", p_extra_context: Dictionary = {}` | `EngineResult` | Implements `fail` within this file's responsibility. |

### 5. Feedback, perception, and player progress file details

#### `systems/operations_controller.gd`

Bridges staged UI orders to turn execution and feedback filing.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `execute_staged_cycle` (L10) | `staged_orders: Array, view_host: ViewHost = null` | `Dictionary` | Executes staged directives through SimController, updates world state, and returns UI payloads |
| `file_card_slip` (L60) | `card_payload: Dictionary, view_host: ViewHost = null` | `void` | Files a card slip into the appropriate ledger domain |

#### `systems/ui_commands/`

Disk-scanned `cmd_*.gd` handlers implement normalized UI action codes. The
registry is initialized by `OperationsController.initialize_commands()` and
dispatches each command to `execute(payload, view_host, context_refs)`.
Handlers include domain navigation, shell switching, order-composer opening,
turn-cycle submission, roster/operative detail projection, and inbox filing.

#### `systems/dialogue_resolver.gd`

Renders action results into dialect-aware feedback text.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `format_feedback` (L4) | `raw_result: Variant, staff: Dictionary, dialect: Dictionary, feedback_data: Dictionary` | `String` | Implements `format_feedback` within this file's responsibility. |

#### `systems/feedback_manager.gd`

Loads shared and verb-specific feedback configuration.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `load_all_feedback` (L3) | `shared_dir: String = "res://data_modules/shared/feedback/", verbs_dir: String = "res://data_modules/core/verbs/"` | `Dictionary` | Implements `load_all_feedback` within this file's responsibility. |
| `_scan_shared` (L12) | `path: String, out_dict: Dictionary` | `void` | Implements `_scan_shared` within this file's responsibility. |
| `_scan_verbs` (L33) | `path: String, out_dict: Dictionary` | `void` | Implements `_scan_verbs` within this file's responsibility. |
| `_load_json` (L52) | `file_path: String` | `Dictionary` | Implements `_load_json` within this file's responsibility. |

#### `systems/memo_generator.gd`

Converts shift reports into staff-facing diary/memo text.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `generate_shift_feedback` (L5) | `staff: Dictionary, shift_report: Dictionary` | `String` | Converts shift execution facts into a natural language slip |
| `_generate_clean_memo` (L51) | `staff_name: String, _voice: String` | `String` | Implements `_generate_clean_memo` within this file's responsibility. |

#### `systems/multilayer_info_loop/district_perception_filter.gd`

Transforms raw district truth into player-perceived, delayed/fuzzed information.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `_get_rules` (L12) | `none` | `Dictionary` | Loads rules dynamically from fog_of_war_rules.json with strict assertion enforcement |
| `_discover_metric_profiles` (L37) | `dir_path: String` | `Array` | Recursively scans res://data_modules/ to discover all profile.json files defining perception rules |
| `_get_perceived_metric_profiles` (L64) | `none` | `Array` | Returns cached array of all discovered metric profiles defining perception rules |
| `_extract_channel_specs` (L72) | `perception_block: Dictionary` | `Array` | Normalizes perception blocks into an Array of channel spec dictionaries |
| `filter_district_view` (L95) | `raw_data: Dictionary, player_context: Dictionary` | `Dictionary` | Pure in-memory transformation: maps raw input data against player context and config rules |

#### `systems/game_state.gd`

Stores live canonical state and exposes district truth and player-facing projections.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `_ready` (L25) | `none` | `void` | Implements `_ready` within this file's responsibility. |
| `initialize_fresh_state` (L30) | `none` | `void` | Initializes world_state entirely from external definition files |
| `set_home_district` (L93) | `district_id: String` | `void` | Pure State Setter: Records the confirmed home district resolved by CitySpatialAdapter |
| `_load_section_into_state` (L119) | `config: ConfigFile, section_name: String, target_dict_key: String` | `void` | Helper to dynamically map all keys in a config section without hardcoding property names |
| `get_district` (L128) | `district_id: String` | `Dictionary` | Query and mutation helpers |
| `set_district` (L131) | `district_id: String, data: Dictionary` | `void` | Implements `set_district` within this file's responsibility. |
| `get_district_truth` (L137) | `district_id: String` | `Dictionary` | Implements `get_district_truth` within this file's responsibility. |
| `get_selected_district_id` (L140) | `none` | `String` | Implements `get_selected_district_id` within this file's responsibility. |
| `set_selected_district` (L144) | `district_id: String` | `void` | Sets the currently clicked/inspected district and synchronizes world_state |
| `get_district_view` (L150) | `district_id: String` | `Dictionary` | Returns district telemetry filtered through the player's perception and fog-of-war |

#### `systems/multilayer_info_loop/intel_manager.gd`

Maintains reusable, parameterized 0–100 knowledge scores and threshold-based
field exposure.

| Function | Inputs | Output | Function role |
|---|---|---|---|
| `get_rules` | `rules_module: String = "intel_exposure"` | `Dictionary` | Loads and validates the active score/threshold rules module |
| `get_role_clearance` | `role_code: String, clearance_field: String = "intel_clearance", fallback: float = 0.35` | `float` | Resolves era-specific organizational clearance |
| `get_direct_score` | observer/target scopes and IDs, optional pool container | `float` | Reads one compartmentalized observer-to-target score |
| `get_effective_score` | observer/target IDs, affiliations, pool, clearance field | `float` | Combines personal and clearance-weighted organizational knowledge |
| `get_collective_score` | `world_state: Dictionary, observers: Array, target_scope: String, target_id: String, ...` | `float` | Returns the best effective score across observers |
| `apply_effort_impulse` | observer/target IDs, `base_effort`, context, rules module, metric ID | `float` | Applies distance/access/org-size friction and hyperbolic saturation |
| `transfer_intel` | source/recipient/target IDs, `share_ratio`, context, rules module, metric ID | `float` | Transfers compartmentalized knowledge through the same score path |
| `is_entity_known` | `score: float, target_scope: String, rules_module: String = "intel_exposure"` | `bool` | Tests the scope existence threshold |
| `get_exposed_fields` / `is_field_exposed` | score, target scope, field name (for the latter) | `Array[String]` / `bool` | Resolves threshold-unlocked fields |
| `attenuate_fuzz` | base fuzz, error floor, score, rules module | `float` | Reduces noise as knowledge improves |
| `project_record` | raw record, score, target scope, rules module | `Dictionary` | Returns an allowlisted player-facing record |

### 6. Authoring and intelligence file details

#### `systems/dev_authoring/dev_authoring_controller.gd`

Coordinates the Dev Workbench catalog, load, validation, and save operations.

| Function | Inputs | Output | Function role |
|---|---|---|---|
| `get_workbench_catalog_snapshot` | none | `Dictionary` | Returns registered modules, catalogs, primitives, gates, operators, and models |
| `load_existing_commodity` / `load_existing_recipe` / `load_existing_verb` | definition ID/token | `Dictionary` | Loads live or WIP source into an editable spec |
| `save_commodity` / `save_recipe` / `save_macro_verb` | spec, `make_live: bool` | `Dictionary` | Validates and writes source data, then returns an updated catalog |
| `preview_validation` | domain, spec | `Dictionary` | Runs dry-run draft/live validation without writing |
| `create_step_template` / `create_condition_template` | template parameters | `Dictionary` | Creates standard macro-verb editor blocks |

#### `systems/dev_authoring/dev_authoring_validator.gd`

The validator uses hard blocking errors for unsafe structure/whitelist
violations and publish warnings for incomplete but saveable WIP data. Its
result exposes `can_save_draft` and `can_make_live`.

#### `systems/dev_authoring/dev_authoring_writer.gd`

Writes source profiles and companion impact/scope files. It marks files with
`WIP_DRAFT` or `LIVE`, soft-locks incomplete target scopes from the composer,
and reports directory/file I/O failures explicitly.

### 7. Spatial demand and runtime society queries file details

#### `systems/spatial_demand_resolver.gd`

Matches residents, services, education, jobs, and anchors using spatial demand rules.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `_resolve_vector2` (L19) | `val: Variant` | `Vector2` | Universal helper to resolve spatial coordinates regardless of whether they are Vector2, Vector2i, Array, or String |
| `is_catchment_viable` (L34) | `center_pos: Vector2, existing_instance_positions: Array, districts: Dictionary, block_estimates: Dictionary, travel_dist_m: float, pop_ratio: float` | `bool` | Evaluates whether an additional facility/tenancy can be supported at 'center_pos' |
| `find_best_host_district` (L60) | `districts: Dictionary, block_estimates: Dictionary, placed_coords_for_this_type: Array, spec: Dictionary, max_city_radius_m: float` | `Dictionary` | Scores and picks the best host district from world_state for a given placement rule |
| `distance_to_district_edge` (L136) | `from_pos: Vector2, district_data: Dictionary` | `float` | Calculates the true minimum distance from a point to the nearest perimeter edge of a district block |
| `pick_nearest_anchor` (L158) | `by_cat: Dictionary, requested_category: String, resident_pos: Vector2, districts: Dictionary` | `int` | Matches a resident to the nearest available establishment in by_cat[category] |
| `is_education_eligible` (L181) | `citizen_edu: String, required_edu: String` | `bool` | Implements `is_education_eligible` within this file's responsibility. |
| `pick_commute_matched_slot` (L187) | `slots_array: Array, worker_home_pos: Vector2, citizen_edu_code: String, districts: Dictionary, job_defs: Dictionary, rng: RandomNumberGenerator, enable_commute_decay: bool = true, sample_size: int = 12` | `Dictionary` | Fast sampling from pre-partitioned candidate slots with swap-and-pop O(1) removal |

#### `systems/society_queries.gd`

Provides runtime reads and crew-contract writes against generated society data.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `get_establishment_docket` (L6) | `estab_id: int, current_sim_day: int = 0, player_context: Dictionary = {}` | `Dictionary` | Returns a perception-filtered inspectable dossier for an establishment |
| `get_establishment_headcount` (L124) | `estab_id: int` | `int` | Queries the active living contracted workforce headcount for an establishment |
| `find_kinship_crew_candidates` (L142) | `district_id: String, min_age: int = 18, max_age: int = 26, current_sim_day: int = 29219` | `Array` | Queries the database for eligible young adult kinship clusters within a district using temporal DOB bounds Queries the database for eligible young adult kinship clusters within a district using temporal DOB bounds |
| `get_resident_profile` (L173) | `resident_id: int, current_sim_day: int = 29219` | `Dictionary` | Returns core profile and primary livelihood for an operative |
| `bind_crew_contracts_and_activate` (L197) | `bindings: Array` | `bool` | Binds secondary crew enterprise contracts and activates agent flags in batch |
| `get_district_census` (L235) | `district_id: String` | `Dictionary` | Aggregates total population, active households, and average metrics for a district |
| `get_district_establishments` (L259) | `district_id: String` | `Array` | Fetches all establishments located in a given district for list views |
| `get_audit_entity_counts` (L594) | `db = DBManager` | `Array` | Returns read-only counts for boroughs, districts, establishments, households, residents, workplace slots, contracts, and relationships |
| `get_audit_district_distribution` (L606) | `db = DBManager` | `Array` | Returns district census rows ordered by active population |
| `get_audit_borough_distribution` (L620) | `db = DBManager` | `Array` | Returns borough census rows ordered by active population |
| `get_audit_establishment_categories` (L635) | `db = DBManager` | `Array` | Returns establishment counts, capacity, and vacancy grouped by category |
| `get_audit_employment_classes` (L648) | `db = DBManager` | `Array` | Returns active contract counts and average hours/compensation grouped by contract class |
| `get_audit_social_degree` (L662) | `db = DBManager` | `Array` | Returns active resident counts grouped into social-degree buckets |
| `get_audit_integrity_checks` (L694) | `db = DBManager` | `Array` | Returns orphan-record failure counts for establishments, households, residents, relationships, and contracts |
| `get_audit_district_capacity` (L733) | `db = DBManager` | `Array` | Returns active population and residential capacity by district |
| `get_audit_labor_vacancies` (L754) | `db = DBManager` | `Array` | Returns labor vacancies grouped by role and required education |
| `get_audit_labor_by_sector` (L770) | `db = DBManager` | `Array` | Returns budgeted, filled, and vacant workplace slots grouped by sector |

### 7. Auditing and diagnostics file details

#### `systems/catalog_validator.gd`

Integrity, hierarchy, property-usage, and manifest validation for authored catalogs.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `get_discovered_models` (L9) | `none` | `Array` | Dynamically discovers valid calculation/condition models from the evaluator |
| `get_discovered_categories` (L32) | `root_path: String = COMMODITIES_ROOT` | `Array` | Dynamically discovers valid categories directly from disk directories |
| `validate_catalogs` (L62) | `world_state: Dictionary, write_to_disk: bool = true` | `Dictionary` | Runs an end-to-end integrity audit across commodities, recipes, and verbs |
| `sanitize_and_audit` (L157) | `world_state: Dictionary, write_to_disk: bool = true` | `Dictionary` | Sanitizes registry by stripping invalid entries |
| `_print_summary` (L251) | `report: Dictionary` | `void` | Implements `_print_summary` within this file's responsibility. |
| `_write_log_to_disk` (L273) | `report: Dictionary` | `void` | Implements `_write_log_to_disk` within this file's responsibility. |
| `audit_hierarchy_properties` (L297) | `root_dir: String = COMMODITIES_ROOT, write_to_disk: bool = true` | `Dictionary` | Audits all N-tier structures and traces property settings to their defining files |
| `_audit_node_recursive` (L325) | `current_path: String, parent_inherited_keys: Array, out_tree_node: Dictionary, report: Dictionary` | `void` | Implements `_audit_node_recursive` within this file's responsibility. |
| `_extract_flattened_keys` (L394) | `data: Dictionary, prefix: String = ""` | `Array` | Flattens nested dictionary keys (e.g. decay_properties.shelf_life_ticks) |
| `_read_json_file` (L403) | `file_path: String` | `Variant` | Implements `_read_json_file` within this file's responsibility. |
| `_print_hierarchy_property_summary` (L412) | `report: Dictionary` | `void` | Implements `_print_hierarchy_property_summary` within this file's responsibility. |
| `_print_tree_node_console` (L432) | `node: Dictionary, depth: int` | `void` | Implements `_print_tree_node_console` within this file's responsibility. |
| `_write_hierarchy_log_to_disk` (L450) | `report: Dictionary` | `void` | Implements `_write_hierarchy_log_to_disk` within this file's responsibility. |
| `audit_property_usage` (L476) | `catalogs_root: String = COMMODITIES_ROOT, code_scan_roots: Array = ["res://systems/", "res://scenes/", "res://data_modules/"], write_to_disk: bool = true` | `Dictionary` | Cross-references defined catalog properties against actual codebase usage |
| `_gather_source_files_recursive` (L547) | `path: String, out_files: Dictionary` | `void` | Implements `_gather_source_files_recursive` within this file's responsibility. |
| `full_file_path_safe` (L567) | `p: String` | `String` | Implements `full_file_path_safe` within this file's responsibility. |
| `_print_usage_audit_summary` (L570) | `report: Dictionary` | `void` | Implements `_print_usage_audit_summary` within this file's responsibility. |
| `_write_usage_log_to_disk` (L594) | `report: Dictionary` | `void` | Implements `_write_usage_log_to_disk` within this file's responsibility. |
| `validate_society_manifests` (L622) | `none` | `Dictionary` | Audits all inter-manifest relationships (jobs, labels, archetypes, tenancies, education) |
| `_print_society_summary` (L759) | `report: Dictionary` | `void` | Implements `_print_society_summary` within this file's responsibility. |

#### `systems/city_auditor.gd`

Read-only post-generation audit that checks world state and the open SQLite
society database, calculates population, labor-market, integrity, and capacity
diagnostics, and writes a Markdown report.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `_init` (L11) | `none` | `void` | Allows this file to be launched directly with Godot's --script option. The audit intentionally stops if the active database has not already been opened. |
| `_run_as_script` (L14) | `none` | `void` | Reads the active `GameState.world_state`, runs the audit, logs the report path, emits errors, and exits with status 0/1 based on `is_healthy`. |
| `audit_city` (L31) | `world_state: Dictionary, db_manager` | `Dictionary` | Builds a read-only report containing timestamp, health status, errors, warnings, metrics, distributions, and checks. Requires an open database manager for database checks. |
| `audit_and_save` (L54) | `world_state: Dictionary, db_manager, output_path: String = ""` | `Dictionary` | Runs the audit and writes only the Markdown report to the supplied path, or to `user://city_audits/city_audit_<timestamp>.md`; directory and file errors are added to the report. |
| `to_markdown` (L86) | `report: Dictionary` | `String` | Serializes report status, summary, metrics, distributions, and check results as Markdown. |
| `_audit_world_state` (L103) | `report: Dictionary, world_state: Dictionary` | `void` | Checks for districts and counts zero-population districts, warning when more than half are empty. |
| `_audit_database` (L118) | `report: Dictionary, db_manager` | `void` | Uses `SocietyQueries` audit methods for entity counts, distributions, labor diagnostics, integrity checks, and district capacity; adds failed checks, errors, and capacity warnings. |
| `_audit_district_distribution` (L192) | `report: Dictionary, rows: Array` | `void` | Records zero-population SQLite districts and warns when more than half are empty. |
| `_audit_borough_distribution` (L201) | `report: Dictionary, rows: Array` | `void` | Records and warns about boroughs with zero active population. |
| `_metric` (L210) | `report: Dictionary, key: String` | `int` | Reads an integer metric from the report. |
| `_add_check` (L213) | `report: Dictionary, name: String, passed: bool` | `void` | Appends a named pass/fail check and marks the report unhealthy when it fails. |
| `_add_error` (L218) | `report: Dictionary, message: String` | `void` | Adds an error and marks the report unhealthy. |
| `_add_warning` (L222) | `report: Dictionary, message: String` | `void` | Adds a non-fatal warning to the report. |
| `_append_section` (L225) | `lines: Array[String], title: String, errors: Array, warnings: Array` | `void` | Appends the report summary section. |
| `_append_metrics` (L237) | `lines: Array[String], metrics: Dictionary` | `void` | Appends report metrics as a Markdown table. |
| `_append_distributions` (L246) | `lines: Array[String], distributions: Dictionary` | `void` | Appends each row-based distribution as a Markdown table, escaping cell pipes. |
| `_append_checks` (L270) | `lines: Array[String], checks: Array` | `void` | Appends named check results as a Markdown table. |

#### `systems/system_auditor.gd`

Runs generation-health checks across world state and the society database.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `audit_generation_health` (L8) | `world_state: Dictionary, db_manager` | `Dictionary` | Audits runtime state and database relational health after generation |
| `_log_audit_report` (L102) | `report: Dictionary` | `void` | Implements `_log_audit_report` within this file's responsibility. |

#### `systems/logger.gd`

Configures structured runtime logging and severity helpers.

| Function | Inputs | Output | Function role |
| --- | --- | --- | --- |
| `_enter_tree` (L18) | `none` | `void` | Implements `_enter_tree` within this file's responsibility. |
| `_ready` (L21) | `none` | `void` | Implements `_ready` within this file's responsibility. |
| `_init_configuration` (L27) | `none` | `void` | Reads diagnostic rules dynamically from the canonical business_rules.cfg |
| `_open_log_stream` (L47) | `none` | `void` | Implements `_open_log_stream` within this file's responsibility. |
| `_log_message` (L54) | `level: Level, tag: String, message: String` | `void` | Implements `_log_message` within this file's responsibility. |
| `debug` (L72) | `msg: String` | `void` | Implements `debug` within this file's responsibility. |
| `info` (L73) | `msg: String` | `void` | Implements `info` within this file's responsibility. |
| `warn` (L74) | `msg: String` | `void` | Implements `warn` within this file's responsibility. |
| `error` (L75) | `msg: String` | `void` | Implements `error` within this file's responsibility. |
| `critical` (L76) | `msg: String` | `void` | Implements `critical` within this file's responsibility. |
| `log_info` (L79) | `msg: String, detail: Variant = null` | `void` | Implements `log_info` within this file's responsibility. |
| `log_error` (L87) | `msg: String, detail: Variant = null` | `void` | Implements `log_error` within this file's responsibility. |
| `log_debug` (L95) | `msg: String, detail: Variant = null` | `void` | Implements `log_debug` within this file's responsibility. |
| `log_warn` (L103) | `msg: String, detail: Variant = null` | `void` | Implements `log_warn` within this file's responsibility. |
| `log_critical` (L111) | `msg: String, detail: Variant = null` | `void` | Implements `log_critical` within this file's responsibility. |

## Responsibility boundaries

- **Canonical state:** `GameState`, `DBManager`, and the impact sinks own authoritative mutations.
- **Authored configuration:** scenario manifests, catalogs, impact profiles, and feedback files under `data_modules/` supply rules; systems load and validate them.
- **Player knowledge:** `DistrictPerceptionFilter` must run before raw district data reaches presentation.
- **Progress:** generation emits staged progress through `ProgressMonitor`/`CityGenerationController`; turn execution returns reports through `SimController` and `OperationsController`.
- **Verification:** auditors inspect state and persistence without becoming gameplay dependencies. `CityAuditor` delegates all read-only SQL to `SocietyQueries` and never opens, initializes, or mutates the database.

## Current integration contracts

`SimController.process_turn_cycle(world_state, staged_directives)` is the
turn-boundary owner for temporal and persistence synchronization. It returns a
cycle report containing `current_sim_day`, `calendar_date`, `week`,
`day_of_week`, `week_rollover`, `executed_events`, and `diary_memos`; it also
updates `world_state.metadata`, SQLite `world_metadata`, and the active slot's
turn snapshot.

`ViewHost` is the presentation boundary for the generated roster and staged
planner queue. It consumes the generated resident records in
`GameState.world_state.residents` and
`player_knowledge.home_district_id`, prepares roster display dictionaries, and
passes selected staged directives to the operations layer. `StickyOrderPad`
uses `DirectiveComposerController` for target/estimate data and emits intent;
it does not mutate canonical state.

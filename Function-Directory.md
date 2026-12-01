# Function Directory

This directory records the current callable surface of runtime files changed
in recent calendar, obligation, organizational-record, audit, intelligence,
and turn-execution work. It is organized by process first and file second.
Parameters are shown in declaration order, including defaults; private helpers
are included when they define a file's implementation contract.

## Perception projections

### `systems/multilayer_info_loop/map_overlay_projector.gd`

| Function | Parameters | Returns | Process |
| --- | --- | --- | --- |
| `reset_cache` | none | `void` | Clears cached overlay profiles for tests or manifest reload |
| `get_config` | none | `Dictionary` | Loads and validates the manifest-registered `map_overlays` module |
| `get_available_overlays` | none | `Array[Dictionary]` | Returns ordered selector descriptors |
| `get_overlay_profile` | `overlay_id: String` | `Dictionary` | Resolves one authored overlay profile |
| `project_city_overlay` | `overlay_id: String, perceived_district_views: Dictionary, world_state: Dictionary = {}` | `Dictionary` | Projects perceived districts and mandate coverage into render states and legend entries |

### `systems/multilayer_info_loop/hierarchy_tree_projector.gd`

| Function | Parameters | Returns | Process |
| --- | --- | --- | --- |
| `project_player_org_tree` | `world_state: Dictionary, player_context: Dictionary, root_org_id: String = "ORG:CREW_ENTERPRISE"` | `Dictionary` | Builds the player's organization/personnel roll-up tree |
| `project_external_org_tree` | `world_state: Dictionary, player_context: Dictionary, org_id: String, hierarchy_records: Array[Dictionary]` | `Dictionary` | Builds an intelligence-gated external tree and contracts unknown tiers |

### `systems/economy/mandate_cohort_catalog.gd`

| Function | Parameters | Returns | Process |
| --- | --- | --- | --- |
| `build_allocator_catalog` | `ws: Dictionary` | `Dictionary` | Builds assignees, four scope axes, mandate modes, and planning horizons |
| `build_mandate_review_summary` | `ws: Dictionary, mandate_id: int` | `Dictionary` | Prepares lock, assistance, metrics, and reconnaissance state for mandate review |

## Turn execution and obligation rollover

### `systems/sim_controller.gd`

| Function | Parameters | Returns | Process |
| --- | --- | --- | --- |
| `execute_directive` | `world_state: Dictionary, action_directive: Dictionary` | `Dictionary` | Dispatches a directive, routes metric deltas, and applies declarative impacts |
| `_dispatch_verb_impacts` | `world_state: Dictionary, directive: Dictionary, verb_token: String, actor_id: String, target_node_id: String` | `Dictionary` | Loads verb impact JSON and delegates obligation/intelligence effects |
| `process_turn_cycle` | `world_state: Dictionary, staged_directives: Array, progress_callback: Callable = Callable()` | `Dictionary` | Executes staged directives, performs enabled operative returns to base, advances time, runs ambient effects, rolls the ledger, emits optional timeline-slice progress, and saves a snapshot |
| `_resolve_directive_author` | `world_state: Dictionary, directive: Dictionary` | `String` | Resolves the display name for a directive author |
| `_build_day_execution_queue` | `world_state: Dictionary, staged_directives: Array, sim_day: int, diary_memos: Array[String]` | `Array[Dictionary]` | Hydrates due standing orders, groups ad-hoc and standing tasks by operative, and resolves the combined queue |
| `_execute_standing_orders_for_rollover_day` | `world_state: Dictionary, day_tick: int, executed_events: Array, diary_memos: Array[String]` | `void` | Hydrates and executes recurring steps on subsequent days of a multi-day horizon |
| `_apply_mandate_intervention_guard` | `world_state: Dictionary, directive: Dictionary, verb_token: String` | `void` | Enforces lock-window/assistance rules for direct interventions into delegated mandate scopes |
| `_evaluate_active_mandates_and_collisions` | `world_state: Dictionary, current_day: int, horizon: String, is_month_close: bool, executed_events: Array, diary_memos: Array[String]` | `void` | Resolves dyadic mandate collisions and manager/ARMS_LENGTH reporting at horizon boundaries |
| `_resolve_horizon_step` | `meta: Dictionary, horizon: String` | `Dictionary` | Resolves the next configured time-horizon checkpoint |
| `_partition_districts_by_horizon` | `world_state: Dictionary, staged_directives: Array` | `Dictionary` | Splits and associates district work for horizon processing |
| `_append_ledger_rollover_events` | `world_state: Dictionary, current_day: int, executed_events: Array, diary_memos: Array[String]` | `void` | Appends obligation settlement/clearance rollover events |

### `systems/standing_order_processor.gd`

| Function | Parameters | Returns | Process |
| --- | --- | --- | --- |
| `is_paused_for_day` | `world_state: Dictionary, resident_id: Variant, sim_day: int` | `bool` | Checks a resident's single-day standing-order pause |
| `set_paused_for_day` | `world_state: Dictionary, resident_id: Variant, sim_day: int, paused: bool` | `void` | Sets or clears a single-day pause |
| `has_standing_order_flag` | `world_state: Dictionary, resident_id: Variant` | `bool` | Reports whether a resident has any active standing-order assignment |
| `is_order_due_on_day` | `world_state: Dictionary, order: Dictionary, sim_day: int` | `bool` | Evaluates DAILY, WEEKDAYS, SPECIFIC_DAYS, or stock-threshold cadence |
| `hydrate_for_day` | `world_state: Dictionary, sim_day: int, task_cloner: Callable, resident_filter: Variant = null` | `Array[Dictionary]` | Expands due recurring orders into canonical queued tasks |
| `resolve_operative_shift_plan` | `world_state: Dictionary, resident_id: Variant, adhoc_tasks: Array, standing_tasks: Array` | `Dictionary` | Combines or resolves shift queues using capacity and OCEAN/cognitive traits |
| `_load_active_standing_orders` | `world_state: Dictionary, sim_day: int, resident_filter: Variant = null` | `Array` | Loads active in-memory/SQLite standing orders eligible for hydration |

### `systems/economy/org_mandate_manager.gd`

| Function | Parameters | Returns | Process |
| --- | --- | --- | --- |
| `create_mandate` | `world_state: Dictionary, params: Dictionary` | `Dictionary` | Creates and mirrors a 4-axis organization mandate |
| `normalize_scope_filter` | `raw: Dictionary` | `Dictionary` | Normalizes spatial, premises, commodity, and verb axes |
| `matches_scope` | `scope_filter: Dictionary, context: Dictionary` | `bool` | Tests an operation context against all mandate scope axes |
| `detect_scope_overlap` | `scope_a: Dictionary, scope_b: Dictionary` | `Array[String]` | Returns overlapping mandate axes |
| `grant_assistance_window` | `world_state: Dictionary, mandate_id: int, expires_day: int` | `void` | Opens a solicited direct-intervention window |
| `evaluate_intervention_authorization` | `mandate: Dictionary, current_sim_day: int, is_arms_length_org: bool = false` | `Dictionary` | Resolves authorized, solicited, or unauthorized intervention |
| `resolve_arms_length_macro_cycle` | `world_state: Dictionary, mandate: Dictionary, current_sim_day: int` | `Dictionary` | Calculates subsidiary skim/heat/remittance outcomes and settlement changes |

### `systems/economy/manager_ai_resolver.gd`

| Function | Parameters | Returns | Process |
| --- | --- | --- | --- |
| `get_rules` | none | `Dictionary` | Loads the active manager adaptation module |
| `reset_cache` | none | `void` | Clears the cached adaptation rules |
| `get_manager_profile` | `resident: Dictionary` | `Dictionary` | Builds the cognitive/personality manager profile used by policy evaluation |
| `evaluate_standardization_policy` | `resident: Dictionary, mandate: Dictionary` | `Dictionary` | Produces RIGID_SOP, BALANCED_OVERSIGHT, or AUTONOMOUS_DELEGATION |
| `evaluate_span_of_control` | `resident: Dictionary, subordinate_count: int` | `Dictionary` | Resolves effective span, overload efficiency, and mid-horizon churn |
| `evaluate_reporting_and_escalation` | `world_state: Dictionary, resident: Dictionary, mandate: Dictionary, kpis: Dictionary` | `Dictionary` | Chooses report mode and whether assistance is requested |
| `resolve_dyadic_mandate_collision` | `resident_a: Dictionary, mandate_a: Dictionary, resident_b: Dictionary, mandate_b: Dictionary` | `Dictionary` | Resolves overlapping mandates into a configured collision outcome |

### `systems/generation_telemetry.gd`

| Function | Parameters | Returns | Process |
| --- | --- | --- | --- |
| `load_baseline_config` | none | `Dictionary` | Loads stage weights and EMA alpha |
| `load_active_weights` | none | `Dictionary` | Loads persisted stage shares or seeds baseline weights |
| `compute_stage_ranges` | `weights: Dictionary = {}` | `Dictionary` | Builds cumulative 0–100% stage ranges |
| `map_stage_progress` | `ranges: Dictionary, stage_id: String, local_fraction: float` | `float` | Maps stage-local progress onto global progress |
| `record_run_durations` | `stage_durations_ms: Dictionary` | `Dictionary` | Updates persisted EMA weights from measured wall-clock duration |

### `systems/dev_authoring/city_demographics_report_model.gd`

| Function | Parameters | Returns | Process |
| --- | --- | --- | --- |
| `generate_report` | `custom_db_path: String = ""` | `Dictionary` | Compares authored expectations with living SQLite residents and household/trait distributions |

### `systems/economy/obligation_ledger.gd`

| Function | Parameters | Returns | Process |
| --- | --- | --- | --- |
| `parse_scoped_entity` | `scoped_ref: String` | `Dictionary` | Validates and parses `SCOPE:ID` entity references |
| `format_scoped_entity` | `scope: String, id: String` | `String` | Builds a canonical scoped entity reference |
| `create_obligation` | `params: Dictionary` | `int` | Inserts an active obligation into SQLite |
| `get_obligation` | `obligation_id: int` | `Dictionary` | Reads one obligation row |
| `get_obligations_for_entity` | `scoped_ref: String, role: String = "ANY", status_filter: String = "ACTIVE"` | `Array` | Queries obligations by entity, role, and status |
| `adjust_obligation_balance` | `obligation_id: int, delta: float, current_day: int, auto_settle_zero: bool = true` | `Dictionary` | Applies a balance change and optionally marks zero balance settled |
| `get_settlement_rail_config` | `rail_code: String, current_year: int` | `Dictionary` | Resolves an era-valid rail from the active civic hierarchy |
| `initiate_settlement` | `obligation_id: int, payer_ref: String, payee_ref: String, amount: float, rail_code: String, initiated_day: int, presented_day: int = -1, drawer_bank_org_id: String = ""` | `Dictionary` | Settles immediately or creates pending clearance |
| `dispatch_mail` | `params: Dictionary` | `Dictionary` | Creates postal/electronic mail using era and working-day rules |
| `process_daily_tick` | `current_sim_day: int` | `Dictionary` | Delivers mail, clears settlements, accrues balances, and reports overdue obligations |
| `process_verb_impact` | `world_state: Dictionary, directive: Dictionary, impact_cfg: Dictionary` | `Dictionary` | Applies `CREATE_OBLIGATION` and `SETTLE_OBLIGATION` impact models |
| `_resolve_directive_entity_ref` | `directive: Dictionary, impact_cfg: Dictionary, role_key: String, fallback_directive_key: String, default_scope: String` | `String` | Resolves explicit or scoped directive entities |

## Calendar and persistence services

### `systems/calendar_helper.gd`

| Function | Parameters | Returns | Process |
| --- | --- | --- | --- |
| `initialize` | `temporal_config: Dictionary` | `void` | Loads temporal anchors and civic holiday rules |
| `get_epoch_date` | none | `String` | Returns the configured epoch date |
| `get_simulation_start_day` | none | `int` | Returns the start date's epoch offset |
| `get_days_per_tick` | none | `int` | Returns the configured week/tick span |
| `get_jurisdiction_id` | none | `String` | Returns the active civic jurisdiction |
| `tick_to_day` | `tick: int` | `int` | Converts a tick to an epoch day |
| `day_to_week` | `day_offset: int` | `int` | Converts an epoch day to a one-based simulation week |
| `day_of_week` | `day_offset: int` | `int` | Returns ISO weekday 1-7 |
| `crosses_week_boundary` | `current_day: int, advance_days: int` | `bool` | Detects a week boundary crossing |
| `is_working_day` | `day_offset: int, mode: String = "POSTAL"` | `bool` | Tests postal or banking availability |
| `get_holiday_id` | `day_offset: int, mode: String = "POSTAL"` | `String` | Returns the active holiday token, or empty |
| `add_working_days` | `start_day: int, working_days: int, mode: String = "BANKING"` | `int` | Advances by working days |
| `next_valid_delivery_day` | `arrival_day: int` | `int` | Moves an arrival to a postal working day |
| `day_to_year` | `day_offset: int` | `int` | Resolves the calendar year |
| `day_to_calendar_date` | `day_offset: int` | `String` | Formats a human-readable date |
| `format_day_localized` | `day_offset: int` | `String` | Formats a translated date |
| `get_current_sim_day` | `world_state: Dictionary = {}` | `int` | Resolves the current simulation day from explicit state, mounted state, or SQLite metadata |
| `get_month_grid_meta` | `base_day_offset: int, month_offset: int = 0` | `Dictionary` | Returns month title and grid bounds for diary/calendar presentation |

Private holiday and Gregorian conversion helpers remain implementation
details; their current names are `_load_jurisdiction_calendar_rules`,
`_get_holidays_for_year`, `_apply_observed_rule`,
`_compute_easter_sunday_offset`, `_compute_nth_weekday_offset`,
`_compute_last_weekday_offset`, `_compute_equinox_day_of_month`,
`_parse_iso_ymd`, `_ymd_to_day_offset`, `_day_offset_to_ymd`,
`_gregorian_to_jdn`, `_jdn_to_gregorian`, and
`_days_in_gregorian_month`.

## Action pipeline and discovery

### `systems/action_pipeline/action_pipeline_runner.gd`

| Function | Parameters | Returns | Process |
| --- | --- | --- | --- |
| `run_action_pipeline` | `world_state: Dictionary, directive: Dictionary, verb_def: Dictionary, _impacts_dir: String = ""` | `Dictionary` | Executes an ordered declarative verb pipeline |
| `_dispatch_primitive` | `world_state: Dictionary, directive: Dictionary, step_def: Dictionary` | `Dictionary` | Resolves one primitive step and delegates by registered token |

### `systems/action_pipeline/action_pipeline_helpers.gd`

| Function | Parameters | Returns | Process |
| --- | --- | --- | --- |
| `normalize_entity_key` | `raw_id: Variant` | `Variant` | Normalizes a scalar or scoped entity identifier |
| `resolve_actor_id` | `directive: Dictionary` | `Variant` | Resolves the actor from canonical directive keys |
| `resolve_param_value` | `raw_val: Variant, directive: Dictionary, _world_state: Dictionary` | `Variant` | Resolves literals and directive/entity references |
| `evaluate_commodity_gate` | `world_state: Dictionary, entity_id: Variant, commodity_token: String, required_qty: float, op: String = ">="` | `bool` | Checks an inventory quantity against an operator |
| `get_entity_inventory` | `world_state: Dictionary, entity_id: Variant` | `Dictionary` | Reads an entity inventory pool |
| `mutate_inventory_pool` | `world_state: Dictionary, entity_id: Variant, item_id: String, delta: float` | `void` | Adds or removes inventory in canonical state |
| `load_and_dispatch_profile` | `world_state: Dictionary, target_id: String, path: String` | `void` | Loads a JSON impact profile and dispatches it from primitive execution |

### `systems/action_pipeline/action_primitives.gd`

| Function | Parameters | Returns | Process |
| --- | --- | --- | --- |
| `register_primitive` | `token: String, fn: Callable` | `void` | Registers a reusable primitive implementation |
| `dispatch` | `primitive_token: String, world_state: Dictionary, directive: Dictionary, params: Dictionary, step_id: String` | `Dictionary` | Dispatches a primitive by token |
| `execute_require` | `world_state: Dictionary, directive: Dictionary, params: Dictionary, step_id: String` | `Dictionary` | Evaluates a requirement gate |
| `execute_move_actor` | `world_state: Dictionary, directive: Dictionary, params: Dictionary, step_id: String` | `Dictionary` | Moves an actor or marks a movement event |
| `execute_transfer_item` | `world_state: Dictionary, directive: Dictionary, params: Dictionary, step_id: String` | `Dictionary` | Transfers inventory between pools |
| `execute_deduct_item` | `world_state: Dictionary, directive: Dictionary, params: Dictionary, step_id: String` | `Dictionary` | Deducts inventory from a pool |
| `execute_credit_item` | `world_state: Dictionary, directive: Dictionary, params: Dictionary, step_id: String` | `Dictionary` | Credits inventory to a pool |

### `systems/file_system_crawler.gd`

| Function | Parameters | Returns | Process |
| --- | --- | --- | --- |
| `find_files_recursive` | `root_path: String, filter_name: String = "", extension: String = ""` | `Array[String]` | Recursively finds matching runtime assets or scripts |

### `systems/economy/diary_agenda_builder.gd`

| Function | Parameters | Returns | Process |
| --- | --- | --- | --- |
| `build_calendar_payload` | `ws: Dictionary, current_day: int, payload: Dictionary = {}` | `Dictionary` | Builds the perception-scoped month grid and selected-day agenda |
| `_extract_crew_ids` | `ws: Dictionary` | `Array[String]` | Finds active crew resident IDs for linked event and obligation queries |
| `_resolve_location_label` | `districts: Dictionary, loc_id: String` | `String` | Resolves a localized district label for an agenda item |

The builder is the diary's model/presenter boundary. It reads event and
obligation data through typed services and returns data ready for the generated
view; `CalendarNavigator` does not query SQLite.

### `systems/economy/org_record_ledger.gd`

| Function | Parameters | Returns | Process |
| --- | --- | --- | --- |
| `record_slip` | `org_id: String, slip: Dictionary, current_day: int, storage_establishment_id: int = 0, status: String = "PENDING", filing_domain: String = "", scope_type: String = "", scope_id: String = ""` | `int` | Inserts a pending or filed organizational record and returns its record ID |
| `file_record` | `record_id: int, filing_domain: String, scope_type: String, scope_id: String, current_day: int` | `bool` | Files an existing pending record into a domain and scope |
| `dispose_record` | `record_id: int, method: String, current_day: int` | `bool` | Applies a soft-disposal status to a record |
| `purge_records_older_than` | `org_id: String, cutoff_day: int, method: String, current_day: int, filing_domain: String = ""` | `bool` | Soft-disposes eligible organizational records before a cutoff |
| `convert_storage_medium` | `org_id: String, target_medium: String, volume_per_record: float, storage_establishment_id: int = 0` | `bool` | Changes storage metadata and archives filed records |
| `get_pending_slips` | `org_id: String` | `Array[Dictionary]` | Hydrates pending inbox slips for one organization |
| `get_filed_inscriptions` | `org_id: String, filing_domain: String, scope_id: String = "", sim_day: int = -1, author_resident_id: int = 0` | `Array[Dictionary]` | Queries filed/archived records for a view scope |
| `get_premises_storage_summary` | `storage_establishment_id: int` | `Dictionary` | Totals stored record count, volume, and evidence weight |
| `seize_premises_records` | `storage_establishment_id: int, current_day: int, include_binned: bool = false` | `Array[Dictionary]` | Marks records at a premises as seized and returns their summaries |

### `systems/db_manager.gd`

| Function | Parameters | Returns | Process |
| --- | --- | --- | --- |
| `initialize_database` | `reset_existing: bool = false, custom_path: String = ""` | `bool` | Opens SQLite and creates the society schema |
| `populate_core_system_labels` | `custom_labels_path: String = ""` | `void` | Loads the manifest `db_labels` dictionary and matching active-flavour label overlays |
| `get_label_id` | `domain: String, code: String` | `int` | Resolves a cached label |
| `query_rows` | `sql: String` | `Array` | Executes a read query |
| `execute_batch` | `sql_statements: Array[String]` | `bool` | Executes a transaction batch |
| `is_society_populated` | `expected_seed: String = ""` | `bool` | Checks population and optional seed |
| `set_metadata` | `key: String, value: String` | `void` | Stores metadata |
| `get_metadata` | `key: String, default_value: String = ""` | `String` | Reads metadata |
| `record_active_seed` | `seed_id: String` | `void` | Records the active seed |
| `close_database` | none | `void` | Closes SQLite |
| `is_database_open` | none | `bool` | Reports connection state |

## Society queries and auditing

### `systems/society_queries.gd`

| Function group | Functions |
| --- | --- |
| Dockets and profiles | `get_establishment_docket(estab_id: int, current_sim_day: int = 0, player_context: Dictionary = {}) -> Dictionary`; `get_known_contacts_for_crew(player_context: Dictionary, current_sim_day: int = 29219) -> Array[Dictionary]`; `get_establishment_headcount(estab_id: int) -> int`; `get_resident_profile(resident_id: int, current_sim_day: int = 29219) -> Dictionary` |
| Family and crew hierarchy | `get_crew_social_and_kinship_hierarchy(player_context: Dictionary, current_sim_day: int = 0) -> Dictionary`; `get_crew_family_bible(player_context: Dictionary, current_sim_day: int = 0) -> Dictionary`; `get_subject_family_tree(subject_resident_id: int, player_context: Dictionary, current_sim_day: int = 0) -> Dictionary` |
| Generation and contracts | `ensure_household_kinship_edges(household_id: int, sim_start_day: int = 29219) -> void`; `find_kinship_crew_candidates(district_id: String, min_age: int = 18, max_age: int = 26, current_sim_day: int = 29219) -> Array`; `bind_crew_contracts_and_activate(bindings: Array) -> bool`; `get_resident_direct_contacts_and_anchors(resident_id: int) -> Array[Dictionary]` |
| Intelligence and spatial reads | `resolve_intel_share_targets(share_scope: String, subject_id: String) -> Array[Dictionary]`; `get_district_establishment_ids(district_id: String, include_residential: bool = true) -> Array[int]`; `get_commercial_establishments_within_radius(world_state: Dictionary, district_id: String, radius_m: float) -> Array[Dictionary]` |
| District reads | `get_district_census(district_id: String) -> Dictionary`; `get_district_establishments(district_id: String) -> Array` |
| Audit reads | `get_audit_entity_counts(db = DBManager) -> Array`; `get_audit_district_distribution(db = DBManager) -> Array`; `get_audit_borough_distribution(db = DBManager) -> Array`; `get_audit_establishment_categories(db = DBManager) -> Array`; `get_audit_employment_classes(db = DBManager) -> Array`; `get_audit_social_degree(db = DBManager) -> Array`; `get_audit_integrity_checks(db = DBManager) -> Array`; `get_audit_district_capacity(db = DBManager) -> Array`; `get_audit_labor_vacancies(db = DBManager) -> Array`; `get_audit_labor_by_sector(db = DBManager) -> Array` |

`_resolve_crew_intel_sets(player_context: Dictionary) -> Dictionary` is a
private helper shared by crew-contact, family-tree, and other
intelligence-scoped query paths.

### `systems/city_auditor.gd`

`_init() -> void`, `_run_as_script() -> void`,
`audit_city(world_state: Dictionary, db_manager) -> Dictionary`,
`audit_and_save(world_state: Dictionary, db_manager, output_path: String = "") -> Dictionary`,
`to_markdown(report: Dictionary) -> String`,
`_audit_world_state(report: Dictionary, world_state: Dictionary) -> void`, and
`_audit_database(report: Dictionary, db_manager) -> void` implement the audit
process. Formatting helpers are `_audit_district_distribution`,
`_audit_borough_distribution`, `_metric`, `_add_check`, `_add_error`,
`_add_warning`, `_append_section`, `_append_metrics`,
`_append_distributions`, and `_append_checks`.

## Feedback and intelligence

### `systems/target_domain_registry.gd`

`clear_cache()`, `register_scope_definition(...)`, and
`register_domain_resolver(...)` manage test or runtime extensions.
`get_verb_scope_definition(...)`, `get_allowed_scopes(...)`, and
`get_target_categories(...)` expose authored scope metadata.
`resolve_domain(...)` and `resolve_targets(...)` return normalized candidates
from the mounted resolver scripts.

### `systems/target_resolvers/`

`resolver_calendar_event.gd` resolves upcoming or active visible calendar
events; `resolver_instrument.gd` resolves delivered mail instruments for crew
and controlled establishments. Both are read-only candidate providers and
return composer-ready dictionaries.

### `systems/operations_controller.gd`

`initialize_commands(force_reload: bool = false) -> void`,
`dispatch_ui_command(command: UIActionCommandScript, view_host: ViewHost, context_refs: Dictionary = {}) -> void`,
`refresh_domain_view(domain_key: String, view_host: ViewHost, payload: Dictionary = {}) -> void`,
`execute_staged_cycle(staged_orders: Array, view_host: ViewHost = null) -> Dictionary`,
and `hydrate_pending_slips(view_host: ViewHost) -> void` are the public process
entry points. UI-specific routing and projection live in the disk-scanned
handlers under `systems/ui_commands/`; pending organizational records are
hydrated after the desk inbox is mounted.

### `systems/ui_commands/cmd_cycle_planner_operative.gd`

| Function | Parameters | Returns | Process |
| --- | --- | --- | --- |
| `execute` | `_payload: Dictionary, view_host: ViewHost, _context_refs: Dictionary = {}` | `void` | Cycles the action planner between sorted active operatives and the all-operatives queue view |

### `systems/ui_commands/cmd_toggle_return_to_base.gd`

| Function | Parameters | Returns | Process |
| --- | --- | --- | --- |
| `execute` | `_payload: Dictionary, view_host: ViewHost, _context_refs: Dictionary = {}` | `void` | Toggles `auto_return_to_base` on the selected canonical crew resident and refreshes planner data |

### `systems/ui_commands/cmd_operative_detail.gd`

`execute(payload: Dictionary, view_host: ViewHost, _context_refs: Dictionary = {})`
routes active crew residents to the `OPERATIVE_DOSSIER` projection with
operational status, inventory, and filed `ROSTER` inscriptions; non-crew
residents route to their home residential docket.

### Diary and record-filing UI commands

| File | Function | Parameters | Returns | Process |
| --- | --- | --- | --- | --- |
| `cmd_open_diary.gd` | `execute` | `payload: Dictionary, view_host: ViewHost, _context_refs: Dictionary = {}` | `void` | Binds the calendar payload, dispatch counters, and selected-day diary inscriptions |
| `cmd_diary_select_date.gd` | `execute` | `payload: Dictionary, view_host: ViewHost, context_refs: Dictionary = {}` | `void` | Delegates date changes to `cmd_open_diary` without switching domains |
| `cmd_file_slip.gd` | `execute` | `payload: Dictionary, view_host: ViewHost, _context_refs: Dictionary = {}` | `void` | Files a pending record or inserts a directly filed slip and inscribes its domain |
| `cmd_discard_slip.gd` | `execute` | `payload: Dictionary, _view_host: ViewHost, _context_refs: Dictionary = {}` | `void` | Marks a persisted inbox record `DISCARDED` using `BINNED` |
| `cmd_open_dossier.gd` | `execute` | `payload: Dictionary, view_host: ViewHost, _context_refs: Dictionary = {}` | `void` | Binds the perceived district view and district-scoped filed inscriptions |
| `cmd_open_finance.gd` | `execute` | `_payload: Dictionary, view_host: ViewHost, _context_refs: Dictionary = {}` | `void` | Binds cashbook values and finance-domain filed inscriptions |
| `cmd_open_family_bible.gd` | `execute` | `payload: Dictionary, view_host: ViewHost, _context_refs: Dictionary = {}` | `void` | Resolves a subject resident and binds `get_subject_family_tree()` output |

### `systems/ui_commands/cmd_save_standing_order.gd`

| Function | Parameters | Returns | Process |
| --- | --- | --- | --- |
| `execute` | `payload: Dictionary, view_host: ViewHost, _context_refs: Dictionary = {}` | `void` | Saves selected staged directives for one numeric resident as a SQLite standing order and stamps the resident flag in `world_state` |

The command defaults to `DAILY` cadence and accepts an authored title,
cadence rule, operative ID, and selected directives. It removes presentation
only fields before serializing `steps_json`.

### `systems/ui_commands/cmd_pause_standing_orders.gd`

| Function | Parameters | Returns | Process |
| --- | --- | --- | --- |
| `execute` | `payload: Dictionary, view_host: ViewHost, _context_refs: Dictionary = {}` | `void` | Dispatches `PAUSE_STANDING_ORDERS` for the selected numeric operative |

The command rejects no selected operative or a non-numeric operative ID and
reports success/failure through the diary domain.

### `systems/multilayer_info_loop/intel_manager.gd`

`reset_cache() -> void`, `get_rules(rules_module: String = DEFAULT_RULES_MODULE) -> Dictionary`,
`get_role_clearance(role_code: String, clearance_field: String = "intel_clearance", fallback: float = 0.35) -> float`,
`get_direct_score(...) -> float`, `get_effective_score(...) -> float`,
`get_collective_score(...) -> float`, `apply_effort_impulse(...) -> float`,
`transfer_intel(...) -> float`, `resolve_disclosure_tier(disclosure_level: float, rules_module: String = DEFAULT_RULES_MODULE) -> Dictionary`,
`share_actor_intel_with_org(world_state: Dictionary, actor_id: String, org_id: String, share_scope: String, subject_id: String = "", disclosure_level: float = -1.0, context: Dictionary = {}, rules_module: String = DEFAULT_RULES_MODULE, metric_id: String = DEFAULT_METRIC_ID) -> Dictionary`,
`process_verb_impact(world_state: Dictionary, impact_params: Dictionary, cfg: Dictionary) -> Dictionary`,
`is_entity_known(score: float, target_scope: String, rules_module: String = DEFAULT_RULES_MODULE) -> bool`,
`get_exposed_fields(score: float, target_scope: String, rules_module: String = DEFAULT_RULES_MODULE) -> Array[String]`,
`is_field_exposed(score: float, target_scope: String, field_name: String, rules_module: String = DEFAULT_RULES_MODULE) -> bool`,
`attenuate_fuzz(base_fuzz: float, error_floor: float, score: float, rules_module: String = DEFAULT_RULES_MODULE) -> float`,
and `project_record(raw_record: Dictionary, score: float, target_scope: String, rules_module: String = DEFAULT_RULES_MODULE) -> Dictionary`
form the public intelligence pipeline. `_write_score_fallback(...)` is the
private persistence fallback helper.

## Verification

The live obligation contract is verified by
`tests/test_live_obligation_verbs.gd`: failed co-location, creation,
partial collection, multi-day clearing, and commodity settlement. The audit
contract is verified through `CityAuditor` and the typed audit methods in
`SocietyQueries`.

## Transport and route planning

### `systems/spatial_route_planner.gd`

| Function | Parameters | Returns | Process |
| --- | --- | --- | --- |
| `ensure_transit_stops` | `world_state: Dictionary` | `void` | Lazily ensures the generated stop registry exists |
| `deploy_transit_stops` | `world_state: Dictionary` | `Dictionary` | Loads mode rules, builds the city graph, and places deterministic stops |
| `plan_route` | `world_state: Dictionary, origin_district_id: String, dest_district_id: String, options: Dictionary = {}` | `Dictionary` | Selects a service, applies era/item/cash gates, and returns a complete route plan |
| `build_spatial_graph` | `world_state: Dictionary, modes_cfg: Dictionary` | `Dictionary` | Builds district anchors, junctions, road edges, access links, and adjacency |

The route planner's private contract is split into `_build_multileg_plan()`
for direct or stop-based journeys, `_evaluate_service_leg()` for per-service
fare/time/fatigue calculation, `_finalize_plan_totals()` for aggregate route
fields, `_run_astar()` for policy-weighted graph search, and stop/actor
resolution helpers.

### `systems/action_pipeline/action_primitives.gd`

`execute_move_actor()` validates the actor and destination, calls
`SpatialRoutePlanner.plan_route()`, stores the returned plan in directive
context, and changes `current_district_id` only on success. A failed route is
returned as an explicit failure and does not partially move the actor.

### `systems/commodity_manager.gd`

`load_hierarchical_transports(root_dir_path: String) -> Dictionary` scans
transport directories for `transport_profile.json` leaves. Transport impact
folders are read as part of the service profile's `TRAVEL` activations; they
are not treated as ordinary flat commodity items.

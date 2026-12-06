# Business Rules Configuration

`data_modules/core/business_rules.cfg` is the active, game-owned runtime
configuration file. The section tables below describe the current checked-in
values and the consuming code's supported entries. Keep scenario module
registration in the selected JSON manifest rather than adding unregistered
paths here.

## `[catalogs]`

| Key | Current value | Controls and valid entries |
|---|---|---|
| `commodities_root` | `res://data_modules/core/commodities/` | Root scanned for commodity definitions. Must be a valid `res://` directory. |
| `recipes_root` | `res://data_modules/core/recipes/` | Root scanned for recipe definitions. Must be a valid `res://` directory. |
| `transports_root` | `res://data_modules/core/commodities/services/transport/` | Root scanned for transport profiles. Must be a valid `res://` directory. |

These are required and non-empty during fresh-state initialization.

## `[city_generation]`

| Key | Current value | Controls and valid entries |
|---|---|---|
| `pipeline_mode` | `REWORKED_DEFERRED_INDEX` | Selects `REWORKED_DEFERRED_INDEX` or the retained `LEGACY_ORDER` pipeline. |
| `defer_secondary_indexes` | `true` | Defers selected SQLite indexes until explicit waves when the reworked pipeline is active. Boolean. |
| `district_batch_size` | `25` | Districts processed per generation batch. Integer is clamped to at least `1`. |
| `sql_flush_batch_size` | `1000` | Buffered SQL statements per transaction flush. Integer is clamped to at least `50`. |
| `household_flush_batch_size` | `250` | Household hydration flush size. Current hydrator clamps to at least `25`. |
| `stage_order` | See below | Ordered stage IDs for `REWORKED_DEFERRED_INDEX`; unknown entries fail in that mode. Keep the current dependency-safe sequence. |

Current `stage_order`:

```text
DISTRICTS_AND_CIVICS
RESIDENTIAL_AND_HOUSEHOLDS
INDEX_WAVE_HOUSEHOLDS_RESIDENTS
COMMERCIAL_INDUSTRIAL_AND_SLOTS
INDEX_WAVE_ESTABS_SLOTS
ALLOCATE_ROLES_AND_HOUSING
SOCIAL_AND_DUNBAR
INDEX_WAVE_REMAINING
```

An empty stage array and unknown stage IDs fail generation. The ordered list is
not a freely reorderable set: each stage consumes state created by earlier
stages. This list is used only by `REWORKED_DEFERRED_INDEX`; `LEGACY_ORDER`
uses its own fixed sequence and does not execute these configured stages or
their explicit index waves. The two paths are still selectable, so the flow
pages describe the configured reworked path unless they explicitly identify
the legacy alternative.

## `[generation_pacing]`

| Key | Current value | Controls and valid entries |
|---|---:|---|
| `ema_alpha` | `0.35` | Smoothing factor for measured generation-stage durations; clamped to `0.01..1.0`. |
| `weight_streets` | `0.18` | Baseline share for `STREETS`. |
| `weight_districts` | `0.03` | Baseline share for `DISTRICTS`. |
| `weight_society_premises` | `0.16` | Baseline share for `SOCIETY_PREMISES`. |
| `weight_society_citizens` | `0.44` | Baseline share for `SOCIETY_CITIZENS`. |
| `weight_society_dunbar` | `0.12` | Baseline share for `SOCIETY_DUNBAR`. |
| `weight_roster` | `0.03` | Baseline share for `ROSTER`. |
| `weight_save` | `0.04` | Baseline share for `SAVE`. |

Weights must be numeric and positive; the loader floors them above zero and
normalizes them to progress percentages. Measured values are persisted to
`user://gen_telemetry.json`.

## `[labor_market]`

Each key is configured as `false`; only `enable_commute_distances` currently
has a runtime consumer. The other two are present in the config but are not
currently read by the labor-market code.

| Key | Controls |
|---|---|
| `enable_archetype_unemployment` | Intended to toggle archetype/demographic unemployment rolls; not currently wired to runtime behavior. |
| `enable_commute_distances` | When enabled, apply commute-distance decay to job matching. |
| `enable_category_restricted_hunting` | Intended to restrict worker job search to commercial/industrial slots; not currently wired to runtime behavior. |

## `[map_layout]`

| Key | Current value | Controls and valid entries |
|---|---:|---|
| `default_city_radius` | `14` | Default radial city size when no positive city radius is supplied; `CustomCityConfiguration` exports a `3..40` editor range. |
| `default_radial_jitter` | `0.35` | Default boundary variation; editor range is `0.0..1.0`. |
| `enable_building_spawning` | `false` | Enables visual building spawning; when false, building configuration validation is bypassed. Boolean. |
| `spawn_local_government` | `true` | Enables/disables the local-government civic anchor. Boolean. |
| `spawn_hospital` | `true` | Enables/disables the hospital civic anchor. Boolean. |
| `spawn_university` | `true` | Enables/disables the university civic anchor. Boolean. |
| `boundary_noise_scale` | `15.0` | Noise frequency used for the city boundary. Numeric. |
| `zoning_noise_scale` | `8.0` | Noise frequency used for zoning distribution. Numeric. |
| `core_distance_tolerance` | `0.08` | Reserved tolerance value in the current config; no active runtime read is present. |

The three civic toggles are copied to the city-configuration resource. The two
noise scales affect layout generation. The `city_radius` and jitter inspector
ranges are editor constraints, not a general validation layer for arbitrary
config edits.

## `[society]`

| Key | Current value | Controls and valid entries |
|---|---|---|
| `manifest_path` | `res://data_modules/core/spatial/society/society_manifest_na_1970_2000.json` | Base scenario manifest file. Must exist and contain a `modules` dictionary whose registered paths exist. |
| `default_db_path` | `user://game_society.db` | Default SQLite location when a save-specific database path is not supplied. Must be a usable Godot path. |
| `default_era` | `core_era` | Default era slug; `core` or an empty value means no non-core era. The directory must contain `era_manifest.json`. |
| `default_flavour` | `core_flavour` | Default flavour slug; `core` or an empty value means no non-core flavour. The directory must contain `flavour_manifest.json`. |

The base manifest is the source of registered society modules. The current
defaults select `core_era` and `core_flavour`; those layers can replace or
overlay the registrations in core -> era -> flavour order. The active chain
supports at most one era and one flavour. See
[[Scenario-Flavour-and-Module-Loading]] for the effective module chain and
[[Data-Module-Config-Reference]] for the config-file inventory.

## `[spatial_influence]`

| Key | Current value | Controls and valid entries |
|---|---:|---|
| `radius_mode` | `DISTANCE_METERS` | The only currently implemented mode. `TRAVEL_TIME_MINUTES` is mentioned as future work, not a valid runtime mode. |
| `kinship_clan_radius_m` | `1500.0` | Spatial radius for matching extended-family relationships. Numeric metres. |
| `org_hq_commercial_radius_m` | `1500.0` | Radius for seeding commercial awareness around organization HQs. Numeric metres. |

Use non-negative distances. The kinship weaver currently applies the
distance-in-metres model.

## `[memory_priorities]`

| Key | Core value | Controls |
|---|---|---|
| `health_conditions` | `ACTIVE_KEY_ONLY` | Canonical retention tier for health-condition records. |
| `criminal_activity` | `SQLITE_BACKGROUND` | Core retention tier for criminal-activity records; the crime flavour changes this to `FINE_IN_MEMORY`. |

Values must be `FINE_IN_MEMORY`, `ACTIVE_KEY_ONLY`, or `SQLITE_BACKGROUND`.
The active era/flavour config can replace values by key.

## `[taxonomy_harvester]`

This section configures the offline `tools/sync_db_labels.gd` authoring tool.
Its required keys are `excluded_modules`, `static_core_domains`,
`map_domains`, `suffix_domains`, `scalar_fields`, `array_fields`,
`scoped_fields`, `bond_map_keys`, `bond_map_domain`, `bond_ignored_keys`,
and `ignored_scalar_values`. They define which JSON module fields yield
`(domain, code, title)` candidates and which modules/values to skip. These are
not runtime label registrations; runtime labels come from `db_labels`
modules. See [[Data-Module-JSON-Reference]] for the file shape and current
cross-module title differences.

## `[system_diagnostics]`

| Key | Current value | Controls and valid entries |
|---|---|---|
| `log_level` | `DEBUG` | Minimum logger severity: `DEBUG`, `INFO`, `WARN`, `ERROR`, or `CRITICAL`. An unknown value currently falls back to `DEBUG`. |
| `enable_file_logging` | `true` | Writes logger output to the configured log file. Boolean. |
| `enable_console_logging` | `true` | Emits logger output to the Godot console. Boolean. |
| `enable_generation_audit` | `true` | Configured audit toggle; no direct runtime read is currently present. |
| `session_log_path` | `user://session_output.log` | Output path for file logging. |
| `strict_audit_mode` | `true` | Controls whether `SystemAuditor` treats audit findings as strict failures. Boolean. |
| `enable_startup_audit` | `true` | Configured startup-audit toggle; no direct runtime read is currently present. |
| `write_audit_to_disk` | `true` | Configured audit-output toggle; no direct runtime read is currently present. |
| `strict_halt_on_error` | `true` | Configured strict-error toggle; no direct runtime read is currently present. |
| `enable_generation_progress_log` | `true` | Enables generation-ground progress logging. Boolean. |
| `ground_batch_log_interval` | `50` | Number of ground blocks between progress/yield points; positive integer. |
| `yield_per_batch` | `true` | Yields to `process_frame` between ground-generation batches. Boolean. |

`enable_file_logging`, `enable_console_logging`, and `log_level` are read by
`SystemLogger`; ground batching keys are read by `CustomCityCrafter`. Some
audit-related keys are present in the file but not currently wired to runtime
switches; changing their values does not currently change those behaviors.

## `[turn_execution]`

| Key | Current value | Controls and valid entries |
|---|---|---|
| `strict_fifo_halt_on_failure` | `true` | When true, a failed directive halts later directives for that agent's shift. Boolean. |

## Other game-owned config files

| File | Current state and role |
|---|---|
| `data_modules/core/verb_mappings.json` | Alias-to-canonical-verb dictionary consumed by `VerbRouter`. Current entries: `RESTOCK → BUY`, `MARKET → SELL`, `MANUFACTURE → MAKE`, `PROCURE → ORDER`, `SETTLE → PAY`, `UNLOAD → RECEIVE`. Keys and values are verb tokens; values must resolve to mounted verbs. |
| `data_modules/crime/flavour_rules.cfg` | Overrides `[memory_priorities] criminal_activity` to `FINE_IN_MEMORY`. Config overlays are merged by section/key; only consumers using the merged accessor see those overrides. |

Era overlays use `era_rules.cfg`; no such file is currently present in the era
modules. The loader merges it when provided.

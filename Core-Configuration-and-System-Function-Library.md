# Core Configuration and System Function Library

This page is the navigation and authoring index for core configuration and
pluggable runtime function files. Use
[[Development-Workflow]] and [[Architectural_Guardrails]] for ownership rules,
[[Data-Authoring]] for catalog conventions, and [[Systems-Reference]] for
detailed system contracts.

## Quick index

| Area | Configuration or function location | Existing guidance |
|---|---|---|
| UI commands | `systems/ui_commands/` | [[Systems-Reference]], [[UI-Contracts]] |
| Target resolvers | `systems/target_resolvers/`, `data_modules/core/verbs/*/target_scope.json` | [[Systems-Reference]], [[Standardised-Modular-Verb-System-Specification]] |
| UI compiler binders | `tools/ui_compiler/binders/` | [[UI-Compiler-Process]], [[UI-Widget-and-Binder-Reference]] |
| UI compiler widgets | `tools/ui_compiler/widgets/` | [[UI-Compiler-Process]], [[UI-Widget-and-Binder-Reference]] |
| Crew selection | `systems/society/crew_selection/`, scenario startpoints | [[Systems-Reference]], [[Society-and-Scenarios]] |
| UI views | `data_modules/core/ui_schemas/views/` | [[UI-Contracts]], [[Creating-New-UI-Elements]] |
| Stationery definitions | `data_modules/core/ui_schemas/stationary/definitions/` | [[UI-Contracts]] |
| Stationery manifests | `data_modules/core/ui_schemas/stationary/manifests/` | [[UI-Contracts]], [[Society-and-Scenarios]] |
| Themes | `data_modules/core/theme_profiles/` | [[UI-Contracts]] |
| Business rules | `data_modules/core/business_rules.cfg` | [[Business-Rules-Configuration]] |
| Verb aliases | `data_modules/core/verb_mappings.json` | [[Business-Rules-Configuration]] |
| Optional flavour modules | `data_modules/<flavour>/` | [[Scenario-Flavour-and-Module-Loading]], [[Society-and-Scenarios]] |
| Spatial data | `data_modules/core/spatial/{districts,society,transport}/` | [[Society-and-Scenarios]], [[Fog-of-War]] |
| Recipes | `data_modules/core/recipes/` | [[Developer-Authoring-Workbench]], [[Data-Authoring]] |
| Feedback | `data_modules/core/feedback/`, `data_modules/*/feedback/` | [[Actions-and-Impacts]], [[UI-Contracts]] |
| Impacts | `data_modules/core/impacts/`, `data_modules/*/impacts/` | [[Actions-and-Impacts]], [[Standardised-Modular-Verb-System-Specification]] |
| Economy | `data_modules/core/economy/` | [[Database-Schema]], [[Systems-Reference]] |
| Dialects | `data_modules/core/dialects/`, `data_modules/*/dialects/` | [[Society-and-Scenarios]] |
| Containers | `data_modules/core/containers/` | [[Developer-Authoring-Workbench]], [[Data-Authoring]] |
| Commodities | `data_modules/core/commodities/` | [[Developer-Authoring-Workbench]], [[Data-Authoring]] |

## Feature cross-reference matrix

Use this matrix to enter a feature at the right level, then follow the linked
page for the complete process. `Structure` means the `world_state`/SQLite
shape; `Catalog` means authored JSON or configuration; `UI` means the schema,
command, or generated view; `Verification` means focused headless coverage.

| Feature | Process | System/function | Catalog | Structure | UI | Verification |
|---|---|---|---|---|---|---|
| Scene setup and save/load | [[Boot-and-State-Initialization]], [[Persistence-and-Audit-Flow]] | `ScenarioManifestManager`, `SaveManager`, `DBManager` | Scenario manifest and `business_rules.cfg` | [[In-Memory-State-Reference]], [[Database-Schema]] | ShellRegistry/ViewHost | [[Testing-and-Verification]] |
| City and society generation | [[City-Generation-Flow]], [[Society-Generation-Flow]], [[Creating-a-New-Environment-City]] | `MapMenu`, `CityGeneratorLoader`, `CityGenerationController`, society passes, `CrewScoutBootstrapper` | Spatial modules and society manifest | `world_state.districts/residents`, society DB | Map menu and generation progress screen | Society/generation tests |
| Directive planning and execution | [[Directive-Execution-and-Impacts]], [[Actions-and-Impacts]] | `DirectiveComposerController`, `TargetDomainRegistry`, `VerbRouter`, `ActionPipelineRunner` | Verbs, target scopes, impacts | Directive payload, `executed_events` | Action planner schemas | Verb/action pipeline tests |
| Standing and recurring orders | [[Standing-Order-Hydration-and-Queue-Conflict]] | `StandingOrderProcessor`, `DocketManager`, `SimController` | Standing-order payloads and cadence params | `standing_orders`, resident pause stamp | Action planner/save/pause commands | `test_standing_orders_and_billy_issue.gd` |
| Organization mandates | [[Organization-Mandates-and-Management-UI]], [[Mandate-and-Managerial-AI-Cycle]], [[Systems-Reference]] | `OrgMandateManager`, `ManagerAIResolver`, management commands | `manager_adaptation_rules.json`, mandate scopes | `world_state.organizations/org_mandates`, `org_mandates` table | Navigation, management schema, four action handlers | `test_ui_pipeline_management.gd`, `test_mandates_and_manager_ai.gd` |
| Intelligence and perception | [[Intelligence-and-Perception]], [[Fog-of-War]] | `IntelManager`, `DistrictPerceptionFilter` | Fog, exposure, and impact perception | `knowledge_pools`, perception payloads | Dockets and linked views | Intelligence/perception tests |
| Economy and obligations | [[Actions-and-Impacts]], [[Database-Schema]] | `ObligationLedger`, settlement rails, impact processors | Obligation types, settlement rails, impact profiles | `obligations`, settlements, mail | Finance/diary views | Obligation and lifecycle tests |
| UI compilation | [[UI-Compiler-Process]], [[UI-Contracts]] | `UICompiler`, widget emitters, binders | View and stationary schemas, themes | Generated script contract | ViewHost/generated views | UI pipeline tests |

## Discovery and validation rules

The project uses several discovery mechanisms. Do not assume directory scanning
means every JSON file is active:

* UI commands and target resolvers are discovered from `cmd_*.gd` and resolver
  GDScript directories.
* Crew strategies are resolved dynamically from a startpoint pipeline entry.
* Widgets and binders are discovered from `emit_<TYPE>.gd` and `bind_<TYPE>.gd`.
* View schemas are found recursively when their path contains
  `ui_schemas/views/`.
* Society JSON is not generally discovered: its manifest must register a
  `res://` module path.
* Commodity, container, recipe, dialect, feedback, impact, economy, and
  stationary JSON should be passed through the relevant loader or validation
  test before use.

Use uppercase underscore IDs for catalog keys and lowercase underscore paths
and filenames. Put explanatory metadata in `_meta`; runtime loaders normally
ignore it. Required fields are enforced by their loader or test.

## Flavour module loading

The scenario manifest selected through `business_rules.cfg` defines the base
scenario; optional flavour directories add catalog, verb, impact, and feedback
content. Selected flavour slugs are saved with the game and reused when its
module chain is restored. The map menu warns that combinations are unverified,
so prefer one flavour pack per game. See
[[Scenario-Flavour-and-Module-Loading]] for discovery, merge rules, and loader
caveats.

## Runtime function folders

### `systems/ui_commands/`

These handlers implement unified UI commands. `OperationsController` recursively
finds `cmd_*.gd`, strips `cmd_` from the filename, lowercases the result, and
uses that key for dispatch. For example, `cmd_open_roster.gd` registers
`open_roster`.

Create a handler with:

```gdscript
extends RefCounted

static func execute(payload: Dictionary, view_host: ViewHost,
		context_refs: Dictionary = {}) -> void:
	# validate payload, call a controller/system, and update ViewHost
	pass
```

Keep the handler thin: validate route/payload shape, call the owning system or
controller, and mount prepared/perception-filtered data. Do not put domain
rules in the view or add ad hoc global state reads to `ViewHost`.

### `systems/target_resolvers/`

Resolvers turn a target domain or category into candidate dictionaries.
Every resolver script declares `DOMAIN_TOKEN` and may declare `ALIASES`.
The token is indexed by `TargetDomainRegistry`. Implement:

```gdscript
const DOMAIN_TOKEN := "EXAMPLE"
const ALIASES: Array[String] = ["EXAMPLE_ALIAS"]

static func resolve(target_cat: Dictionary, world_state: Dictionary,
		verb_code: String) -> Array[Dictionary]:
	# return dictionaries containing id and label/display data
	return []
```

Candidate shape is domain-specific, but the consumer commonly needs an `id`,
display text, category/subcategory fields, and route or cost metadata.
Register the domain in the verb's `target_scope.json`
`target_categories[].domain` field. Add no duplicate domain token unless the
registry is intentionally aliasing it.

### `tools/ui_compiler/widgets/`

A widget emitter file must be named `emit_<widget_type>.gd` and expose
`static func emit_build(row: Dictionary) -> Array[String]`. The filename stem
is the uppercase/lowercase-insensitive row `type`; unknown types fall back to
`TEXT_METRIC`.

Create both the widget and a binder for stateful or formatted controls. Emit
only GDScript source lines, mount the control, and store presentation state
under the row contract. Do not read world state or database data while emitting.

### `tools/ui_compiler/binders/`

A binder file must be named `bind_<widget_type>.gd` and expose
`static func emit_binding(row: Dictionary) -> Array[String]`. It emits GDScript
inside the generated `bind_data(data)` method.

The binder should read only `row.field` and normal companion properties,
handle missing/null values safely, and retain the compiler's standard
masked/empty behavior. The compiler falls back to the text-metric binder for
an unknown binder type.

### `systems/society/crew_selection/`

The base strategy extends `CrewSelectionStrategy` and implements:

```gdscript
func resolve_candidates(context: Dictionary) -> Array[int]:
	return []
```

A concrete file must be named `strategy_<lowercase_pipeline_token>.gd`. Select
it with a matching startpoint pipeline entry, for example
`{"strategy": "AFFINITY_TRIAD"}`. The pipeline runs in order until a strategy
returns exactly `target_count` resident IDs. Valid context keys include
`candidate_rows`, `unique_candidates`, `by_household`,
`relatives_by_resident`, `target_count`, and `params`.

Keep strategy scripts deterministic and pure where possible. Unknown or missing
strategy scripts warn/skip; a pipeline failure produces no partial crew.

## UI configuration

### `data_modules/core/ui_schemas/views/`

Each JSON view root is a dictionary with `_meta` and `sections`. `_meta`
normally declares `target_class` and `extends`; sections contain `rows` or
signals. Run the UI compiler after any change.

The normal row properties are `id`, `type`, `field`, `token`,
`action_signal`, `emit_args`, formatting properties, and list-specific keys
such as `label_field`, `key_field`, `route_field`, or `reorderable`.
Supported emitted types include `TEXT_METRIC`, `HEADER_BLOCK`,
`HEADER_TITLE`, `HEADER_SUBTITLE`, `BADGE_STATUS`, `BUTTON`, `ITEM_LIST`,
`LINKED_LIST`, `OPTION_DROPDOWN`, `SPIN_INPUT`, `INSCRIPTIONS_CONTAINER`,
and `CALENDAR_NAVIGATOR`. Schema aliases include `LIST` to `ITEM_LIST` and
`DROPDOWN` to `OPTION_DROPDOWN`, and `CIVIC_SUMMARY` to `LINKED_LIST`;
prefer the canonical names.

Create a new view by copying the narrowest existing schema, changing `_meta`,
section IDs, row IDs, payload fields, and localization tokens, then run:

```powershell
godot --headless --path . --script tools/ui_compiler/compile_all.gd
```

Do not hand-edit `generated/ui/`. See
[[Creating-New-UI-Elements]] and [[UI-Widget-and-Binder-Reference]].

### `stationary/definitions/`

A stationery definition is mounted by its `_meta.id` and defines dimensions,
corners, padding, shadow, header template, and named palettes. Required runtime
shape:

* `_meta.entity_type: "STATIONERY_DEFINITION"`
* `_meta.id`: uppercase stationery ID
* `dimensions`: `[width, height]`
* `padding`: number
* `shadow`: `size`, `offset`, `alpha`
* `header_template`: string such as `{title} • WK {week}`
* `palettes`: named dictionaries with `bg`, `ink`, and `title`

Create a definition as `stationary/definitions/<name>.json`, then reference its
`res://` path from a stationary manifest.

### `stationary/manifests/`

A manifest is an `INBOX_MANIFEST`, `INBOX_INTERFACE_MANIFEST`, or
`ORDER_COMPOSER_MANIFEST`. It selects a stationery definition and, for
inbox/composer UI, maps semantic palette slots such as `Slot_Action`,
`Slot_Target`, and `Slot_Scalar`.

Required identifying `_meta.manifest_type` and `id` are recommended. The
`stationery_definition` field must be a valid `res://` path. The active shell
or society manifest selects the manifest; do not hard-code a stationery profile
in a scene.

### `theme_profiles/`

Theme files are flat catalog presets loaded by scanning this directory. The
runtime loader requires at least `id`; `shell`, `display_name`, and `colors`
are normally part of a complete catalog entry.

Valid shell names are the shell archetypes used at runtime, including
`filofax`, `pocketbooks`, and `apple2`. Valid color keys are:
`binder_cover`, `binder_trim`, `page_bg`, `ruled_line`, `ink_body`,
`ink_accent`, `ink_warning`, and `ink_muted`. Values must be Godot hex colors.

Create `<profile_id>.json` and keep `id` stable. The first matching catalog
profile may become the shell default.

## Authored data catalogs

### `data_modules/core/spatial/`

The spatial folder contains:

* `districts/`: district archetypes, names, fog-of-war, and intel exposure rules.
* `society/`: building/civic/demographic definitions, job, personality,
  lexicon, and the society manifest.
* `transport/`: road/rail, mode, stop placement, and routing policy definitions.

Spatial JSON is not a single schema. Follow the root shape expected by the
module key in the active society manifest. `modules` entries are `res://`
paths; every required module must be registered explicitly. Common valid
structures include `general`, `field_access`, `demographics`, and
`spatial_indicators` for perception rules; `road_classes`, `routing_policies`,
`fallback_hierarchy`, and `modes` for transport; and manifest-keyed module
registrations for society. Preserve manifest names and add/change tests that
exercise generation and perception.

### `data_modules/core/recipes/`

A recipe profile requires `id`, `display_name`, `output_item`,
`output_yield_units`, `batch_mode`, `required_tool_category`, and `inputs`.
`inputs` maps commodity IDs to quantities. Optional impact definitions sit
beside a recipe under action/make folders.

Add a leaf folder with `recipe_profile.json` and optional
`make/<impact>.json` files. Keep the output and input IDs registered commodity
IDs. Reuse `_base.json` only for inherited defaults.

### `data_modules/core/feedback/`

Feedback JSON supplies presentation outcomes keyed by outcome code. Values are
arrays of display strings or templates, depending on the owning loader.
Malformed or unknown outcome keys should not silently decide simulation
behavior.

Add `data_modules/<variant>/feedback/<name>.json` for flavour copy or extend
the core shared outcomes only for genuinely core result codes. Mount flavour
feedback explicitly; it is not automatically loaded by core tests.

### `data_modules/core/impacts/`

Create `impacts/<metric>/profile.json`. The loader accepts a JSON dictionary;
it uses an explicit `metric_id`, or derives one from the profile folder name.
The universal sink reads `target_scope` (default `DISTRICT`), `state_field`
(default lowercase metric ID), `state_container` (default `districts`),
optional `routing_mode`, and optional bounds/tuning. Presentation-oriented
fields such as `label_token`, `format`, `telemetry_source`, and `perception`
are not required by the sink itself.

`routing_manifest.json` is the authoritative path contract. Current route keys
are `DISTRICT`, `ESTABLISHMENT`, `RESIDENT`, `EVENT`, `INVENTORY`, `KNOWLEDGE`,
`STANDINGS`, and `OPERATIONS_STAMP`. Add a matching route before mounting a
profile that needs a new scope. `SPATIAL`, `ACTOR`/`ACTOR_FALLBACK`,
`INVENTORY_LANE`, and `GLOBAL_SCALAR` are normalized by the sink; the last
normalizes to `GLOBAL`, which currently has no route and therefore does not
mutate state. `GLOBAL` is supported as an observer-scope token inside the
knowledge/standings route templates, not as a top-level route. The universal
sink owns metric mutation; impact JSON must not implement it.

The top-level `inventory` route stores metric quantities by item and lane. It
is not an establishment/resident inventory, a finance container, or a record
storage/waste ledger. See [[Actions-and-Impacts#adding-a-metric-profile]] for
the route table and [[In-Memory-State-Reference]] for the distinct physical
inventory contract. The current core `INVENTORY` profile does not select this
route because it omits `target_scope`; the sink defaults it to `DISTRICT`.
Similarly, `ACTOR_FALLBACK` profiles route to `RESIDENT`, not `staff`, even
when their descriptive `state_container` or telemetry path names `staff`.

### `data_modules/core/economy/`

Economy files currently include:

* `manager_adaptation_rules.json`: cognitive/personality defaults, standardization,
  span of control, reporting/escalation, and dyadic collision rules.
* `obligation_types.json`: era-windowed bilateral/commercial/statutory types.
* `settlement_rails.json`: settlement mechanics and rail definitions.

Obligation entries use `label_token`, `category`, `valid_from_year`,
`valid_to_year`, `allows_interest`, `allows_recurrence`, and
`default_recurrence_days` where recurrence applies. `user_creatable` controls
whether player authoring may create that class.

Change economy thresholds or rules in the owning JSON and verify the loading
system, not scene/controller constants. Use `_meta.scope` and version metadata
for complex profiles.

### `data_modules/core/dialects/`

A dialect profile requires `id`, `name`, `replacements`, and optionally
`affixes`. `replacements` maps placeholders to arrays of candidate strings;
`affixes` may contain `openers` and `closers` arrays.

Use placeholders such as `{boss}` and `{tired}` consistently and keep an
unreplaced template available for fallback. Add a dialect file and select it
through the owning scenario/actor code; dialects do not decide outcomes.

### `data_modules/core/containers/`

Container definitions represent inventory packaging. A profile has
`category: "CONTAINER"`, `accepted_phase`, `base_cost`, `capacity`, and
`tare_footprint`. `capacity` commonly has `volume_ml` or `mass_g`;
`tare_footprint` commonly has `empty_mass_g` and
`storage_footprint_per_unit`.

Create an inherited `_base.json` hierarchy plus a leaf JSON for a concrete
container, or add a standalone profile. The leaf ID must be globally unique
and the category must remain `CONTAINER`.

### `data_modules/core/commodities/`

Commodity profiles may use `_base.json` inheritance and leaf
`item_profile.json`, standalone leaf JSON, or legacy flat JSON. Runtime merge
behavior is deep-merge; child impacts sharing a metric replace inherited impact
values while other metrics append.

Common fields are `id`, `display_name`, `category`, `base_cost`, `unit_type`,
tags, storage/decay properties, and action impact subdirectories such as
`buy/`, `sell/`, or `make/`. Categories include consumables, durables,
services, and other registered core categories. A leaf must not rely on a
parent inheritance chain for an ID that is not intentionally inherited.

Create or resume a commodity with
[[Developer-Authoring-Workbench]], or add it manually in the narrowest
category folder with an `_base.json` parent and concrete leaf profile. Verify
by loading and running the catalog validator.

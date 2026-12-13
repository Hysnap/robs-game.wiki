# Tools and Tests Reference

## Authoring tools

### UI compiler

`tools/ui_compiler/` consumes view schemas from
`data_modules/core/ui_schemas/views/` and emits generated scripts under
`generated/ui/`.

Detailed guidance is split across [[UI-Compiler-Process]],
[[UI-Widget-and-Binder-Reference]], and [[Creating-New-UI-Elements]].

| Path | Responsibility |
|---|---|
| `tools/ui_compiler/compile_all.gd` | Headless entry point that compiles every configured view schema |
| `tools/ui_compiler/ui_compiler.gd` | Reads schemas, emits controls/binders, validates output, and syncs localization tokens |
| `tools/ui_compiler/widget_emitters.gd` | Dispatches widget generation |
| `tools/ui_compiler/binder_emitters.gd` | Dispatches payload-binding generation and runtime assertions |
| `tools/ui_compiler/widgets/` | Emitters for headers, buttons, lists, linked lists, metrics, inputs, and inscriptions |
| `tools/ui_compiler/binders/` | Binders for headers, lists, linked lists, metrics, and inputs |

Run it from the repository root:

```powershell
godot --headless --path . --script res://tools/ui_compiler/compile_all.gd
```

Generated files are compiler output. Change the source schema or localization
source, then regenerate; do not edit `generated/ui/` directly.

### Database-label synchronization

`tools/sync_db_labels.gd` harvests taxonomies from registered JSON modules,
normalizes and sorts the active `db_labels` files, adds missing matching
`UI_<DOMAIN>_<CODE>` keys to `ui_strings.csv`, and warns about labels no longer
referenced by the selected modules. Warnings do not delete labels.

Run it from the repository root; the default target is the core labels file:

```powershell
godot --headless --path . --script res://tools/sync_db_labels.gd
```

To include era and flavour layers while harvesting, pass `--era=<slug>` and/or
`--flavours=<slug>` after `--`. `--flavours` accepts a comma-separated list,
while the loader still mounts at most one era and one flavour. To write the
synchronized labels to a target layer, use `--target-era=<slug>`,
`--target-flavour=<slug>`, or `--target-layer=<slug>`:

```powershell
godot --headless --path . --script res://tools/sync_db_labels.gd -- --flavours=crime --target-flavour=crime
```

## Test dependency map

All tests are executable headless scripts under `tests/`. An assertion failure,
parser error, missing asset, or unexpected audit error is a regression. Tests
that construct malformed fixtures intentionally expect the validator to reject
them.

| Test | Primary contract |
|---|---|
| `test_action_primitives_pipeline.gd` | Primitive registry and declarative pipeline execution |
| `test_all_verb_form_layouts.gd` | Directive composer form coverage for registered verbs |
| `test_bridge_orchestration.gd` | Unified `UIActionCommand` routing between `ViewHost` and `OperationsController` |
| `test_calendar_sync.gd` | Calendar conversion, week boundaries, and long-run date stability |
| `test_catalog_validator.gd` | Catalog, recipe, impact, and manifest integrity |
| `test_commodity_debug_toggle.gd` | Venue commodity availability and debug rules |
| `test_container_decay_pipeline.gd` | Container taxonomy, tare, decay, and spoiled output |
| `test_crew_scout_bootstrapper.gd` | Starting crew selection, binding, and activation |
| `test_demographic_fuzzing.gd` | Perception masking, fuzzing, home turf, and stale intelligence |
| `test_crew_intel_and_fow.gd` | Crew knowledge updates, clearance, and fog-of-war projection |
| `test_dev_authoring_backend.gd` | Workbench validation, WIP/live gates, and source writers |
| `test_directive_composer.gd` | Target, location, contact, estimate, and directive contracts |
| `test_impact_routing_and_standings.gd` | Metric route mounting, pairwise standings, observer inheritance, and resident-only impact routing |
| `test_crime_routes_and_timeline.gd` | Crime route overlays, shared routes, day-queue spillover, and witness-filtered feedback |
| `test_operational_time_capacity.gd` | Operational-time modifiers, resident capacity, overcommitment, fatigue fallout, and reset behavior |
| `test_intel_saturation_engine.gd` | Saturating score curves, bounds, and threshold exposure |
| `test_life_cycle_processor.gd` | Monthly scheduling and daily resolution for births, deaths, illnesses, recovery, memory priorities, and diary visibility |
| `test_full_system_audit.gd` | Cross-system catalogs, taxonomies, SQLite, and generated-world health |
| `test_game_lifecycle_persistence.gd` | Generation, turn timing, save/load, and SQLite continuity |
| `test_hierarchy_audit.gd` | Catalog inheritance and property hierarchy |
| `test_job_slots_allocation.gd` | Worker eligibility, education, commute, and capacity |
| `test_manifest_loader.gd` | Active manifest registration, caching, and explicit load failures |
| `test_save_slots.gd` | Slot creation, snapshots, enumeration, and latest-slot selection |
| `test_social_network.gd` | Deterministic relationship graph generation |
| `test_society_factory.gd` | Deterministic generated test-world fixtures |
| `test_spatial_demand_resolver.gd` | Catchments, anchors, eligibility, and commute matching |
| `test_staff_cognition_docket.gd` | Runnable staff task selection and shift reporting |
| `test_generation_telemetry.gd` | Generation-stage ranges, normalized EMA weights, and persisted telemetry samples |
| `test_standing_orders_and_billy_issue.gd` | Standing-order cadence, exact-day pause, planning-fat queue resolution, and Billy/managerial escalation outcomes |
| `test_mandates_and_manager_ai.gd` | Four-axis mandates, OCEAN policy, intervention authorization, dyadic collisions, staggered horizons, and ARMS_LENGTH reconciliation |
| `test_ui_pipeline_cashbook.gd` | Generated cashbook view contract |
| `test_ui_pipeline_diary.gd` | Generated diary view contract |
| `test_ui_pipeline_nav.gd` | Generated navigation view contract |
| `test_ui_pipeline_residential.gd` | Generated residential view contract |
| `test_ui_pipeline_roster.gd` | Generated roster view and crew payload contract |
| `test_ui_compiler.gd` | Schema compilation, generated script loading, and localization synchronization |
| `test_ui_preview.gd` | Generated UI preview instantiation and presentation smoke checks |
| `test_verbs_feedback_integration.gd` | Verb results, impact mutation, and presentation-neutral feedback |
| `test_verb_router_declarative.gd` | Declarative verb discovery, dispatch, and fail-loud gates |
| `test_live_*_verb_definition.gd` | Individual live `verb_definition.json` contracts |
| `test_sticky_order_pad_layout.gd` | Sticky order-pad layout and composer wiring |

Run an individual test with:

```powershell
godot --headless --path . --script res://tests/<test_name>.gd
```

Run the relevant focused tests first, then run
`res://tests/test_full_system_audit.gd` for changes crossing multiple modules.

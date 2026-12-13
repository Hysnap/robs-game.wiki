# Testing and Verification

For organization mandate UI coverage, run the focused management pipeline test
and the mandate/manager-AI tests:

```powershell
godot --headless --path . --script tests/test_ui_pipeline_management.gd
godot --headless --path . --script tests/test_mandates_and_manager_ai.gd
```

Tests are headless Godot `SceneTree` scripts and should be run with Godot 4.8
from the repository root:

```powershell
godot --headless --path . --script res://tests/test_catalog_validator.gd
godot --headless --path . --script res://tests/test_manifest_loader.gd
godot --headless --path . --script res://tests/test_impact_routing_and_standings.gd
godot --headless --path . --script res://tests/test_full_system_audit.gd
```

The UI compiler is validated separately:

```powershell
godot --headless --path . --script res://tools/ui_compiler/compile_all.gd
```

## City-generation performance

Run the isolated benchmark from the repository root when changing generation
batching, deferred indexes, spatial allocation, or large-population hydration:

```powershell
godot --headless --path . --script res://tests/test_benchmark_city_r10.gd
```

The benchmark must complete successfully, print the active pipeline mode,
report all generation stages and final entity counts, and close its isolated
database. Compare wall-clock and memory results across changes; do not turn a
machine-specific timing into a hard test threshold.

## Focused validation

| Change | Validation |
|---|---|
| Unified UI command, ViewHost, or OperationsController flow | `test_bridge_orchestration.gd`, then the affected UI pipeline test |
| Commodity, recipe, hierarchy, or debug access | `test_catalog_validator.gd`, `test_commodity_debug_toggle.gd`, and the affected live verb test |
| Container capacity or decay | `test_container_decay_pipeline.gd` |
| Manifest or society module | `test_manifest_loader.gd`, then `test_full_system_audit.gd` |
| City generation, society, crew, or job allocation | `test_society_factory.gd`, `test_social_network.gd`, `test_crew_scout_bootstrapper.gd`, `test_job_slots_allocation.gd` |
| Modular society schema or census/overview views | Run `test_social_network.gd`, then `test_full_system_audit.gd`; verify the configured core and overlay SQL directories and view definitions |
| Verb pipeline, travel, investigation, scouting, or feedback | `test_action_primitives_pipeline.gd`, `test_verb_router_declarative.gd`, the affected `test_live_*_verb_definition.gd`, then `test_verbs_feedback_integration.gd` |
| Crime impact profiles or CSV bulk-import behavior | `test_crime_impacts_and_bulk_importer.gd` |
| Operational-time profiles or fatigue/time cascades | `test_operational_time_capacity.gd` |
| Obligations, calendar events, settlement rails, or instruments | `test_live_obligation_verbs.gd`, `test_live_spatial_logistics_verbs.gd`, `test_obligation_ui_pipeline.gd`, and `test_calendar_sync.gd` |
| Target scopes or pluggable target resolvers | `test_directive_composer.gd`, `test_obligation_ui_pipeline.gd`, and the affected live verb test |
| Impact route/profile or ambient decay | `test_impact_routing_and_standings.gd`, `test_container_decay_pipeline.gd`, and the affected live verb/feedback test |
| UI schema, generated view, or localization token | Run `tools/ui_compiler/compile_all.gd`, then the affected `test_ui_pipeline_*.gd` |
| Roster, residential, diary, cashbook, or navigation view | `test_ui_pipeline_roster.gd`, `test_ui_pipeline_residential.gd`, `test_ui_pipeline_diary.gd`, `test_ui_pipeline_cashbook.gd`, or `test_ui_pipeline_nav.gd` |
| Family Bible, generation telemetry, or standing-order behavior | `test_family_bible_view.gd`, `test_generation_telemetry.gd`, and focused simulation/docket tests |
| Standing orders, pause behavior, or planning-fat/Billy Issue resolution | `test_standing_orders_and_billy_issue.gd` |
| Historical fiscal regimes, household benefits, macro liquidity, or idiosyncratic behavioural drains | `test_macro_economy_liquidity.gd` |
| Life-cycle scheduling, health memory, births, deaths, illness, or knowledge-gated life-cycle diary events | `test_life_cycle_processor.gd`, then `test_game_lifecycle_persistence.gd` |
| Mandates, OCEAN managerial AI, assistance windows, or ARMS_LENGTH cycles | `test_mandates_and_manager_ai.gd` |
| Organization hierarchy, mandate allocator, or mandate review UI | `test_hierarchy_and_cohort_allocation.gd`, `test_ui_pipeline_management.gd`, `test_mandates_and_manager_ai.gd`, and the UI compiler |
| Map overlays, stale/unexplored visual states, or overlay legends | Validate the manifest overlay module and localization tokens, then run fog-of-war/intelligence tests and the affected UI pipeline test |
| New district, establishment, or street-residence pocketbook schema | Run `test_ui_compiler.gd` and `test_ui_preview.gd`; verify the affected UI pipeline test and perception-filtered payload |
| Directive composer, docket, or staged order flow | `test_directive_composer.gd`, `test_standing_orders_and_billy_issue.gd`, and the affected live verb test |
| Turn timing, save/load, or SQLite metadata | `test_calendar_sync.gd`, `test_game_lifecycle_persistence.gd`, then `test_save_slots.gd` |
| Fog-of-war or information policy | `test_demographic_fuzzing.gd`; include unknown, known, stale, threshold, and malformed-config cases |
| Intelligence score, exposure, or role clearance | `test_intel_saturation_engine.gd`, `test_crew_intel_and_fow.gd`, and `test_demographic_fuzzing.gd` |
| Dev Workbench authoring or draft/live validation | `test_dev_authoring_backend.gd`, then `test_catalog_validator.gd`; add the affected live verb test for macro verbs |
| Spatial demand or staff cognition | `test_spatial_demand_resolver.gd`, `test_staff_cognition_docket.gd` |
| Street addresses, household hydration, workplace slots, or anchor allocation | `test_society_factory.gd`, `test_job_slots_allocation.gd`, and the affected residential/district UI pipeline test |
| Service-round configuration or route seeding | `test_society_factory.gd` or a focused route-seeding test; verify `service_routes` rows, worker/day uniqueness, fixed/rotating patch behavior, and no-worker/no-district handling |
| Crime route overlays, un-premised operators, day-queue timing, or witness-filtered feedback | `godot --headless --path . --script res://tests/test_crime_routes_and_timeline.gd`; verify core and crime rounds coexist, `SHARED_MARKETPLACE` routes can be un-premised, task duration spills into later window anchors, and only relevant/witnessed feedback slips surface |
| Transport catalog, stop deployment, route planning, or travel impacts | Add/extend a focused headless route-planner test covering invalid targets, era/fallback selection, stop-based legs, route policy, and route totals; then run `test_verbs_feedback_integration.gd` |

The diary/calendar contract is covered by `test_ui_pipeline_diary.gd`:
month navigation, selected-day payloads, marked event days, and generated
calendar bindings must remain data-driven. Changes to diary schemas or
localization still require the UI compiler before running that test.

Every registered declarative verb should have a focused live-definition test.
Use `test_all_verb_form_layouts.gd` when changing composer fields or verb
parameters, and `test_sticky_order_pad_layout.gd` when changing the order pad.

A clean catalog audit is required before using a new item or recipe in a
directive. For a cross-module change, run focused tests first and then
`res://tests/test_full_system_audit.gd`.

Transport changes require both authored-data and runtime checks: validate
`transport_profile.json` and `transport_modes.json`, confirm that
`transit_stops` is generated from the current city graph, and verify that
`MOVE_ACTOR` leaves the actor unchanged when planning fails. Assert route-plan
totals and that the plan is stored in the directive context. Do not treat the
`ROUTE_PLAN_IMPACTS` declaration as an applied metric hand-off: that model is
not consumed by the current impact dispatcher.

## Lifecycle persistence contract

`test_game_lifecycle_persistence.gd` covers the current save path. It creates a
deterministic society, scouts starting crew, advances one turn, saves, reloads,
and verifies:

* `current_sim_day` advances exactly one day.
* SQLite `world_metadata.current_sim_day` matches in-memory state.
* State, layout, and the mounted slot database are restored.
* Operative IDs and names survive reload.
* Restored operatives retain their `CREW_ENTERPRISE` livelihood contracts.

A passing JSON reload with missing SQLite contracts is still a failure because
the lifecycle spans both persistence stores.

## Completion checklist

* Source configuration/schema is valid.
* The smallest relevant test passes.
* Generated output is regenerated when required.
* No view reads raw state or database data.
* Configured limits are enforced at their owning boundary.
* WIP authoring data cannot enter the live composer.
* The diff contains no unrelated changes or unintended generated artifacts.

# Tools and Tests Reference

This page documents every GDScript under `tools/` and `tests/`, including how each file connects to runtime systems, scenes, authored data, generated output, and persistence. Function signatures are copied from the current sources. `Variant` means the function has no more specific declared type.

## Workflow and dependency map

```mermaid
flowchart LR
  Schema[data_modules/core/ui_schemas/views] --> Compiler[tools/ui_compiler]
  Compiler --> Generated[generated/ui]
  Generated --> Views[scenes/ui and ViewHost]
  Views --> Bridge[tools bridge harnesses]
  Bridge --> Systems[systems controllers and routers]
  Systems --> State[GameState / DBManager / SaveManager]
  Tests[tests/] --> Systems
  Tests --> Data[data_modules and resources]
  Tests --> Reports[assertions, logs, exit codes]
```

- **UI compiler path:** schema JSON is the input; `tools/ui_compiler/` emits generated views and localization tokens; UI wiring tools verify that scenes mount those outputs.
- **Runtime bridge path:** bridge tools feed staged directives into controllers, simulation, impacts, feedback, and presentation adapters. They verify both state mutation and the boundary that keeps display text/style out of systems.
- **Data/system path:** catalog, society, spatial, calendar, persistence, and verb tests use authored modules and call the corresponding `systems/` service. They fail loudly on missing assets, invalid contracts, incorrect counts, or unexpected state.
- **Failure semantics:** `assert(...)` failure is an unexpected regression and should produce a non-zero/aborted headless run. Malformed fixtures inside validator tests are intentionally invalid inputs and are expected to be rejected with exact error/warning counts.

## Tool files

| File | Responsibility and relationship | Inputs | Outputs / failure behavior |
|---|---|---|---|
| `tools/commodity_access_auditor.gd` | Audits venue commodity availability against role rules and reports access mismatches. | A commodity/world-state dictionary, venue roles, and audit options. | A structured availability audit dictionary; role matching is private support. |
| `tools/test_bridge_orchestration.gd` | End-to-end bridge harness for staged directives, simulation, feedback cards, filing, and view synchronization. | Headless SceneTree plus loaded shell/view scenes, seeded world state, and BUY/SELL directives. | Exit code 0 after assertions; mutates only the test world and reports failures through assertions. |
| `tools/test_modular_stack_contract.gd` | Contract harness proving simulation emits presentation-neutral triggers and the UI translator/stack owns card presentation and triage. | Headless SceneTree, a directive, translator registries, and a card stack. | Exit code 0 and verified trigger/card/stack events; assertion failure identifies the violated boundary. |
| `tools/test_ui_compiler.gd` | Validates view schemas, generated scripts, and shell mounting after UI compilation. | Schema files under data_modules/core/ui_schemas/views and generated/ui output. | Exit code 0 when schemas compile and required shell slots mount; assertion failure for missing/invalid/generated output. |
| `tools/test_ui_preview.gd` | Interactive smoke scene for mounting the Filofax spread and previewing perception-filtered view data. | A running Control scene and the Filofax PackedScene. | A mounted preview scene; load/assert failure means the preview cannot start. |
| `tools/test_view_host_wiring.gd` | Headless wiring test for generated views mounted by ViewHost into shell slots. | View schemas/generated scripts and shell scenes. | Exit code 0 when every expected domain view is physically mounted; assertion failure names the missing view/slot. |
| `tools/ui_compiler/binder_emitters.gd` | Generates GDScript binding logic from UI schema rows, including runtime payload assertions. | A schema row Dictionary. | Array[String] containing generated binding statements; generated assertions reject malformed list payloads. |
| `tools/ui_compiler/compile_all.gd` | CLI entry point that invokes the UI compiler for all view schemas. | Godot process startup; compiler discovers configured schema files. | Process exit after compilation; compiler assertions/errors identify invalid schemas or generated output. |
| `tools/ui_compiler/ui_compiler.gd` | Compiles UI schema JSON into generated Control scripts and synchronizes localization tokens. | Schema path, optional output token dictionary, generated output directory, and localization data. | Generated files/tokens; validation asserts generated scripts and expected signals. |
| `tools/ui_compiler/widget_emitters.gd` | Generates widget-construction statements for a UI schema row. | A schema row Dictionary. | Array[String] containing generated widget-build statements. |

### Tool function contracts

| File / function | Inputs | Output | Relationship |
|---|---|---|---|
| `tools/commodity_access_auditor.gd:audit_commodity_availability` (L7) | `commodity_id: String, venue_data: Dictionary, world_state: Dictionary, check_off_book: bool = false` | `Dictionary` | Audits registry presence, debug overrides, venue roles, containers, and the authorizing source path for one commodity. |
| `tools/commodity_access_auditor.gd:_evaluate_role_match` (L135) | `rule_definition, venue_roles: Array[String]` | `Dictionary` | Supports the file responsibility and its downstream compiler, scene, audit, or bridge consumer. |
| `tools/test_bridge_orchestration.gd:_init` (L16) | `none` | `void` | Supports the file responsibility and its downstream compiler, scene, audit, or bridge consumer. |
| `tools/test_modular_stack_contract.gd:_init` (L9) | `none` | `void` | Supports the file responsibility and its downstream compiler, scene, audit, or bridge consumer. |
| `tools/test_ui_compiler.gd:_init` (L10) | `none` | `void` | Supports the file responsibility and its downstream compiler, scene, audit, or bridge consumer. |
| `tools/test_ui_compiler.gd:_audit_schema_file` (L57) | `path: String` | `void` | Supports the file responsibility and its downstream compiler, scene, audit, or bridge consumer. |
| `tools/test_ui_compiler.gd:_test_compiled_component` (L68) | `schema_path: String` | `void` | Supports the file responsibility and its downstream compiler, scene, audit, or bridge consumer. |
| `tools/test_ui_compiler.gd:test_outer_shell_mounting` (L92) | `none` | `void` | Supports the file responsibility and its downstream compiler, scene, audit, or bridge consumer. |
| `tools/test_ui_preview.gd:_ready` (L10) | `none` | `void` | Supports the file responsibility and its downstream compiler, scene, audit, or bridge consumer. |
| `tools/test_view_host_wiring.gd:_init` (L11) | `none` | `void` | Supports the file responsibility and its downstream compiler, scene, audit, or bridge consumer. |
| `tools/ui_compiler/binder_emitters.gd:emit_binding_logic` (L7) | `row: Dictionary` | `Array[String]` | Supports the file responsibility and its downstream compiler, scene, audit, or bridge consumer. |
| `tools/ui_compiler/compile_all.gd:_init` (L3) | `none` | `void` | Supports the file responsibility and its downstream compiler, scene, audit, or bridge consumer. |
| `tools/ui_compiler/ui_compiler.gd:compile_all` (L13) | `none` | `void` | Supports the file responsibility and its downstream compiler, scene, audit, or bridge consumer. |
| `tools/ui_compiler/ui_compiler.gd:compile_schema` (L31) | `schema_path: String, out_tokens: Dictionary = {}` | `void` | Supports the file responsibility and its downstream compiler, scene, audit, or bridge consumer. |
| `tools/ui_compiler/ui_compiler.gd:_validate_generated_view` (L180) | `out_path: String, expected_signals: Dictionary` | `void` | Supports the file responsibility and its downstream compiler, scene, audit, or bridge consumer. |
| `tools/ui_compiler/ui_compiler.gd:_emit_inscriptions_block` (L196) | `lines: Array[String], meta: Dictionary, out_tokens: Dictionary` | `void` | Supports the file responsibility and its downstream compiler, scene, audit, or bridge consumer. |
| `tools/ui_compiler/ui_compiler.gd:sync_localization_tokens` (L214) | `tokens_to_sync: Dictionary` | `void` | Supports the file responsibility and its downstream compiler, scene, audit, or bridge consumer. |
| `tools/ui_compiler/widget_emitters.gd:emit_widget_build` (L7) | `row: Dictionary` | `Array[String]` | Supports the file responsibility and its downstream compiler, scene, audit, or bridge consumer. |

## Test files

| Test file | Exercises / depends on | Inputs and fixtures | Expected result |
|---|---|---|---|
| `tests/test_calendar_sync.gd` | CalendarHelper | Calendar config and simulated ticks | Day-of-week cycles, week boundaries, and long-run dates remain drift-free; failure indicates temporal conversion or boundary regression. |
| `tests/test_catalog_validator.gd` | CommodityManager, CatalogValidator, ImpactRouter | Live catalogs plus intentionally malformed in-memory catalogs/recipes | Live catalog is clean; malformed fixtures produce exactly the expected errors/warnings and an audit log. Failure is expected only for a regression in validation or fixture assumptions. |
| `tests/test_commodity_debug_toggle.gd` | CommodityManager.get_available_commodities_for_venue | Venue roles, catalog, and debug_rules flag | Normal mode returns only permitted standard items; debug mode exposes all four fixtures; empty/missing flags use defensive defaults. |
| `tests/test_container_decay_pipeline.gd` | CommodityManager, ImpactCalculator, ImpactRouter | Container/commodity profiles and an inventory world state | Container taxonomy, tare/decay math, stock decrement, and spoiled output match fixed numeric expectations. |
| `tests/test_crew_scout_bootstrapper.gd` | DBManager, SocietyFactory, CrewScoutBootstrapper | Generated test society and home district | Starting crew is successfully selected, bound, and activated; failure means generation/query/strategy contracts do not align. |
| `tests/test_demographic_fuzzing.gd` | DistrictPerceptionFilter | Raw district data plus unexplored, surveyed, home-turf, and stale contexts | Private telemetry is masked when unexplored, transformed when surveyed, home-turf context propagates, and stale intelligence is marked. |
| `tests/test_directive_composer.gd` | DirectiveComposerController, TargetDomainRegistry, VerbRouter, SocietyQueries, ConditionEvaluator | World state, registered verbs, targets, locations, and form data | Categories, locations, contacts, estimates, guardrails, and final directive assembly resolve to valid domain tokens. |
| `tests/test_docket_priority_resolver.gd` | DocketManager | Task pool with dependencies, priority, and time locks | Runnable task order respects time/dependency gates: D first, then C, then B, then high-priority A after unlock. |
| `tests/test_engine_harness.gd` | Shared action/simulation harness | Synthetic world state and directives | Core engine action/impact contracts execute without assertion failures; exact scenarios are defined in the harness source. |
| `tests/test_full_system_audit.gd` | CatalogValidator, TaxonomyHarvester, DBManager, CityAuditor/SystemAuditor | Fresh generated world and society database | Catalogs, taxonomies, SQLite, districts, boroughs, jobs, tenancies, and population ranges cross-resolve. Any assertion or push_error is a failure. |
| `tests/test_game_lifecycle_persistence.gd` | CityGenerationController, GameState, SaveManager, DBManager | Seed, slot id, generation settings, and save/load paths | New-game generation, save, reload, and state/database continuity produce equivalent lifecycle state. |
| `tests/test_hierarchy_audit.gd` | CatalogValidator hierarchy audit | Authored catalog JSON and hierarchy metadata | Hierarchy/property audit completes and reports expected catalog structure; failure indicates schema inheritance or audit drift. |
| `tests/test_job_slots_allocation.gd` | PremisesWorkplaceBuilder, SpatialDemandResolver, society queries | Generated districts, establishments, education, and worker profiles | Job slots allocate to eligible workers without violating education, commute, or capacity constraints. |
| `tests/test_manifest_loader.gd` | ScenarioManifestManager | Active business_rules.cfg and scenario manifest | Required modules load, cached reads return the same data, and missing/invalid module behavior remains explicit. |
| `tests/test_roster_presentation.gd` | CrewScoutBootstrapper plus roster UI scene/control | Starting crew, roster scene, and staff dictionaries | Crew is bound and every staff entry appears in the roster OptionButton with the placeholder item; failure identifies data-to-view wiring. |
| `tests/test_save_slots.gd` | SaveManager | Temporary slot ids, world state, and snapshots | Slot directories, save/load, snapshot enumeration, and latest/next-slot resolution return consistent results. |
| `tests/test_social_network.gd` | SocialNetworkGenerator, DBManager | Seeded physical state and society configuration | Generated relationship graph contains the expected relationship/tie records and valid counts. |
| `tests/test_society_factory.gd` | Test fixture factory for society tests | Grid dimensions, optional seed id, and simulation day | Returns a deterministic mock/generated world and finds a suitable residential district for dependent tests. |
| `tests/test_spatial_demand_resolver.gd` | SpatialDemandResolver | District anchors, resident positions, education, and job slots | Catchments, host districts, nearest anchors, eligibility, and commute matching select valid candidates or explicit no-match results. |
| `tests/test_staff_cognition_docket.gd` | DocketManager, staff cognition/task selection | Staff profiles, task pool, current tick, and cognition inputs | Staff receives an appropriate runnable task and executes a shift report without selecting blocked work. |
| `tests/test_travel_investigate_scout.gd` | Travel/investigate/scout actions and related impact/feedback routing | Directive targets, travel locations, staff/crew, and world state | Travel, investigation, and scouting resolve through the action router and produce expected state/feedback effects. |
| `tests/test_verbs_feedback_integration.gd` | VerbRouter, action scripts, ImpactRouter, feedback translator/resolver | Representative BUY/SELL/MAKE/PAY/RECEIVE/TRAVEL directives and feedback data | Verbs return engine results, impacts mutate canonical state, and feedback remains presentation-ready without leaking UI logic into systems. |

### Test entry-point and helper contracts

| File / function | Inputs | Output | Expected behavior |
|---|---|---|---|
| `tests/test_calendar_sync.gd:_init` (L7) | `none` | `void` | Bootstraps the headless test, performs assertions, prints pass/failure diagnostics, and exits. |
| `tests/test_catalog_validator.gd:_init` (L9) | `none` | `void` | Bootstraps the headless test, performs assertions, prints pass/failure diagnostics, and exits. |
| `tests/test_commodity_debug_toggle.gd:_init` (L6) | `none` | `void` | Bootstraps the headless test, performs assertions, prints pass/failure diagnostics, and exits. |
| `tests/test_container_decay_pipeline.gd:_init` (L8) | `none` | `void` | Bootstraps the headless test, performs assertions, prints pass/failure diagnostics, and exits. |
| `tests/test_crew_scout_bootstrapper.gd:_init` (L8) | `none` | `void` | Bootstraps the headless test, performs assertions, prints pass/failure diagnostics, and exits. |
| `tests/test_demographic_fuzzing.gd:_init` (L6) | `none` | `void` | Bootstraps the headless test, performs assertions, prints pass/failure diagnostics, and exits. |
| `tests/test_directive_composer.gd:_init` (L6) | `none` | `void` | Bootstraps the headless test, performs assertions, prints pass/failure diagnostics, and exits. |
| `tests/test_docket_priority_resolver.gd:_init` (L6) | `none` | `void` | Bootstraps the headless test, performs assertions, prints pass/failure diagnostics, and exits. |
| `tests/test_engine_harness.gd:_init` (L10) | `none` | `void` | Bootstraps the headless test, performs assertions, prints pass/failure diagnostics, and exits. |
| `tests/test_full_system_audit.gd:_init` (L14) | `none` | `void` | Bootstraps the headless test, performs assertions, prints pass/failure diagnostics, and exits. |
| `tests/test_game_lifecycle_persistence.gd:_init` (L10) | `none` | `void` | Bootstraps the headless test, performs assertions, prints pass/failure diagnostics, and exits. |
| `tests/test_hierarchy_audit.gd:_init` (L6) | `none` | `void` | Bootstraps the headless test, performs assertions, prints pass/failure diagnostics, and exits. |
| `tests/test_job_slots_allocation.gd:_init` (L9) | `none` | `void` | Bootstraps the headless test, performs assertions, prints pass/failure diagnostics, and exits. |
| `tests/test_manifest_loader.gd:_init` (L6) | `none` | `void` | Bootstraps the headless test, performs assertions, prints pass/failure diagnostics, and exits. |
| `tests/test_roster_presentation.gd:_init` (L11) | `none` | `void` | Bootstraps the headless test, performs assertions, prints pass/failure diagnostics, and exits. |
| `tests/test_save_slots.gd:_init` (L8) | `none` | `void` | Bootstraps the headless test, performs assertions, prints pass/failure diagnostics, and exits. |
| `tests/test_social_network.gd:_init` (L8) | `none` | `void` | Bootstraps the headless test, performs assertions, prints pass/failure diagnostics, and exits. |
| `tests/test_social_network.gd:_query_count` (L182) | `table_name: String` | `int` | Reads a fixture/database count used to verify generated society output. |
| `tests/test_society_factory.gd:create_test_world` (L10) | `grid_w: int = 2, grid_h: int = 2, seed_id: String = "test-factory-seed"` | `Dictionary` | Creates or searches the reusable fixture consumed by society and crew tests. |
| `tests/test_society_factory.gd:_find_best_residential_district` (L56) | `mock_world: Dictionary, start_sim_day: int` | `String` | Creates or searches the reusable fixture consumed by society and crew tests. |
| `tests/test_spatial_demand_resolver.gd:_init` (L6) | `none` | `void` | Bootstraps the headless test, performs assertions, prints pass/failure diagnostics, and exits. |
| `tests/test_staff_cognition_docket.gd:_init` (L6) | `none` | `void` | Bootstraps the headless test, performs assertions, prints pass/failure diagnostics, and exits. |
| `tests/test_travel_investigate_scout.gd:_init` (L8) | `none` | `void` | Bootstraps the headless test, performs assertions, prints pass/failure diagnostics, and exits. |
| `tests/test_verbs_feedback_integration.gd:_init` (L11) | `none` | `void` | Bootstraps the headless test, performs assertions, prints pass/failure diagnostics, and exits. |

## Expected failure cases

| Failure signal | Meaning | Required response |
|---|---|---|
| Assertion message beginning `FAILED`, `FAIL`, or `LEAK` | A contract or expected result was violated. | Treat the test as failed; inspect the named system/data boundary before changing the expectation. |
| Validator fixture reports fewer/more errors or warnings than specified | The validator accepted/rejected the intentionally malformed fixture incorrectly, or its contract changed. | Fix the validator or fixture contract; do not make the test pass by weakening exact counts. |
| Missing schema/generated file or scene load assertion | Compiler output is stale/missing, a scene path changed, or a required resource failed to load. | Run the compiler from the schema source, then inspect the owning scene/resource path. |
| `LEAK` from modular stack contract | Simulation produced presentation text or styling that belongs to feedback/UI layers. | Move presentation shaping to the translator/view boundary; keep system triggers data-only. |
| Non-zero process exit, uncaught error, or missing final `PASS` line | The harness did not complete successfully. | Preserve the failure output and run the narrowest affected test before broader suites. |

## Maintenance and execution

- Keep generated UI output changes paired with the source schema and `tools/ui_compiler/` behavior.
- When a system contract changes, update the affected test row and expected result, then update [`Systems-Reference`](Systems-Reference).
- Run tool harnesses with Godot in headless mode using the project root; interactive `test_ui_preview.gd` is a scene smoke test rather than a pure CLI contract test.
- Do not classify intentionally rejected malformed fixtures as test failures; the expected result is the rejection itself.
- The tagged `tests/test_roster_presentation.gd` currently contains executable checks in the working tree; documentation follows the source contents, not the stale line-count tag.

### Today's integration changes

- `roster.json` and `generated/ui/gen_roster.gd` were replaced by
  `roster_docket.json` and `gen_roster_docket.gd`. The new generated view
  consumes `enterprise_title`, `home_district_name`, and `crew_members`, and
  emits operative-selection events.
- `ViewHost` now instantiates the roster docket by default, prepares staff
  payloads from `GameState`, and owns selected/unselected staged directive
  queue operations.
- `StickyOrderPad` remains an intent-producing view: it delegates verbs,
  targets, locations, contacts, and estimates to
  `DirectiveComposerController`.
- `SimController` now has an explicit lifecycle boundary: turn advancement,
  SQLite day synchronization, and active-slot snapshots are all part of a
  successful cycle.

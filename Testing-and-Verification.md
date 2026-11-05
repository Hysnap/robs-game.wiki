# Testing and Verification

Tests are headless Godot `SceneTree` scripts and should be run with Godot 4.7:

```powershell
godot --headless --path . --script res://tests/test_catalog_validator.gd
godot --headless --path . --script res://tests/test_manifest_loader.gd
godot --headless --path . --script res://tests/test_container_decay_pipeline.gd
godot --headless --path . --script res://tests/test_engine_harness.gd
```

The current test set also includes calendar synchronization, demographic
fuzzing, docket priority, travel/investigate/scout, staff cognition, spatial
demand, social network, save slots, hierarchy, and full-system audit tests.

## Focused validation

| Change | Test |
|---|---|
| Commodity or recipe | `test_catalog_validator.gd`, then `test_engine_harness.gd` |
| Container capacity/decay | `test_container_decay_pipeline.gd` |
| Manifest or society module | `test_manifest_loader.gd`, then `test_full_system_audit.gd` |
| Verb or feedback | `test_engine_harness.gd`, `test_verbs_feedback_integration.gd` |
| Impact profile or sink routing | `test_engine_harness.gd`, `test_verbs_feedback_integration.gd`, or the focused integration test |
| UI schema/compiler | Regenerate UI, then run the relevant headless contract test |
| Roster schema or personnel presentation | Regenerate `roster_docket.json`, then run `test_roster_presentation.gd` and `test_view_host_wiring.gd` |
| Sticky order pad or staged queue | Run `test_directive_composer.gd` and `test_bridge_orchestration.gd` |
| Turn timing, save/load, or SQLite metadata | Run `test_game_lifecycle_persistence.gd`, then `test_save_slots.gd` |
| Fog-of-war policy | Test unknown, known, stale, threshold, and malformed-config cases |

A clean catalog audit is required before using a new item or recipe in a
directive. For a cross-module change, run the focused tests first and then
`res://tests/test_full_system_audit.gd`.

## Lifecycle persistence contract

`test_game_lifecycle_persistence.gd` is the end-to-end contract for the
current save path. It prepares `slot_lifecycle_test`, creates a deterministic
2x2 society with `lifecycle-persist-seed`, scouts `crew_0` through `crew_2`,
advances one turn, and verifies all of the following:

* `current_sim_day` advances by exactly one.
* SQLite `world_metadata.current_sim_day` matches the in-memory day.
* `SaveManager.save_game()` writes the slot state.
* `SaveManager.load_game()` restores the persisted day and all three operative
  IDs/names.
* Each restored operative retains a `CREW_ENTERPRISE` livelihood contract in
  the remounted database.

Any `FAIL:` assertion is unexpected. In particular, a passing JSON reload with
missing SQLite contracts is still a failure because the game lifecycle spans
both persistence stores.

## Completion checklist

* Source configuration/schema is valid.
* The smallest relevant test passes.
* Generated output is regenerated when required.
* No view reads raw state or database data.
* All configured limits are enforced at their owning boundary.
* The diff contains no unrelated changes or unintended generated artifacts.

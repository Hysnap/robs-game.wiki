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
| Fog-of-war policy | Test unknown, known, stale, threshold, and malformed-config cases |

A clean catalog audit is required before using a new item or recipe in a
directive. For a cross-module change, run the focused tests first and then
`res://tests/test_full_system_audit.gd`.

## Completion checklist

* Source configuration/schema is valid.
* The smallest relevant test passes.
* Generated output is regenerated when required.
* No view reads raw state or database data.
* All configured limits are enforced at their owning boundary.
* The diff contains no unrelated changes or unintended generated artifacts.

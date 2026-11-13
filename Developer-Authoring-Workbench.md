# Developer Authoring Workbench

The Dev Workbench is the editor-facing workflow for authoring data modules
without hand-editing every JSON file. It is not a runtime fallback and should
only write under `data_modules/`.

## Supported domains

The workbench currently authors:

* commodities (`item_profile.json` plus verb-context impact files);
* recipes (`recipe_profile.json` plus recipe impact files);
* macro verbs (`verb_definition.json`, `target_scope.json`, and verb impacts).

It discovers registered modules, impacts, commodities, recipes, verbs,
primitives, gates, operators, requirement domains, and calculation models for
the editor catalog. Existing live definitions and WIP drafts can be loaded
back into the editor.

## Draft-to-live process

1. Select or load a domain definition in
   `scenes/ui/dev_workbench/dev_workbench_view.gd`.
2. Use the catalog-backed controls; do not invent impact metrics, primitives,
   or target tokens outside the registered whitelist.
3. Preview validation before saving.
4. Save a WIP draft while dependencies or branch wiring are incomplete.
5. Resolve all blocking errors and publish warnings before choosing **Make
   Live**.
6. Reload the catalog and run the focused authoring test plus the relevant
   catalog/verb tests.

WIP files are marked `is_live: false` and `status: "WIP_DRAFT"`. A draft may
be structurally saved when it has publish warnings, but it is soft-locked from
the live composer. A live definition must have no blocking errors or publish
warnings. Self-recursive `CALL_VERB` steps are always blocked, including in
drafts.

## Ownership and validation

`DevAuthoringController` coordinates catalog snapshots, load/save operations,
and dry-run validation. `DevAuthoringValidator` owns whitelist and schema
checks. `DevAuthoringWriter` owns directory creation and JSON persistence.
Keep these responsibilities separate; do not put disk writes in the scene.

All writes must return explicit validation or I/O errors. Do not silently
repair malformed authoring data or bypass the validator. Generated UI output
is not an authoring target; use [[UI-Compiler-Process]] for UI schema changes.

## Verification

Run:

```powershell
godot --headless --path . --script res://tests/test_dev_authoring_backend.gd
godot --headless --path . --script res://tests/test_catalog_validator.gd
```

For macro verbs, also run `test_verb_router_declarative.gd` and the affected
live-definition test. Review the diff to ensure only the intended
`data_modules/` source files were written.

# Society and Scenarios

The active scenario is selected by
`data_modules/core/business_rules.cfg`. Its `[society] manifest_path` points
to `data_modules/core/spatial/society/society_manifest_1980s_midlands.json`.
That manifest currently selects the 1980s West Midlands scenario and registers
the `startpoint` from `data_modules/crime/`, plus core spatial, demographic,
label, job, and city-configuration modules.

## Manifest workflow

1. Create a JSON module with the shape expected by its consumer.
2. Add its `res://` path to the manifest's `modules` dictionary.
3. Load it through `ScenarioManifestManager.load_module()`.
4. Run the manifest loader and full system audit.

The loader fails for missing files, malformed JSON, a missing `modules` object,
or an unregistered module key. `TaxonomyHarvester` normalizes manifest content;
the society builders persist generated records through `DBManager`.

## Optional variants

`data_modules/crime/` contains the currently registered startpoint, so it is
not entirely optional in the active scenario. Other crime content should still
be treated as an overlay and mounted explicitly. Keep paths rooted at `res://`
and mount variants in the test that exercises them.

## World generation boundary

World scripts construct city layout and society model data. They must not own
UI state or user-facing formatting. Scenes receive prepared data and render it.

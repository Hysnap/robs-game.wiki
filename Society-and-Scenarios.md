# Society and Scenarios

The active scenario is selected by
`data_modules/core/business_rules.cfg`. Its `[society] manifest_path` points
to a manifest under `data_modules/core/spatial/society/`.

## Manifest workflow

1. Create a JSON module with the shape expected by its consumer.
2. Add its `res://` path to the manifest's `modules` dictionary.
3. Load it through `ScenarioManifestManager.load_module()`.
4. Run the manifest loader and full system audit.

The loader fails for missing files, malformed JSON, a missing `modules` object,
or an unregistered module key. `TaxonomyHarvester` normalizes manifest content;
the society builders persist generated records through `DBManager`.

## Optional variants

`data_modules/crime/` is an optional overlay. Its `business_rules.cfg` is used
only when the variant is explicitly selected. Keep paths rooted at `res://` and
mount the variant in the test that exercises it; core tests do not mount
optional data automatically.

## World generation boundary

World scripts construct city layout and society model data. They must not own
UI state or user-facing formatting. Scenes receive prepared data and render it.

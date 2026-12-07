# Data Authoring

Choose the narrowest module directory:

| Need | Location | Operational guide |
|---|---|---|
| Commodity | `data_modules/core/commodities/` | Add a profile and optional `buy/`, `sell/`, or `make/` impacts |
| Container | `data_modules/core/containers/` | Add a `CONTAINER` profile with capacity and tare data |
| Recipe | `data_modules/core/recipes/` | Add `recipe_profile.json` with valid inputs and output |
| Verb | `data_modules/core/verbs/<name>/` | Add `verb_definition.json` with ordered primitive steps |
| Metric profile | `data_modules/core/impacts/` | Add `profile.json` for a metric handled by the universal sink |
| Dialect | `data_modules/core/dialects/` | Add a replacement profile and select it in actor/scenario code |
| Society module | `data_modules/core/spatial/society/` or the matching layer's module directory | Add JSON and register its `res://` path in the active manifest |
| Manager adaptation rules | `data_modules/core/economy/manager_adaptation_rules.json` | Adjust standardization, span-of-control, reporting, assistance, and dyadic-collision rules |
| Era module | `data_modules/<era>/` | Register overrides/additions in `era_manifest.json`; select at most one era |
| Optional flavour overlay | `data_modules/<flavour>/` | Register content in `flavour_manifest.json`; select at most one flavour compatible with the era |

## Shared conventions

Use lowercase underscore paths and filenames. Use uppercase underscore IDs.
Keep explanatory metadata in `_meta`; loaders remove it from runtime data.
Do not edit `.godot` files or `user://` databases.

For commodities, recipes, and macro verbs, prefer the
[[Developer-Authoring-Workbench]] when creating or resuming definitions. It
enforces registered metric/primitive whitelists and distinguishes saveable WIP
drafts from live composer definitions.

For additive bulk creation of commodity profiles or verb definitions, use
`tools/importers/csv_bulk_importer.gd`:

```powershell
godot --headless --path . --script res://tools/importers/csv_bulk_importer.gd -- --commodities=res://path/to/commodities.csv --verbs=res://path/to/verbs.csv
```

Either input is optional; provide at least one. Commodity CSVs require
`id,module,category,display_name_token,base_cost`; verb CSVs require
`verb_token,module,label_token,allowed_scopes`. The importer validates IDs,
scopes, impact models, primitives, categories, and localization tokens against
the current registries. Commodity CSVs may also set
`pricing_basis_quantity` and `pricing_basis_unit`; provide both together, use a
positive numeric quantity and a valid uppercase unit token. It appends missing
properties/modes to existing definitions but never overwrites conflicting
values; numeric values that are approximately equal are treated as identical,
and `--overwrite` is rejected. The primitive and impact-model whitelists come
from their runtime registries, and an empty canonical whitelist is a
validation error. Failed validation aborts before any staged file writes. New
localization tokens are appended to `ui_strings.csv`; run the UI compiler
afterward to regenerate the translation resources.

The committed batch files under `tools/importers/batches/` are examples of the
accepted CSV shape. Run `tests/test_crime_impacts_and_bulk_importer.gd` when
changing the importer or its additive/conflict behavior.

## Catalog profiles

The loader supports `_base.json` inheritance, directory leaves with
`item_profile.json` or `recipe_profile.json`, and standalone flat JSON items.
Child properties deep-merge parent properties. A child impact with the same
metric replaces the inherited impact; new metrics are appended.

Use [[Commodity-Data-Modules]] for field-by-field profile structures, valid
values, runtime limits, and notes on properties that are currently not
consumed or validated.

Commodity profiles normally define `id`, `display_name`, `category`,
`base_cost`, `unit_type`, storage fields, and optional decay properties. When
present, `tax_class` must be registered under the active manifest's
`fiscal_regimes.defaults.vat.rates`; `demand_profile.primary_driver` and
`demand_profile.legality` must be registered in its `demand_rules` module.
`CatalogValidator` resolves these registries from the active effective
manifest, so validate catalog changes with the same flavour chain used by the
game.
Container profiles use `category: "CONTAINER"`, `capacity`, `tare_footprint`,
and optional `decay_modifiers` and `handling_attributes`.

## Society modules and configuration

`business_rules.cfg` selects the base manifest and default era/flavour. The
base manifest root must contain a `modules` dictionary. Society JSON is not
discovered by directory scanning: register every file path, preserve the
consumer's expected root shape, and validate the active core -> era -> flavour
chain after changes. Layer manifests may add modules, overlay an existing
module, or replace its path; only one era and one flavour can be active.

### Database labels and localization keys

Runtime `system_labels` are loaded from the active manifest's `db_labels`
dictionary and matching active-layer overlays. They are not
harvested from taxonomy modules during database initialization. After adding or
changing taxonomy values, run `tools/sync_db_labels.gd` to normalize and sort
the label files, add missing `UI_<DOMAIN>_<CODE>` rows to the corresponding
`ui_strings.csv`, and report labels no longer referenced by selected modules.
The unreferenced-label report is warning-only; review and remove unreferenced
entries from source label files deliberately.

```powershell
# Sync the current core manifest into its configured db_labels file.
godot --headless --path . --script res://tools/sync_db_labels.gd

# Include a flavour and write its labels to its own localization directory.
godot --headless --path . --script res://tools/sync_db_labels.gd -- --flavours=crime --target-flavour=crime
```

Run the UI compiler afterward to regenerate translation resources for new UI
keys.

## Core configuration library

Use
[[Core-Configuration-and-System-Function-Library]] as the navigation index for
the complete set of core schemas, catalogs, manifests, and runtime function
folders. It also documents discovery rules and the filename/class contracts
used to add UI commands, target resolvers, crew strategies, compiler widgets,
and binders.

## Data module formats

Use the file-type reference for the fields and limitations of each authored
format:

* [[Data-Module-JSON-Reference]] - manifests, catalogs, society rules, verbs,
  impacts, UI schemas, labels, and title consistency candidates
* [[Data-Module-SQL-Reference]] - ordered schema source files
* [[Data-Module-CSV-Reference]] - localization source tables
* [[Data-Module-Translation-Reference]] - generated locale resources
* [[Data-Module-Config-Reference]] - core rules and era/flavour overlays
* [[Data-Module-Import-Reference]] - Godot CSV import settings

# Scenario Era, Flavour, and Module Loading

The base scenario is registered by `[society] manifest_path` in
`data_modules/core/business_rules.cfg`. That file also selects default
`default_era` and `default_flavour` slugs. The runtime mounts a strict ordered
chain: `core` -> at most one era -> at most one flavour. Era and flavour are
separate concepts: an era supplies time/region rules, while a flavour supplies
an optional gameplay or content overlay.

## Selection and persistence

The map menu discovers directories with `era_manifest.json` and
`flavour_manifest.json` and provides separate era and flavour selectors. Each
selector can be set to **None**. The flavour list is filtered by optional
`compatible_eras` and by the flavour manifest's year/jurisdiction availability
metadata. A flavour may list `"*"` in `compatible_eras` to allow every era.
Only one of each layer can be active; passing multiple eras or multiple
flavours to `ScenarioManifestManager` is an error.

The current defaults are `core_era` and `core_flavour`. `core_era` selects the
North American 1970-2000 baseline and its 1975 default year. `core_flavour`
overlays the universal `lemonade_stand_baseline` startpoint, which begins in
June 1975. Because `core_flavour` uses `modules`, its startpoint is deep-merged
with the base `core/startpoints/baseline_1975.json`; matching values from the
flavour overlay win.

The current regional and gameplay layers are:

| Layer | Type | Current behavior |
|---|---|---|
| `core_era` | Era | Base North American 1970-2000 year range, jurisdiction, fiscal rules, demographics, archetypes, building classes, and job definitions. |
| `uk_1870_1914` | Era | UK jurisdiction and period modules, including a startpoint overlay for January 1870. Its manifest metadata still calls the era `flavour_id`; see [[Data-Module-JSON-Reference]]. |
| `uk_1970_2000` | Era | UK jurisdiction and period modules, but it does not register its existing `startpoint_uk_1970_2000.json`; the active startpoint remains the core-flavour lemonade baseline. |
| `crime` | Flavour | Adds crime society/job/building/route data and replaces the startpoint with `street_crew_1980.json` (January 1975). Its manifest currently has no `compatible_eras` restriction. |
| `core_flavour` | Flavour | Supplies the default lemonade-stand startpoint. |

The UK era directories were renamed from flavour manifests in the 6 December
module reorganization. Treat them as eras because they contain
`era_manifest.json`; their directory slug alone does not determine layer type.

The selected ordered layer slugs are saved in `metadata.active_flavours` and
save metadata. This existing field name is retained for compatibility even
though its array may contain an era followed by a flavour. Save loading
restores the chain and accepts either manifest type for each non-core module.

## Manifest operations and precedence

Every active layer must have exactly one of `era_manifest.json` or
`flavour_manifest.json`, and at least one of `modules`, `replace_modules`, or
`manifest_overrides`.

| Key | Runtime behavior |
|---|---|
| `manifest_overrides` | Replaces allowed top-level manifest values: `jurisdiction`, `ui_shells`, `market_rules`, or `inbox_rules`. |
| `replace_modules` | Replaces the registered path for a module key and clears any earlier overlays for that key. |
| `modules` | Registers a previously absent module key, or adds an overlay when the base/effective manifest already has that key. |

Layers are applied in `core` -> era -> flavour order. Dictionary nodes
deep-merge recursively; arrays and scalar values replace earlier values; and
`_meta` is ignored during module merging. A module named in `modules` overlays
an existing module; use `replace_modules` when a complete path replacement is
intended. Check the effective manifest when deciding which form to use.

The current base manifest is `NA_GENERIC`. The `core_era` manifest replaces
the fiscal, demographic, life-cycle, cultural-demographic, and spatial-lexicon
modules, and adds era-specific archetypes, building classes, and job
definitions. The selected flavour can then add a second overlay or replace a
registered path.

## Other layered content

| Module family | Runtime behavior |
|---|---|
| `commodities/`, `recipes/`, `transports/` | The active chain is scanned after core; later duplicate IDs replace earlier registry entries. |
| `impacts/` | Impact sinks are loaded from each active layer's directory. |
| `verbs/`, `verb_mappings.json` | Adds or overlays declarative verbs and aliases; `_meta.replace_core: true` requests replacement of a core verb. |
| `verbs/**/target_scope.json` | Adds or merges target categories/scopes alongside verb overlays. |
| `verbs/**/feedback.json`, `feedback/` | Supplies verb-specific and shared feedback outcomes. |
| `route_rounds` manifest module | Adds or overlays service-round definitions; matching round keys are deep-merged. |
| `db_labels` manifest module | Loads database labels; a later layer can update the title for a matching `(domain, code)`. |
| `localization/ui_strings.csv` | Imported translations are loaded by active-layer localization resources. |

Verb, target-scope, impact, and catalog contracts are documented in
[[Data-Module-JSON-Reference]], [[Standardised-Modular-Verb-System-Specification]],
and [[Systems-Reference]].

## Configuration and composition caveats

`ScenarioManifestManager.get_business_rules_config()` merges
`business_rules.cfg`, optional `era_rules.cfg`, then optional
`flavour_rules.cfg`, replacing values by section/key. `GameState` uses the
merged config for state initialization and catalog roots. Not every consumer
uses that accessor: for example, `DBManager` reads the core config directly
for its default database path and city-generation settings, and layout/pacing
systems also read core settings directly. Do not assume a layer config
overrides every game setting.

The map menu performs compatibility filtering, but generic
`ScenarioManifestManager.is_record_active()` is not a universal runtime gate.
Calendar, fiscal, route, and other consumers retain their own date/jurisdiction
checks; a field in a JSON record does not guarantee that all consumers filter
it automatically.

`VerbRouter` and `TargetDomainRegistry` retain single-variant initializer
entry points as well as ordered `initialize_chain(module_chain)` APIs. New
game and save-loading code uses the chain APIs; direct callers must choose the
initializer matching the chain they intend to verify.

Adding a directory makes its manifest discoverable, not valid or active.
Validate the layer manifest, all registered paths, the effective merge, and a
new-game plus save/load path. See [[Data-Authoring]] and
[[Data-Module-JSON-Reference]] for authoring constraints.

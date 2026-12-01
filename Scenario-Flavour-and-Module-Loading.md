# Scenario Flavour and Module Loading

The base scenario is selected by `[society] manifest_path` in
`data_modules/core/business_rules.cfg`. Selected flavour packs are then applied
to that manifest and to other module families. A flavour can therefore change
effective scenario data—including jurisdiction, startpoint, society rules, and
UI shells—rather than merely adding optional content. See
[[Business-Rules-Configuration]] for the active base configuration.

## Selection and persistence

`GameState.discover_installed_flavours()` enumerates directories directly under
`data_modules/`, excluding `core` and `shared`; the map menu presents the
resulting slugs as checkboxes. The explicit new-city selection is used first.
If it is empty, `GameState` can fall back to `[scenario] active_flavours` in
the base rules file. It then appends any slugs declared in the selected
startpoint's `starting_metadata.active_flavours`. These are multiple sources
that can contribute to one active list, not independent scenario selectors.
The startpoint is loaded before its metadata flavours are appended, so those
late additions cannot replace the startpoint that declared them; they affect
subsequent module resolution only.

The active list is saved in `metadata.active_flavours` and in save metadata.
Loading a save restores that ordered list and requires each non-core module to
have a `flavour_manifest.json`. The runtime chain is `core` followed by the
saved flavour slugs in order.

The `crime`, `uk_1870_1914`, and `uk_1970_2000` data modules provide correctly
named manifests. The UK 1970–2000 manifest replaces many UK
society and fiscal modules, but it does not register a `startpoint`
replacement. The effective startpoint therefore remains the base
`baseline_1975.json`; the pack's `startpoint_uk_1970_2000.json` exists but is
not mounted. That file also identifies its theme as `crime` despite the UK
scenario ID. Confirm whether the missing replacement and theme are intentional
before treating this as a complete UK start scenario.

## Manifest operations and precedence

A flavour manifest can contain:

| Key | Runtime behavior |
|---|---|
| `manifest_overrides` | Replaces allowed top-level manifest values: `jurisdiction`, `ui_shells`, `market_rules`, or `inbox_rules`. |
| `replace_modules` | Replaces the registered path for a module key and clears any earlier overlays for that key. |
| `modules` | Registers a previously absent module key, or adds an overlay when the base/effective manifest already has that key. |

Flavour manifests are applied in active-list order. Overlay dictionaries are
deep-merged recursively; arrays and scalar values replace earlier values, and
`_meta` is ignored during module merging. A later replacement clears earlier
overlays for that module, while a later additive `modules` entry overlays the
effective module. For the same top-level override or module key, order can
therefore change the result.

Current examples:

* The base manifest is `NA_GENERIC`, with
  `society_manifest_na_1970_2000.json` and the `baseline_1975.json` startpoint.
* `crime` replaces the `startpoint` and adds/overlays selected society modules,
  including schema, jobs, building classes, and route rounds. Its
  `street_crew_1980.json` filename/ID is historical: its metadata starts the
  simulation in January 1975.
* `uk_1870_1914` overrides jurisdiction and replaces a broad set of society,
  fiscal, lexical, and startpoint modules; its `baseline_1885.json` file
  actually starts in January 1870.
* `uk_1970_2000` contains similar UK replacements and sets the UK jurisdiction,
  replaces the sky profile, but currently leaves the base North American
  startpoint active; its UK-specific startpoint file is not registered.

## Other layered content

The active module chain also feeds these loaders:

| Pack path or module | Runtime behavior |
|---|---|
| `commodities/`, `recipes/`, `transports/` | Loads catalog definitions after core; later duplicate IDs replace earlier registry entries. |
| `impacts/` | Registers impact sinks for each module in the active chain. |
| `verbs/`, `verb_mappings.json` | Adds or overlays declarative verbs and aliases; `_meta.replace_core: true` replaces a core verb. |
| `verbs/**/target_scope.json` | Adds or merges target categories/scopes alongside verb overlays. |
| `verbs/**/feedback.json`, `feedback/` | Supplies verb-specific and shared feedback outcomes. |
| `route_rounds` manifest module | Adds or overlays service-round definitions; matching round keys are deep-merged. |

Verb and target-scope overlay contracts are documented in
[[Standardised-Modular-Verb-System-Specification]] and
[[Systems-Reference]]. Core and flavour modules can both register
`route_rounds`; replacement versus overlay behavior follows the manifest rules
above.

## Configuration and composition caveats

There are two configuration read paths. `ScenarioManifestManager` merges
active-flavour `business_rules.cfg` files for its manifest resolution and
memory-priority accessors (and `TaxonomyHarvester` uses that accessor).
`GameState` and `DBManager` also load the core rules file directly for state,
catalog roots, and city-generation settings. A flavour override to those
directly loaded settings is therefore not applied consistently across
consumers; do not assume that an overlay configures every system. Although
`GameState.active_rules_path` is exported, `ScenarioManifestManager` and
`DBManager` use the core rules path constant; changing only the GameState path
can create a mixed configuration rather than switching the whole runtime.

The map menu warns when multiple packs are selected, and that warning is
important: order-sensitive manifest replacements, additive modules, and
startpoint-provided flavours can produce combinations that have not been
verified. Prefer one valid flavour pack per game unless the exact combination
and save/load path have been tested. With the default root, `FeedbackManager`
scans only `core` and active flavour directories; an explicitly supplied
alternate root is scanned as a standalone tree.

`VerbRouter` and `TargetDomainRegistry` retain single-flavour
`initialize(active_variant)` entry points as well as ordered
`initialize_chain(module_chain)` APIs. New-game and save-loading code use the
chain APIs. Direct callers that use the older entry points can mount only one
flavour, so tests and tools must choose the initializer matching the chain
they intend to verify.

`ScenarioManifestManager` also exposes generic jurisdiction/year availability
helpers, but current systems do not use them as a shared runtime gate. Calendar,
fiscal, route, and other consumers retain their own date checks. Treat the
helpers as utilities, not proof that every authored record is automatically
filtered by the active jurisdiction or year.

Adding a directory makes it discoverable; it does not guarantee that its
manifest or optional content is valid or loaded. Validate the required
`flavour_manifest.json`, authored JSON, and a new-game plus save/load path.

# Scenario Flavour and Module Loading

The scenario and a flavour pack are separate layers. The core
`business_rules.cfg` selects the scenario manifest; optional flavour packs add
content to that scenario and are selected when creating a city. See
[[Business-Rules-Configuration]] for the active config values.

## Selection and persistence

`GameState.discover_installed_flavours()` enumerates directories directly under
`data_modules/`, excluding `core` and `shared`. The map menu displays those
directory slugs as checkboxes. The current repository has the `crime` pack.
Multiple selections are accepted by the UI but display an explicit
unverified-combination warning; use one flavour pack per game unless combined
loading has been deliberately tested.

Selected slugs are stored as `metadata.active_flavours` in `world_state` and
written into the save metadata. Loading a save resolves the module chain as
`core` followed by the saved flavour slugs. The scenario manifest remains
selected separately through `[society] manifest_path`; a flavour pack does not
replace that manifest.

## What a flavour pack can contribute

Current loaders can read these optional module-relative directories/files:

| Pack path or module | Runtime behavior |
|---|---|
| `commodities/` | Loads commodity profiles after core; a duplicate ID replaces the prior registry entry |
| `recipes/` | Loads recipe profiles after core; a duplicate ID replaces the prior registry entry |
| `transports/` | Loads transport profiles when present |
| `impacts/` | Registers impact sinks for every module in the active chain |
| `verbs/` | Adds or overlays declarative verbs; `_meta.replace_core: true` replaces instead of merging |
| `verb_mappings.json` | Adds/overrides aliases for mounted verb tokens |
| `verbs/**/target_scope.json` | Adds or merges target categories/scopes alongside the verb overlay |
| `verbs/**/feedback.json` | Supplies verb-specific feedback |
| `feedback/` | Supplies shared feedback outcomes |
| `route_rounds` module | Adds or deep-merges service-round definitions from the scenario/flavour manifest; matching round keys are recursively overlaid |

Commodity, recipe, and transport registries are merged in module order, with
later IDs replacing earlier definitions. Verb and target-scope overlay
contracts are documented in [[Standardised-Modular-Verb-System-Specification]]
and [[Systems-Reference]]. The core scenario registers `route_rounds`; the
crime flavour registers an overlay for that same module, so its crime rounds
are added while core rounds such as `MILK_ROUND` remain available.

## Mounting caveats

The core gameplay path mounts catalog and impact data from the active flavour
chain, while UI schemas and society modules are resolved through the selected
scenario manifest. Feedback discovery scans `data_modules/` recursively rather
than filtering only to active flavours. Some verb initialization entry points
accept one variant, while save loading has an ordered module-chain path; the
map-menu warning is therefore significant. Do not rely on precedence between
multiple simultaneous flavour packs without verifying the exact loader path.

Adding a directory makes it discoverable by the selector; it does not guarantee
that every optional content family is valid or loaded. Keep IDs unique unless
an intentional override is part of the pack contract, validate authored JSON,
and test a new game and save/load with the pack enabled.

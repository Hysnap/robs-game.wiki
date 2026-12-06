# Data Module Config Reference

`.cfg` files are Godot `ConfigFile` inputs. Values may be strings, numbers,
booleans, arrays, or dictionaries. Keep the existing section/key spelling:
consumers often request exact names and assert when required values are
missing or invalid.

## Current files

| File | Role |
|---|---|
| `core/business_rules.cfg` | Base runtime configuration, including catalog roots, generation, scenario defaults, logging, taxonomy harvesting, and memory retention |
| `crime/flavour_rules.cfg` | Crime-flavour overlay; currently raises `criminal_activity` to `FINE_IN_MEMORY` |

The runtime merge order is `core/business_rules.cfg`, optional
`<era>/era_rules.cfg`, then optional `<flavour>/flavour_rules.cfg`. For a
section/key defined more than once, the later value replaces the earlier
value; this is a key overlay, not a recursive dictionary merge. The base file
selects default layers through `[society] default_era` and
`default_flavour`. A layer config file is optional.

## Core section index

| Section | Contents |
|---|---|
| `[catalogs]` | Commodity, recipe, and transport scan roots |
| `[city_generation]` | Pipeline mode, batch sizes, stage order, and deferred-index controls |
| `[generation_pacing]` | EMA and baseline progress-stage weights |
| `[labor_market]` | Job-allocation switches; some keys are currently reserved/not read |
| `[map_layout]` | City radius, noise, civic anchors, and layout defaults |
| `[memory_priorities]` | Retention tiers `FINE_IN_MEMORY`, `ACTIVE_KEY_ONLY`, or `SQLITE_BACKGROUND` |
| `[society]` | Base manifest, database path, and default era/flavour slugs |
| `[spatial_influence]` | Distance mode and kinship/organization influence radii |
| `[system_diagnostics]` | Logger, audit, and generation progress settings; some audit switches are not wired |
| `[taxonomy_harvester]` | Module exclusions and field-to-domain rules used by the offline label synchronizer |
| `[turn_execution]` | Failure behavior for ordered directives |

`[taxonomy_harvester]` maps are authoring rules for
`tools/sync_db_labels.gd`; they do not dynamically register taxonomies at
runtime. Runtime taxonomy labels are loaded from manifest `db_labels` data.

The base file's current values and per-key supported ranges are documented in
[[Business-Rules-Configuration]]. Update that page whenever a key is added,
removed, or changes meaning. Values present in a config are not proof that a
runtime consumer currently reads them; the business-rules page marks known
reserved keys.

## Related references

* [[Scenario-Flavour-and-Module-Loading]] - active era/flavour selection
* [[Business-Rules-Configuration]] - complete current values and caveats
* [[Data-Module-JSON-Reference]] - manifest and rule-module contracts

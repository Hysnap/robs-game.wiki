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
| Society module | `data_modules/core/spatial/society/` | Add JSON and register its `res://` path in the active manifest |
| Manager adaptation rules | `data_modules/core/economy/manager_adaptation_rules.json` | Adjust standardization, span-of-control, reporting, assistance, and dyadic-collision rules |
| Optional overlay | `data_modules/<variant>/` | Mount explicitly; core tests do not mount variants automatically |

## Shared conventions

Use lowercase underscore paths and filenames. Use uppercase underscore IDs.
Keep explanatory metadata in `_meta`; loaders remove it from runtime data.
Do not edit `.godot` files or `user://` databases.

For commodities, recipes, and macro verbs, prefer the
[[Developer-Authoring-Workbench]] when creating or resuming definitions. It
enforces registered metric/primitive whitelists and distinguishes saveable WIP
drafts from live composer definitions.

## Catalog profiles

The loader supports `_base.json` inheritance, directory leaves with
`item_profile.json` or `recipe_profile.json`, and standalone flat JSON items.
Child properties deep-merge parent properties. A child impact with the same
metric replaces the inherited impact; new metrics are appended.

Commodity profiles normally define `id`, `display_name`, `category`,
`base_cost`, `unit_type`, storage fields, and optional decay properties.
Container profiles use `category: "CONTAINER"`, `capacity`, `tare_footprint`,
and optional `decay_modifiers` and `handling_attributes`.

## Society modules and configuration

`business_rules.cfg` selects the active manifest. The manifest root must contain
a `modules` dictionary. Society JSON is not discovered by directory scanning:
register every file path, preserve the consumer's expected root shape, and
validate the manifest after changes.

## Core configuration library

Use
[[Core-Configuration-and-System-Function-Library]] as the navigation index for
the complete set of core schemas, catalogs, manifests, and runtime function
folders. It also documents discovery rules and the filename/class contracts
used to add UI commands, target resolvers, crew strategies, compiler widgets,
and binders.

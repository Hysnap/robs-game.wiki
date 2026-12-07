# Commodity Data Modules

This page documents the JSON files that define commodity catalog entries and
the files attached to those entries by usage. It describes formats and runtime
limits, not individual goods. The path is significant: `CommodityManager`
discovers profiles and action impacts from catalog folders, while recipes and
transport services use their own profile filenames and registries.

## Catalog layout and inheritance

Under `data_modules/<module>/commodities/`, author a commodity as either:

* `.../<commodity>/item_profile.json`, or
* a flat JSON file such as `.../<commodity>.json`.

The loader recursively scans catalog folders and recognizes `_base.json` at
each level. A base file contributes defaults to all descendant entries.
Dictionary properties merge recursively; arrays and scalar values from a
child replace the inherited value. `_meta` is discarded. `id` is normalized
to uppercase and falls back to the profile directory or flat filename if
omitted. A later catalog entry with the same ID replaces the earlier registry
entry.

Action folders such as `buy/`, `sell/`, `make/`, and `travel/` are not catalog
tiers. JSON files directly inside an action folder become activations attached
to the enclosing entry; the folder name selects the action. Each file must be
a JSON object with a `metric` to be loaded. A child activation with the same
metric replaces the inherited activation; a new metric is appended.

`CatalogValidator` checks only selected cross-references. It is not a JSON
schema validator, so a field being accepted by the loader does not guarantee
that a runtime system reads it.

## Commodity profile fields

The following fields can be authored in `_base.json` or a leaf profile. A leaf
can override inherited values.

| Field | Shape and use | Valid values and limits |
|---|---|---|
| `id` | String registry ID | Use a unique uppercase underscore token. If omitted, the directory or filename is used. Duplicates are replaced by the later scanned definition. |
| `display_name` | Human-readable string | No shared validator; consumers may fall back to the ID. Do not use a localization token unless the consuming UI explicitly translates it. |
| `category` | String category token | Normalized to uppercase. Prefer the categories produced by the active commodity folder taxonomy and run the catalog audit; `CatalogValidator` discovers categories from the top-level directories and their singular/plural forms. |
| `sub_category` | Optional string token | Normalized to uppercase. If omitted, derived from the commodity's directory taxonomy. |
| `base_cost` | Number, price per authored unit | Non-positive values produce a catalog warning, not a validation error. Retail demand clamps its effective price to at least `0.01`. |
| `unit_type` | String unit token | No shared enum or positivity check. Keep it consistent with the unit used for costs, recipes, and any consuming system. |
| `pricing_basis` | Object, commonly `{ "quantity": 1, "unit": "ITEM" }` | No shared validator. Quantity must be positive for meaningful price-per-unit authoring; the current retail calculation reads `base_cost` directly. |
| `can_be_stored` | Boolean | No shared validator; storage behavior is determined by the system that reads the profile. |
| `storage_footprint_per_unit` | Number | No shared range check. Use the storage-volume unit expected by inventory/storage consumers. |
| `tags` | Array of tokens or tag records, depending on consumer | No shared shape or token validator. Match the shape expected by the specific consumer. |
| `tax_class` | String fiscal tax token | When supplied, must match a key under the active fiscal module's `defaults.vat.rates`. Matching is case-insensitive after trimming. |
| `duty_class` | String excise-duty token | Not checked by `CatalogValidator`. For taxation to apply, it must match an active fiscal regime's `excise_duties` entry. `NONE` means no duty. |
| `units_per_pack` | Number, used by specific-plus-ad-valorem excise | No shared validation. Must represent the number of taxed units in a pack for that calculation. |
| `unit_volume_litres` / `unit_volume` | Number, consumed by volume-based excise calculations | No shared validation. `unit_volume_litres` takes precedence; `unit_volume` is the fallback. |
| `abv` | Number, alcohol by volume used for pure-alcohol duty | No shared range check. The fiscal calculation uses the authored value as a multiplier (for example, `0.05` for 5%). |
| `demand_profile` | Object described below | If present as an object, its `primary_driver` and `legality` are checked against the active `demand_rules` module. |
| `stocking_rules` | Object with `openly_stocked_in` and/or `possibly_stocked_in` | Each rule can be an array of role tokens or an object keyed by role tokens. Matching is exact after role tokens are uppercased. `possibly_stocked_in` is included only when off-book access is requested. |
| `decay_properties` | Object described below | Only the fields consumed by the ambient-decay processor have guaranteed behavior; other properties are not validated by a common schema. |

When `category` or `sub_category` is omitted, the loader derives taxonomy from
the directory segments. For paths beneath broad roots such as `consumables`,
`durables`, or `services`, the category defaults to the next segment and the
sub-category to the following segment. Profiles at a root without usable
taxonomy must provide an explicit category.

### `demand_profile`

The retail processor skips entries without a `demand_profile` object and
ignores profiles whose `primary_driver` is `DERIVED_B2B`. It calculates demand
only when `base_per_capita_daily` is positive.

| Element | Runtime meaning and bounds |
|---|---|
| `primary_driver` | Must match a key in `demand_rules.demand_drivers`. Current core keys are `NEED_LED`, `DEMAND_LED`, `SUPPLIER_LED`, `FOMO_LED`, `HABIT_LED`, `STATUS_LED`, `EVENT_LED`, `SUBSTITUTION_LED`, `DERIVED_B2B`, and `CREDIT_TICK_LED`; active overlays may change the set. |
| `legality` | Must match `demand_rules.legality_classes`. Current core values are `LEGAL`, `GREY`, and `ILLEGAL`. |
| `base_per_capita_daily` | Non-negative daily baseline per resident; zero or less means no retail demand. |
| `income_elasticity` | Numeric exponent for income scaling. The resulting multiplier is clamped to `0.25`–`2.50`; the exponent itself is not validated. |
| `price_elasticity` | Numeric exponent for price scaling. The resulting price multiplier is bounded by global `retail_fulfillment_parameters.min_price_demand_multiplier` and `max_price_demand_multiplier`. |
| `compulsion_floor` | Applied after price elasticity and clamped to `0`–`1`. |
| `fomo_sensitivity` | Used for diversion from heavily taxed legal goods; clamped to `0`–`1`, with resulting diversion capped at `0.50`. |
| `event_multipliers` | Map from active event code to numeric multiplier. Matching event codes multiply together; values are not schema-validated. |
| `substitution_group` | Optional group label copied into the demand result. No shared token registry. |
| `substitution_priority` | Optional priority value. No shared range check. |
| `status_multiplier`, `credit_tick_allowed` | Present in authored defaults but not currently read by `RetailDemandProcessor`. |

Demand rules are scenario data, not a hard-coded universal enum. After changing
the active `demand_rules`, verify that the commodity profiles' drivers and
legality values still pass `CatalogValidator`.

### `decay_properties`

The ambient-decay processor requires an `impact` object before it changes
inventory. It reads:

| Element | Meaning and limit |
|---|---|
| `impact.model` | One of `LINEAR_PER_UNIT`, `WEIGHTED_PER_UNIT`, `EXP_PER_UNIT`, `LOG_PER_UNIT`, or `STEPPED_PER_UNIT`. The catalog audit does not check this nested decay model; an unsupported model asserts when decay is evaluated. |
| `impact.factor` | Numeric change factor. A zero factor does nothing. Ambient decay retains only negative calculated deltas and clamps loss to the current inventory quantity. |
| `impact.params` | Optional model parameters: `environment_weight`; `exponent_base` and `rate_scale`; `log_scale`; or `step_size`, depending on model. There is no common parameter-range validator; `STEPPED_PER_UNIT` clamps `step_size` to at least `1`. |
| `degrades_to` | Optional target commodity ID. Lost quantity is added to this item; the target ID is not checked by the commodity validator. |

The ambient-decay processor does not use `shelf_life_ticks` or
`rot_rate_per_tick` by themselves. Do not assume arbitrary descriptive decay
fields cause runtime decay; use the supported `impact` structure.

## Action impact files

Put an impact JSON file directly beneath the action folder of the commodity or
service it modifies, for example
`commodities/.../beer/sell/police_heat.json`.

| Element | Shape and constraints |
|---|---|
| `metric` | Required for discovery. Use a metric supported by the action's impact routing and sink; the catalog audit does not validate metric names in these files. |
| `model` | One of the five `ImpactCalculator` models listed above. The catalog audit rejects unsupported models. |
| `factor` | Numeric scale. Negative, zero, and positive factors are accepted; a zero factor has no effect in the calculator. |
| `params` | Optional object; parameter names depend on the model. The calculator defaults missing values and does not range-check most parameters. |

The calculation models are:

* `LINEAR_PER_UNIT`: `quantity * factor`.
* `WEIGHTED_PER_UNIT`: linear change multiplied by `params.environment_weight`
  (default `1.0`).
* `EXP_PER_UNIT`: `factor * (exponent_base^(quantity * rate_scale) - 1)`;
  defaults are `1.05` and `1.0`.
* `LOG_PER_UNIT`: `factor * ln(1 + quantity * log_scale)`; default `1.0`.
* `STEPPED_PER_UNIT`: one factor per complete `step_size` quantity; default
  `10`, minimum effective step size `1`.

The `buy`, `sell`, `make`, and `travel` folder names identify where the
activation is attached. They are not arbitrary JSON module registration keys.

## Container files

Container definitions live under `data_modules/<module>/containers/`, separate
from commodity profiles. Current records use this general shape:

| Element | Shape and limits |
|---|---|
| `id`, `display_name` | Identifier and human-readable label. Use a unique uppercase underscore ID. |
| `category` | Use `CONTAINER` for container records. |
| `accepted_phase` | Phase token such as `LIQUID`; no shared enum validation is performed. |
| `base_cost` | Numeric cost; no shared container-specific validation. |
| `capacity` | Object; liquid examples use `volume_ml` and `mass_g`, both numeric. |
| `tare_footprint` | Object; examples use `empty_mass_g` and `storage_footprint_per_unit`, both numeric. |
| `decay_modifiers` | Object with `shelf_life_multiplier`, `rot_rate_multiplier`, and `ambient_loss_per_tick` in current base records. No shared range validator. |
| `handling_attributes` | Optional object inherited from container bases; no common schema or enum validator. |

The commodity catalog validator does not validate these fields. A parseable
container JSON object is not proof that a field is consumed by a gameplay
system; verify the particular consumer before relying on unlisted handling or
decay behavior.

## Recipe profiles

Recipes are recognized by `recipe_profile.json` under
`data_modules/<module>/recipes/`. The `id`, `display_name`, and `_meta` fields
follow the profile conventions above.

| Element | Shape and limits |
|---|---|
| `output_item` | Required commodity registry ID. It must exist in the active commodity registry. |
| `output_yield_units` | Numeric quantity greater than zero; zero or negative values are validation errors. |
| `inputs` | Map of commodity registry IDs to numeric quantities. Each referenced commodity must exist and each quantity must be greater than zero. An absent or empty map is a validator warning (not currently an error), but a usable production recipe should have at least one input. |
| `batch_mode` | Optional string used by recipe execution. No common enum validation. |
| `required_tool_category` | Optional string used by recipe execution. No common enum validation. |

The catalog audit validates recipe inputs and output references but does not
validate every optional property or guarantee that a verb invokes the recipe.

## Transport service profiles

Transport services are discovered separately from ordinary commodities from
`commodities/**/transport_profile.json`. Each service profile is registered by
its ID in the transport registry.

| Element | Meaning and limits |
|---|---|
| `id`, `display_name` | Unique service ID and label. Use uppercase underscore IDs. |
| `category`, `mode_id` | Service category and a key in the active `transport_modes.modes` map. The route planner asserts on an unknown mode. |
| `valid_from_year`, `valid_to_year` | Inclusive activation bounds in the route planner. Keep the start no later than the end; no shared range validator checks this. |
| `allowed_road_classes` | Optional array of road-class tokens. When present it overrides the mode's eligible road classes for that service; use tokens supported by the active transport mode data. |
| `stop_strategy_filter` | Optional stop strategy token; match a strategy generated by the active transport-mode rules. |
| `speed_multiplier` | Numeric multiplier of the mode's base speed. No shared positive-range validation. |
| `headway_minutes_by_sector` | Optional sector-to-minutes map. Sector keys must match the route planner's sector values; numeric values are used as waits. |
| `off_peak_wait_multiplier` | Numeric multiplier used for off-peak wait calculations. |
| `base_fare_drop` | Numeric fare input for the service. |
| `unit_type`, `can_be_stored`, `fallback_tier`, `capacity` | Additional service-profile fields; no common catalog validation. Do not assume unreferenced properties affect routing. |

The route planner applies the profile's year window and routing properties at
runtime. The catalog audit does not check transport services as ordinary
commodity profiles.

## Validation checklist

1. Keep profile IDs unique across the active module chain.
2. Verify inherited values after editing `_base.json`; child objects merge,
   while arrays and scalar values replace their parent values.
3. Use the active `demand_rules` and fiscal module for driver, legality, and
   tax-class tokens.
4. Ensure recipes reference registered commodities and use positive quantities.
5. Use one of the supported impact models and confirm the metric has a matching
   runtime route/sink.
6. Run the catalog validation and relevant gameplay tests for the active
   scenario chain. A clean catalog report does not validate every optional
   field.

See [[Data-Module-JSON-Reference]] for the other JSON module families and
[[Data-Authoring]] for authoring and validation workflows.

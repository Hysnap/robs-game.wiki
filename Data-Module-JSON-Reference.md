# Data Module JSON Reference

This page describes the authored JSON formats under `data_modules/` by their
runtime role. JSON files are not all interchangeable: the path and filename
select the loader and therefore the contract. Registered modules are loaded as
JSON objects; `ScenarioManifestManager.load_json_file()` rejects malformed JSON
and any root value other than an object.

Use the owning manifest and consumer when adding data. Most society, economy,
lexicon, and startpoint files are loaded only when registered by a manifest.
Commodity catalog trees, verb folders, impacts, themes, and UI schemas have
their own discovery rules. A file existing on disk does not by itself make the
runtime load it.

## Shared conventions and merge rules

* Use valid JSON (double-quoted keys and strings; no comments or prose before
  the object). Module paths are `res://` paths. See the warning below for two
  currently malformed container bases.
* Use uppercase underscore tokens for runtime IDs and codes. Human-readable
  text belongs in localization tokens or a field whose consumer explicitly
  expects display text; these are not interchangeable.
* `_meta` is authoring metadata. Manifest deep-merge loaders ignore it, and
  catalog inheritance does not copy it into runtime profiles.
* Dictionary values deep-merge for inherited catalog profiles and registered
  module overlays. Arrays and scalar values replace earlier values; they are
  not concatenated automatically. A replacement manifest entry clears module
  overlays for that key.
* A profile's `valid_from_year`, `valid_to_year`, or `jurisdictions` only has
  filtering effect when its consumer calls `is_record_active()`. This helper
  is not a universal gate for every authored record.

## File families

| File/path pattern | Main elements | Runtime use and limits |
|---|---|---|
| `core/spatial/society/society_manifest_*.json` | `_meta`, `jurisdiction`, `modules` | Base scenario registration. `modules` maps stable module keys to existing paths; consumers require their own expected module keys and root shapes. |
| `<era>/era_manifest.json` | `_meta`, `default_year`, `valid_from_year`, `valid_to_year`, `manifest_overrides`, `replace_modules`, `modules` | One optional era layer. It may override only `jurisdiction`, `ui_shells`, `market_rules`, or `inbox_rules`; use `replace_modules` to replace a registered path and `modules` to add or overlay a module. |
| `<flavour>/flavour_manifest.json` | `_meta`, optional `compatible_eras`, availability bounds, `manifest_overrides`, `replace_modules`, `modules` | One optional flavour layer. `compatible_eras` can name allowed era slugs or `*`; the map menu also checks the era year and jurisdiction against flavour availability metadata. |
| `commodities/**/_base.json` | Any supported catalog properties, commonly `category`, `unit_type`, pricing, storage, tax/duty, demand, decay, tags | Inherited by descendant profiles. Later keys override earlier values; nested dictionaries merge. |
| `item_profile.json` and flat commodity JSON | `id`, `display_name`, `category`, `base_cost`, `unit_type`, optional storage, decay, demand, tax/duty, tags, and other catalog properties | Loaded into the commodity registry. Directory taxonomy can supply category and subcategory when omitted. Duplicate IDs in a later catalog tree replace earlier entries. |
| `containers/**.json` | `id`, `display_name`, `category: "CONTAINER"`, `accepted_phase`, `base_cost`, `capacity`, `tare_footprint`, optional `decay_modifiers` and handling data | Container catalog records; capacity and tare use the units expected by the consumer. |
| `recipe_profile.json` | `id`, `display_name`, `output_item`, positive `output_yield_units`, `inputs` (commodity ID to positive quantity), optional batch/tool fields | Recipe registry. Every input and output must already exist in the active commodity registry. |
| `transport_profile.json` | `id`, `display_name`, `category`, `mode_id`, year bounds, allowed road classes, stop strategy, speed/headway/wait settings, fare, unit and capacity data | Transport service registry; transport modes and road classes must match registered runtime tokens. |
| `spatial/districts/archetypes.json` | `setup` plus archetype records with `buildings`, `res_com_ind_perc`, and residential/commercial/industrial per-building unit ranges | Parcel generation uses probability thresholds and unit-count ranges. The three thresholds are independent and need not total 100. Housing-capable archetypes need an eligible residential/mixed-use building class. |
| `spatial/society/building_classes.json` | `residential_tenants`, `mixed_use_buildings`, `commercial_tenants`, `industrial_tenants`, `civic_tenants`, footprint defaults, optional `tied_accommodations` | Residential classes use `spawns_in_archetypes`, positive selection `weight`, tenure/capacity data, and either `units_per_building` or `floors`. Floor entries use `level`, `sector`, `units`, optional `stories_spanned`, and `building_class` for residential floors. |
| `spatial/society/civic_hierarchy*.json` | `anchor_controls`, `wealth_bracket_rules`, hierarchy, institution, labor, schedule, and postal data | `anchor_controls` maps church/pub/school categories and sets spatial assignment preferences/radius. `wealth_bracket_rules` supplies the initial bracket, dependent weight, and income thresholds used after work allocation. Keep category and role codes registered in system labels. |
| `spatial/society/demographics*.json` | `temporal_anchor`, age/legal thresholds, `population_pyramid`, household typology, fertility/family, education, health, and age-specific probability models | Drives generated household/resident samples. Pyramid entries have age bounds and gender percentages; weighted models influence sampling but do not enforce exact quotas. |
| `spatial/society/cultural_demographics*.json` | `defaults` and an `ethnicities` map with display names, `religion_distribution`, and surname-pool references | Used to select resident cultural profiles, religious labels, and name pools. Referenced ethnicity/religion codes and surname keys must exist in the active data chain. |
| `spatial/society/job_definitions.json` | `roles` map keyed by role code, with display name, contract class/type, education, schedule, wage bracket, age bounds, and optional commute/field/intelligence/personality settings | Used for job slots, role allocation, compensation, and personality/job fit. Role, contract, education, schedule, and wage tokens must match active definitions. |
| `spatial/society/route_rounds.json` | `rounds` map keyed by service code; depot/building and role IDs; territory/catchment settings; operator eligibility; delivery/collection schedules | Seeds persisted `service_routes`. The authored `staffing_coverage`, part-time ratio, and seasonal multiplier fields are not currently used to compute staffing coverage or seasonal demand. |
| `economy/demand_rules.json` | `demand_drivers` map, `legality_classes`, and `retail_fulfillment_parameters` | Catalog validation requires `demand_profile.primary_driver` and `demand_profile.legality` to match this module. Numeric fulfillment values tune retail demand and substitution. |
| `economy/fiscal_regimes*.json` | `defaults` and time-indexed `regimes`; VAT rates, excise duties, income tax, welfare, pension, housing, and local-tax rules | Fiscal consumers select rules by active scenario/year. `CatalogValidator` reads `defaults.vat.rates` as the valid `tax_class` registry. A data record is not automatically date-filtered by every consumer. |
| `spatial/society/names.json`, `spatial/districts/names/*.json` | Naming pools, prefixes/suffixes, grammar, formats, and spatial vocabulary | Used only by the matching naming/district-generation consumer; tokens and array shapes are data inputs, not localization keys by themselves. |
| `commodities/**/{buy,sell,make,travel}/<impact>.json` and `recipes/**` impact files | Impact calculation model and its metric/parameters, with optional conditions | Loaded by folder as an activation for the enclosing item/service and action. The containing folder selects the action; filenames are not free-form module registrations. |
| `impacts/**/profile.json` | `metric_id`, `metric_class`, `label_token`, target/routing scope, state container/field, display format/bounds, telemetry, tuning, and optional perception config | Defines a sink's state/display contract. Metric IDs, routing modes, fields, and calculation models must be supported by the impact systems. |
| `verbs/**/verb_definition.json` | `_meta`, typed `parameters`, ordered `steps` (`step_id`, `primitive`, `params`, failure and next-step data) | Declarative verb execution. Primitive names must be registered; step IDs and parameter names must match the pipeline and caller contract. |
| `verbs/**/target_scope.json` | `_meta`, `allowed_scopes`, `target_categories` (`id`, `label_token`, `domain`, optional catalog source), `form_layout` | Target resolver and composer UI contract. Scope/category IDs and mapped form fields must match registered domains and verb parameters. |
| `verbs/**/feedback.json`, `feedback/shared_outcomes.json` | Outcome/error-code keys mapped to one or more localized message templates | Feedback text is selected by result code; placeholders must be supplied by the feedback producer. |
| `verb_mappings.json` | Alias-to-canonical-verb token object | Values must identify mounted verbs. Aliases do not define new behavior. |
| `startpoints/*.json` | `starting_metadata`, obligations, inventory, operations, debug rules, crew-generation criteria, staff, and knowledge-seeding configuration | Loaded through the manifest's `startpoint` key. Starting inventory and staff data are applied during initialization; a similarly named unregistered file is inactive. |
| `localization/db_labels*.json` | `_meta`, `labels: [{domain, code, title}]` | Database label records. The active layer chain updates a matching `(domain, code)` with the later title. Keep codes stable; title differences are reported below. |
| `ui_schemas/views/*.json` | `_meta`, `sections`, rows with `id`, `type`, data fields, localization tokens, and widget-specific properties | Source for the UI compiler. Row types, binders, signals, and payload fields must have matching compiler/runtime support. Regenerate output; do not edit `generated/ui/`. |
| `ui_schemas/stationary/{definitions,manifests}/*.json` | Stationery dimensions, layout, palette, grid, and allowed definition references | Shell-specific paper/layout configuration; IDs and palette slots must match the stationary renderer and theme profile. |
| `dialects/*.json` | `id`, `name`, `replacements`, `affixes` | Token replacement/affix profile. The profile only applies when selected by the dialogue consumer. |
| `theme_profiles/*.json` | `id`, `shell`, `display_name`, color palette | Presentation profile. The shell must be installed and the theme fields must match the retro-theme loader. |
| Other registered rules (demographics, civic hierarchy, building classes, jobs, archetypes, routes, fiscal regimes, demand rules, routines, personality, spatial visibility) | Domain-specific dictionaries and arrays | The manifest key and consumer define the shape. Preserve key names and nesting from the current module; most of these files are not validated by a common JSON schema. |

For society generation, archetype unit ranges are `[minimum, maximum]`;
`res_com_ind_perc` is an ordered three-number array for residential,
commercial, and industrial probability thresholds (values are tested against
0-100). A mixed-use class's `floors` array creates sector-specific units; a
residential floor must name a valid `building_class`. The code fails if an
archetype can create habitable units but no matching residential class is
available. See [[Society-Generation-Flow]] for the corresponding generation
stages.

### Profile and manifest limits

`CatalogValidator` checks catalog categories against discovered directories,
tax classes against `fiscal_regimes.defaults.vat.rates`, demand driver and
legality codes against `demand_rules`, recipe inputs/outputs against the
commodity registry, and impact models against the runtime model registry.
These checks do not imply that every extra property is validated or consumed.
Prefer inspecting the owning loader before authoring a new property.

`ScenarioManifestManager` requires layer manifests to have exactly one of
`era_manifest.json` or `flavour_manifest.json`, and the active chain allows at
most one era and one flavour. A base module registration must exist on disk.
Overlay arrays replace rather than append, `_meta` is ignored, and changing a
module filename without changing the manifest leaves the old path active.

## Known JSON defects and standardization candidates

Two container inheritance files currently begin with a standalone `JSON` line
before the object: `core/containers/liquid/bottle/_base.json` and
`core/containers/liquid/cask/_base.json`. That prefix makes each file invalid
JSON. `CommodityManager` turns a parse failure into an empty dictionary, so
these files' intended `decay_modifiers` are not inherited. Remove the prose
prefix and verify the resulting catalog before relying on those modifiers.

### Manifest metadata naming

`core_era/era_manifest.json` uses `_meta.era_id`, while the two UK files that
were converted to era manifests still use `_meta.flavour_id`. `_meta` does not
control loading, but the labels are inconsistent; consider changing the UK
metadata to `era_id` when the pack metadata is next revised.

### Localization CSV header naming

Three `ui_strings.csv` files use the first-column header `keys`; the crime
overlay uses `key`. Current readers consume the first column and the bulk
importer explicitly accepts both, but a single documented spelling would
reduce authoring friction. Coordinate any rename with import and sync tools.

### Repeated taxonomy identifiers with differing titles

The following pairs share the same `(domain, code)` but have different
English titles across current `db_labels*.json` files. Some may be deliberate
era or flavour wording; confirm intent before standardizing. A later active
layer wins the database title for a matching pair.

| Domain | Code | Current title variants (module) |
|---|---|---|
| `ESTABLISHMENT_CATEGORY` | `FISH_AND_CHIP_SHOP` | `Fish and Chip Shop` (core, UK 1970–2000); `Fried Fish & Eel Shop` (UK 1870–1914) |
| `ESTABLISHMENT_CATEGORY` | `RAILWAY_SIDINGS_AND_SCRAP` | `Abandoned Railway Sidings and Scrap` (core); `Abandoned Railway sidlings and scrap` (UK 1970–2000; spelling/capitalization differ) |
| `ESTABLISHMENT_CATEGORY` | `RESIDENTIAL_UNIT` | `Residential Unit` (core); `Residential Tenancy / Living Unit` (UK 1970–2000) |
| `ETHNICITY` | `AFRO_CARIBBEAN` | `Afro-Caribbean` (core, UK 1970–2000); `West Indian & African` (UK 1870–1914) |
| `ETHNICITY` | `CHINESE` | `Chinese` (UK 1870–1914); `Far Eastern` (core, UK 1970–2000) |
| `ETHNICITY` | `EUROPEAN_ITALIAN_MEDITERRANEAN` | `Italian & Mediterranean` (UK 1870–1914); `Italian/Greek/Spanish/Mediterranean` (core, UK 1970–2000) |
| `ETHNICITY` | `EUROPEAN_JEWISH` | `Anglo-Jewish & Ashkenazi` (UK 1870–1914); `European Jewish` (core, UK 1970–2000) |
| `ETHNICITY` | `EUROPEAN_POLISH_CZECH` | `Polish & Central European` (UK 1870–1914); `Polish/Czech/Central European` (core, UK 1970–2000) |
| `ETHNICITY` | `EUROPEAN_UKRAINIAN_EASTERN` | `Russian & Eastern European` (UK 1870–1914); `Ukrainian/Eastern European` (core, UK 1970–2000) |
| `ETHNICITY` | `EUROPEAN_WESTERN_OTHER` | `German, French & Western European` (UK 1870–1914); `Western Other` (core, UK 1970–2000) |
| `HEALTH_CONDITION` | `ACUTE_BRONCHITIS` | `Acute Bronchitis` (UK 1870–1914); `Acute Bronchitis / Chest Infection` (UK 1970–2000) |
| `HEALTH_CONDITION` | `CHRONIC_CARDIOVASCULAR` | `Chronic Cardiovascular` (UK 1870–1914); `Chronic Cardiovascular Disease` (UK 1970–2000) |
| `HEALTH_CONDITION` | `CHRONIC_RESPIRATORY_COPD` | `Chronic Bronchitis / Emphysema` (UK 1970–2000); `Chronic Respiratory Copd` (UK 1870–1914) |
| `HEALTH_CONDITION` | `FOOD_POISONING` | `Bacterial Food Poisoning` (UK 1970–2000); `Food Poisoning` (UK 1870–1914) |
| `HEALTH_CONDITION` | `WHOOPING_COUGH` | `Whooping Cough` (UK 1870–1914); `Whooping Cough (Pertussis)` (UK 1970–2000) |
| `RELATIONSHIP_TYPE` | `CIVIC_PEER` | `Civic Peer` (core); `Workplace Colleague` (UK 1970–2000) |
| `RELATIONSHIP_TYPE` | `CONGREGATIONAL` | `Congregational` (core); `Congregational Parishioner` (UK 1970–2000) |
| `RELATIONSHIP_TYPE` | `DRINKING_MATE` | `Drinking Companion` (UK 1970–2000); `Drinking Mate` (core) |
| `RELIGION` | `PROTESTANT_COFE` | `Church of England (Anglican)` (core, UK 1970–2000); `Protestant Cofe` (UK 1870–1914) |
| `ROLE_TITLE` | `HANDLER` | `Generic 2nd in Command` (crime); `Handler` (core, UK 1970–2000) |
| `ROLE_TITLE` | `HOME_MAKER` | `Home Maker` (UK 1970–2000); `Homemaker` (core) |
| `ROLE_TITLE` | `LEADER` | `Leader` (UK 1970–2000); `Principal Coordinator` (core) |
| `ROLE_TITLE` | `RUNNER` | `Generic Senior Operator` (crime); `Runner` (core, UK 1970–2000) |
| `SERVICE_CODE` | `COAL_ROUND` | `Coal Delivery Round` (core, UK 1970–2000); `Coal Round` (UK 1870–1914) |
| `SERVICE_CODE` | `MILK_ROUND` | `Milk Delivery Round` (core, UK 1970–2000); `Milk Round` (UK 1870–1914) |
| `SERVICE_CODE` | `PARCELFORCE_ROUND` | `Parcelforce Delivery Round` (core, UK 1970–2000); `Parcelforce Round` (UK 1870–1914) |
| `SERVICE_CODE` | `POP_DELIVERY_ROUND` | `Pop Delivery Round` (UK 1870–1914); `Soft Drinks Delivery Round` (core, UK 1970–2000) |
| `SERVICE_CODE` | `RENT_AND_CHECK_ROUND` | `Rent And Check Round` (UK 1870–1914); `Rent and Tenancy Check Round` (core, UK 1970–2000) |

The DB-label synchronization tool derives candidate codes from registered
modules, but it does not decide which differing title is canonical. Review
titles in context and retain intentional period-specific language.

## Related references

* [[Data-Authoring]] - choosing and validating authored data
* [[Scenario-Flavour-and-Module-Loading]] - layer selection and merge order
* [[Business-Rules-Configuration]] - current config values
* [[Database-Schema]] - SQL and runtime database-label behavior
* [[UI-Contracts]] and [[UI-Compiler-Process]] - UI schema contracts

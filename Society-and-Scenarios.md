# Society and Scenarios

**Last verified:** 26 November 2026 against the current society-generation,
SQLite-schema, and scenario-manifest implementation.

The active scenario is selected by
`data_modules/core/business_rules.cfg`. Its `[society] manifest_path` points
to `data_modules/core/spatial/society/society_manifest_1980s_midlands.json`.
That manifest identifies the setting as 1980s West Midlands and registers the
`startpoint` from `data_modules/crime/`, plus core spatial, demographic,
label, job, personality, schema, and city-configuration modules. The selected
startpoint, `street_crew_1980.json`, currently initializes the simulation in
January 1975. The manifest's 1980s era metadata and the startpoint's 1975
calendar therefore do not agree; use the startpoint/calendar values as the
current in-game start date.

## Creating a city from the map menu

The main-menu **New City** route opens `scenes/menus/map_menu/map_menu.tscn`.
The map menu collects a city name, seed ID, radius, vacancy chance, zoning
weights, residential-density profile, and optional installed flavour packs.
It writes these settings under `user://cities/`, then hands them to
`CityGeneratorLoader` and `CityGenerationController`. The loader chooses the
next available save slot; the generation pipeline builds the layout and
society database, seeds the starting crew, saves the slot, and opens the city.

The map menu changes generation inputs, not the active scenario or its
authored population rules. For the control-by-control instructions and known
save-name behavior, see [[Creating-a-New-Environment-City]].

The manifest's `db_schema` entry is a directory, not a monolithic SQL file.
`DBManager` collects all `.sql` files from the core and optional
`extra_schema_dir`, sorts them by numeric tier prefix, and executes them in
order. Production society definitions therefore belong in the appropriate
`data_modules/core/schema/` tier; scenario overlays may add SQL in a registered
extra schema directory.

## Manifest workflow

1. Create a JSON module with the shape expected by its consumer.
2. Add its `res://` path to the manifest's `modules` dictionary.
3. Load it through `ScenarioManifestManager.load_module()`.
4. Run the manifest loader and full system audit.

The loader fails for missing files, malformed JSON, a missing `modules` object,
or an unregistered module key. Runtime labels come from the manifest's
`db_labels` module and matching active-flavour localization overlays.
`TaxonomyHarvester` is called by `tools/sync_db_labels.gd` to help author those
label files; it is not part of runtime database initialization. The society
builders persist generated records through `DBManager`.

## Society generation pipeline

`SocialNetworkGenerator.generate_city_society()` is the generation facade. It
skips work when the active seed is already populated unless
`force_regenerate=true`. A regeneration resets and rebuilds the configured
SQLite database, using deterministic randomness derived from the seed.

The current passes are:

1. Precalculate land-parcel density and initial vacancy.
2. Realign dedicated civic parcels.
3. Build premises, establishments, workplaces, housing, and initial
   establishment capacity.
4. Cluster districts into boroughs.
5. Hydrate households and residents, assign names, demographics, education,
   employment, church/pub anchors, and OCEAN personality traits.
6. Weave relationship graph edges and kinship-family structures.
7. Scout and bind starting crew, anchor their contracts and starting inventory,
   and seed personal/organization intelligence.
8. Run post-generation job and city-health audits.

### Generation performance and service rounds

The active pipeline is `REWORKED_DEFERRED_INDEX`, configured in
`data_modules/core/business_rules.cfg`. It processes districts in batches,
buffers SQL writes, and postpones secondary indexes until three explicit waves.
This reduces write overhead while preserving the same SQLite authority and
stage contracts. `tests/test_benchmark_city_r10.gd` runs an isolated radius-10
headless generation and reports street, ingestion, premises, citizen, Dunbar,
total wall-clock, memory, and final entity counts. It is a measurement tool,
not a gameplay test or a fixed performance threshold.

`RouteRoundSeeder` runs during resident hydration after livelihood contracts
are available. `route_rounds.json` currently defines milk, soft-drinks, coal,
insurance, rent/check, and depot-backed paper rounds in core, plus un-premised
Avon/catalogue representative and pools routes; the crime flavour adds its own
overlay rounds. The
seeder persists scheduled rows in `service_routes`; the schedules do not
themselves transfer stock, collect cash, or advance simulation time. See
[[Society-Generation-Flow#service-route-round-seeding]] for the supported
territory, patch, depot-catchment, and un-premised-operator settings. Although
the data includes staffing-coverage, part-time-ratio, and seasonal-multiplier
fields, the current seeding path does not use them to calculate route staffing
or seasonal demand.

Household composition uses a generation-local cohort tracker initialized from
the authored population pyramid. It tracks generated age/sex counts and
modestly reweights later age, sex, household-type, and fertility sampling when
cohorts are underrepresented; it is a balancing heuristic, not an exact
population quota or persisted runtime state.

The modular society builders are responsible for their own output:

| Builder | Responsibility |
|---|---|
| `premises_workplace_builder.gd` | Premises, housing, establishment, workplace slot, and tied-housing records |
| `household_composition_generator.gd` | Household archetypes, age/sex composition, transient cohort balancing, education, and name selection |
| `unified_anchor_allocator.gd` | Job, school/enclave, church, pub, and gravity-establishment matching |
| `citizen_personality_hydrator.gd` | OCEAN trait rolls, spouse convergence, child inheritance, and job affinity |
| `family_tree_weaver.gd` | Nuclear, sibling, and spatially bounded extended-family relationship edges |
| `spatial_radius_index.gd` | Partitioned 2D spatial buckets for radius-cluster queries |
| `society_generation_auditor.gd` | Tied-housing and education/job allocation diagnostics |
| `generation_telemetry.gd` | EMA-calibrated global generation-progress stage ranges and persisted wall-clock samples |
| `city_demographics_report_model.gd` | Population and household-size metrics plus expected-versus-actual age/sex, continuous-trait, behavioral-tag, education, ethnicity, and religion comparisons, including distributions and age/sex breakdowns |

The family weaver reads `[spatial_influence] kinship_clan_radius_m` from
`business_rules.cfg` and uses the configured distance mode. Its default is
1,500 metres. Spatial-radius clustering is a generation optimisation and does
not replace stored relationship or establishment truth in SQLite.

## Current code-audit findings

These are documentation and migration findings, not approved deletion work:

* `refactored/` contains archived copies of former runtime architecture,
  including `social_network_generator copy.gd`, `city_view_old.gd`, old action
  implementations, and duplicate tests. It is intentionally outside the
  production dependency graph.
* `PremisesWorkplaceBuilder.run()` is a compatibility entry point that
  delegates to the three phased builders; callers should prefer the phased
  pipeline and it should not acquire separate logic.
* The pocketbook schema/generated pair named
  `streed_residences_docket` duplicates the correctly spelled
  `street_residences_docket` route. It is compiler output/legacy naming debt,
  not a second residential feature.

Resident records now include IQ, mental agility, Machiavellianism, affective
empathy, and power entitlement. Sparse neurodivergence and clinical profiles
are stored in `resident_behavioral_tags` with severity and diagnosis state.
The demographics report compares living SQLite residents with active authored
population, personality, behavioral-tag, education, and cultural rules. It
reports population and household-size summaries, population-pyramid bands,
20-bin continuous-trait curves, age/sex trait means, tag prevalence/severity
and age/sex prevalence, and education, ethnicity, and religion percentages.

## Historical economy, liquidity, and behavioural profiles

The active scenario is governed by time-indexed UK fiscal regimes. Its current
startpoint begins in 1975, so the 1970-1978 rules apply at game start. The
fiscal data covers PAYE income tax, employee and employer National Insurance,
VAT, excise duties, state pensions, welfare, Child Benefit, housing costs, and
historical domestic-rates or rent treatment. As the simulation year changes,
the city moves through the configured 1970-1978, 1979-1990, 1991-2009, and
2010-present rules.

At a weekly rollover, the economy calculates district-level wages and benefits,
housing outflow, usable spending capacity, and a wealth-profile liquidity split.
Active residents receive take-home pay or benefits as:

* pocket `CASH` carried by the resident;
* a household `HOUSEHOLD_<id>` cash cache; and
* a formal demand-deposit obligation for residents who use banking.

Unbanked residents keep the appropriate pocket and household portions rather
than creating a bank deposit. Cash is therefore not just an abstract district
total: it is held by residents and households in the same live world state.

Residents may also carry sparse behavioural tags. These are displayed through
database labels and localized UI keys, and economic tags can drain a resident's
pocket, household stash, or bank deposit during weekly or monthly rollovers.
The current profiles include compulsive gambling, alcohol or opiate dependence,
secret affairs, corrupt officials, and historically sensitive hidden-sexuality
profiles. A tag is a simulation profile with a severity and category, not a
diagnosis or a deterministic statement about a person's real-life behaviour.

## Street addresses and residential drill-down

`PremisesWorkplaceBuilder` generates a deterministic address model for each
district: unique street names, bounded street property counts, residential
building/unit names, and door numbers. Residential establishments are linked
to households, while commercial and civic premises are expanded into
organization-owned workplace slots from the authored building-class and job
definitions.

`CitizenDemographicsHydrator` then assigns household members to employment,
education, church, pub, and other gravity-establishment anchors. Job matching
uses the `UnifiedAnchorAllocator` spatial indexes and authored education,
capacity, commute, and role constraints. Tied housing can relocate eligible
households locally or accept external tied-housing inflow; the generation
auditor reports these allocation outcomes.

The district view exposes known residential streets through
`SocietyQueries.get_district_residential_streets()`. Selecting a street routes
through `cmd_open_street_residences.gd`, which calls
`get_street_residential_units()` and binds only unit IDs, door numbers, and
vacant/occupant summaries to the `STREET_RESIDENCES` generated docket.
Household and resident detail remains behind the normal intelligence and
perception checks; scenes do not query SQLite directly.

## SQLite society model

SQLite is authoritative for generated society records and temporal/demographic
metadata. The modular schema is grouped by tier:

| Tier | Area |
|---|---|
| `01` | World metadata, system labels, and ad-hoc measures |
| `11` | Boroughs, districts, organizations, and establishments |
| `21` | Households and residents, including OCEAN traits |
| `31` | Livelihood contracts and social relationships |
| `41` | Events, obligations, clearing, and mail |
| `101` | District and borough census views |
| `111` | Resident, household, establishment, workplace, and relationship overview views |
| `201` | Population and query indexes |

The active scenario may contribute extra SQL tier files after the core schema
is collected. Reset/drop operations remove views before tables and must preserve
foreign-key safety. Runtime code should use `SocietyQueries` and `DBManager`
query helpers rather than embedding ad-hoc society reads in scenes.

## Optional variants

`data_modules/crime/` contains the currently registered startpoint, so it is
not entirely optional in the active scenario. Other crime content should still
be treated as an overlay and mounted explicitly. Keep paths rooted at `res://`
and mount variants in the test that exercises them.

## World generation boundary

World scripts construct city layout and society model data. They must not own
UI state or user-facing formatting. Scenes receive prepared data and render it.

# Society Generation Flow

This page covers generation after the city layout has been ingested. The
current pipeline configuration and batching/index waves are in
[[Business-Rules-Configuration]].

```mermaid
flowchart TD
    Input[World state + effective scenario modules + seed] --> Mode{pipeline_mode}
    Mode -->|REWORKED_DEFERRED_INDEX| Districts[DISTRICTS_AND_CIVICS]
    Districts --> Residential[RESIDENTIAL_AND_HOUSEHOLDS]
    Residential --> Index1[INDEX_WAVE_HOUSEHOLDS_RESIDENTS]
    Index1 --> Commercial[COMMERCIAL_INDUSTRIAL_AND_SLOTS]
    Commercial --> Index2[INDEX_WAVE_ESTABS_SLOTS]
    Index2 --> Allocate[ALLOCATE_ROLES_AND_HOUSING]
    Allocate --> Social[SOCIAL_AND_DUNBAR]
    Social --> Index3[INDEX_WAVE_REMAINING]
    Mode -->|LEGACY_ORDER| Legacy[Parcel metrics + civic placement]
    Legacy --> LegacyPremises[Build physical premises]
    LegacyPremises --> LegacyBoroughs[Cluster boroughs]
    LegacyBoroughs --> LegacyHydrate[Hydrate residents + allocate roles/housing]
    LegacyHydrate --> LegacySocial[Weave social/Dunbar graph]
    LegacySocial --> Audit[Post-generation city health audit]
    Index3 --> Audit
    Audit --> Crew[Resolve home district + scout starting crew]
    Crew --> Save[Save slot]
    Save --> Open[Map-menu caller opens city]
```

The generated records are authoritative in SQLite. In-memory slot, household,
and district dictionaries are intermediate generation inputs and are not a
replacement for the persisted tables. `LEGACY_ORDER` is a second, still
selectable path: it generates premises before borough clustering, then hydrates
citizens and weaves relationships without the configured reworked stage list
and explicit index waves. The diagram's indexed path is the current configured
mode.

## District and workplace detail

```mermaid
flowchart TD
    Archetypes[District archetypes] --> Metrics[Parcel metrics + civic placement]
    Metrics --> Districts[District, civic, and borough records]
    Districts --> Residential[Residential establishments + households]
    Residential --> Hydrate[Hydrate household residents]
    Residential --> CoLocated[Optional co-located service employers + tied quarters]
    Classes[Building classes] --> CoLocated
    Jobs[job_definitions] --> CoLocated
    Hydrate --> Commercial[Commercial/industrial establishments + job slots]
    Classes --> Commercial
    Jobs --> Commercial
    Hydrate --> Residents[Residents]
    CoLocated --> Roles[Allocate roles + housing]
    Commercial --> Roles
    Residents --> Roles
    Roles --> Contracts[livelihood_contracts]
    Contracts --> Routes[RouteRoundSeeder]
    Routes --> ServiceRoutes[(service_routes)]
```

In the configured path, `DISTRICTS_AND_CIVICS` precalculates parcel metrics,
runs civic placement, clusters boroughs, and creates district/civic records.
`RESIDENTIAL_AND_HOUSEHOLDS` creates residential establishments and households
and hydrates residents before the commercial/industrial pass. For occupied
residential archetypes that declare an `establishment_category`, this same
residential pass can also create a co-located service establishment and its
job slots. Employment-tied quarters are generated from the active
`building_classes.tied_accommodations` definitions and assigned during role
and housing allocation.
`COMMERCIAL_INDUSTRIAL_AND_SLOTS` then creates the general commercial and
industrial premises and their job slots; role and tied-housing allocation
follows only after both resident hydration and slot creation are complete.

`ParcelCivicPlanner` first filters residential and mixed-use building classes
by their `spawns_in_archetypes`, then selects from the eligible classes using
their positive `weight`. A class's `floors` array can allocate units by level,
sector, and residential class. Otherwise, `units_per_building` supplies its
residential range. Archetypes provide residential/commercial/industrial
probability thresholds and per-building unit ranges; these thresholds are
independent and are not percentages that must add to 100. If an archetype can
spawn housing but has no matching building class, generation fails rather
than silently creating an undefined residence.

`PremisesWorkplaceBuilder` expands the resulting floor allocations into named
units, residences, premises, and staffing/job slots. A residential tenant
class supplies tenure and capacity; `tied_accommodations` defines role,
contract, and education requirements for auto-filled employment-tied housing.
`CitizenDemographicsHydrator` uses `civic_hierarchy.anchor_controls` to resolve
school/church/pub category aliases and their spatial search radius, then
assigns residents, contracts, roles, and housing. After allocation it
recalculates household wealth brackets from aggregate resident earnings and
dependent counts using `civic_hierarchy.wealth_bracket_rules`.

`FamilyTreeWeaver` applies the configured `[spatial_influence]`
`kinship_clan_radius_m` through `SpatialRadiusIndex` when matching extended
family members. This keeps surname/ethnicity matching spatially bounded while
writing the resulting relationship edges to SQLite.

## Population-cohort balancing

`CitizenDemographicsHydrator` creates one transient cohort tracker from the
authored `demographics.population_pyramid` before composing households. The
tracker records age-bracket and sex counts for generated members and is passed
through each household composition. After at least 25 members have been
generated, subsequent samples favor underrepresented age/sex cohorts; household
typology and fertility sampling also respond to a deficit in the 5-15 age
range. This reduces cumulative sampling drift without enforcing exact quotas or
changing the authored source data. The tracker is generation-local and is not
persisted.

## Deferred-index and batch boundaries

The default reworked pipeline deliberately places secondary-index work between
bulk generation stages. `district_batch_size`, `sql_flush_batch_size`, and
`household_flush_batch_size` control transaction/queue boundaries; they do not
change authored population rules. `INDEX_WAVE_HOUSEHOLDS_RESIDENTS`,
`INDEX_WAVE_ESTABS_SLOTS`, and `INDEX_WAVE_REMAINING` are explicit
`DBManager.apply_index_wave()` calls. An empty or unknown `stage_order` is a
configuration error when `REWORKED_DEFERRED_INDEX` is selected; the legacy
pipeline ignores that list.

## Service-route round seeding

After residents and livelihood contracts exist, `RouteRoundSeeder` reads the
manifest's `route_rounds` module and seeds persisted `service_routes`. Standard
depot rounds match role-eligible contract workers with depot classes, while
round definitions configure delivery days, time windows and action modes,
optional collection schedules, patch mode, districts per worker, and
anti-collision penalties. Service rows identify the worker, service, target
district, day, time window, action, and (where applicable) depot establishment.

`patch_mode` supports `FIXED_TERRITORY` and `ROTATING_DAILY`. Fixed rounds keep
one district per worker; rotating rounds select districts across their patch
using the configured load penalties. `territory_mode` is independent of patch
mode and defaults to `COOPERATIVE`: `CONTESTED` reduces same-day/district
collision penalties to 15% of their configured values, while
`SHARED_MARKETPLACE` removes those two penalties and prefers the worker's base
district when it is available. The worker-overlap penalty remains in effect.

Depot-backed secondary rounds can omit staff roles and instead use
`operator_eligibility` to select workers from the nearest residential
districts around each eligible depot. The number of operators is derived from
nearby household counts and `residencies_per_worker`, bounded by
`operators_per_depot`; each selected worker is linked to that depot.

Rounds with no depot classes use `operator_eligibility` to seed un-premised
operators. Eligibility supports age and role limits, optional gender codes,
primary-hours limits, and a per-district operator cap; their route rows may
have a null `establishment_id`. Coverage may also be based on
`residencies_per_worker` or `demand_capacity_per_worker`; the implemented
`coverage_scopes` keys are `per_district` and `per_pub`. The authored
`per_workplace` key is not currently used by the seeder. Pool-round settings
also create pub-based route workers and town-tier concessionaire organization
memberships. A non-empty
`fulfillment_config` selects all active districts rather than only residential
districts, but un-premised definitions still require `operator_eligibility`.
The core module defines cooperative rounds; the crime flavour overlays
contested and shared-marketplace rounds without replacing core entries. Route
rows are schedules only and do not execute deliveries or collections at
turn-time; the pools branch may additionally seed concessionaire organization
memberships.

Some authored settings are not active seeding controls yet. In particular,
`staffing_coverage` and `seasonal_winter_multiplier` are present in the data,
but the current seeding path does not call the required-worker calculation or
read seasonal multipliers. Part-time status is currently derived from a
24-hour weekly-hours threshold; the authored `part_time_hours_ratio` is not
used by the seeder.

# Society Generation Flow

This page covers generation after the city layout has been ingested. The
current pipeline configuration and batching/index waves are in
[[Business-Rules-Configuration]].

```mermaid
flowchart LR
    Input[World state + scenario modules + seed] --> Borough[BoroughClusterer]
    Borough --> Planner[ParcelCivicPlanner]
    Planner --> Premises[PremisesWorkplaceBuilder]
    Premises --> DB1[(SQLite society.db)]
    Premises --> Hydrator[CitizenDemographicsHydrator]
    Hydrator --> DB2[(Residents, households, contracts)]
    Hydrator --> Dunbar[DunbarGraphWeaver]
    Dunbar --> DB3[(Relationships)]
    DB3 --> Crew[ CrewScoutBootstrapper ]
    Crew --> Queries[SocietyQueries]
```

The generated records are authoritative in SQLite. In-memory slot, household,
and district dictionaries are intermediate generation inputs and are not a
replacement for the persisted tables.

## District and workplace detail

```mermaid
flowchart TD
    Archetypes[District archetypes] --> Metrics[precalculate_district_metrics]
    Metrics --> Percent[res_com_ind_perc and unit ranges]
    Percent --> Alloc[per-building allocation]
    Alloc --> Civic[run_civic_cadence_pass]
    Civic --> Workplace[PremisesWorkplaceBuilder]
    Classes[Building classes] --> Workplace
    Jobs[job_definitions] --> Workplace
    Workplace --> Slots[workplace_job_slots]
    Slots --> Hydrate[CitizenDemographicsHydrator]
    Hydrate --> Contracts[livelihood_contracts]
    Hydrate --> Routes[RouteRoundSeeder]
    Routes --> ServiceRoutes[(service_routes)]
```

`ParcelCivicPlanner` applies authored residential/commercial/industrial values
as independent per-building probabilities when creating unit allocations.
`PremisesWorkplaceBuilder` then expands authored staffing rosters into job
slots; `CitizenDemographicsHydrator` assigns residents and contracts.

`FamilyTreeWeaver` applies the configured `[spatial_influence]`
`kinship_clan_radius_m` through `SpatialRadiusIndex` when matching extended
family members. This keeps surname/ethnicity matching spatially bounded while
writing the resulting relationship edges to SQLite.

## Deferred-index and batch boundaries

The default reworked pipeline deliberately places secondary-index work between
bulk generation stages. `district_batch_size`, `sql_flush_batch_size`, and
`household_flush_batch_size` control transaction/queue boundaries; they do not
change authored population rules. `INDEX_WAVE_HOUSEHOLDS_RESIDENTS`,
`INDEX_WAVE_ESTABS_SLOTS`, and `INDEX_WAVE_REMAINING` are explicit
`DBManager.apply_index_wave()` calls. A missing or unknown stage is a
configuration error, not a request to silently use the legacy order.

## Service-route round seeding

After residents and livelihood contracts exist, `RouteRoundSeeder` reads the
manifest's `route_rounds` module and seeds persisted `service_routes`. Round
definitions configure staff roles and optional depot classes, delivery days,
time windows and action modes, optional collection schedules, patch mode,
districts per worker, and anti-collision penalties. The seeder discovers
matching workers from current livelihood contracts and depot/household
locations; service rows are keyed by worker, service, district, and day.

`patch_mode` supports `FIXED_TERRITORY` and `ROTATING_DAILY`. Fixed rounds keep
one district per worker; rotating rounds select districts across their patch
using the configured load penalties. `territory_mode` is independent of patch
mode and defaults to `COOPERATIVE`: `CONTESTED` reduces same-day/district
collision penalties to 15% of their configured values, while
`SHARED_MARKETPLACE` removes those two penalties and prefers the worker's base
district when it is available. The worker-overlap penalty remains in effect.

Routes with no depot classes can instead declare `operator_eligibility` and
`fulfillment_config` to seed un-premised operators. Eligibility supports age
and role limits, optional gender codes, and a per-district operator cap; route
rows for these operators may have a null `establishment_id`. Definitions with
a fulfillment config can target all active districts rather than only
residential districts. The core module defines cooperative delivery rounds;
the crime flavour overlays contested and shared-marketplace rounds without
replacing the core entries. Seeding creates schedules only; turn-time execution
and feedback are separate simulation behavior.

Some authored settings are not active seeding controls yet. In particular,
`staffing_coverage` and `seasonal_winter_multiplier` are present in the data,
but the current seeding path does not call the required-worker calculation or
read seasonal multipliers. Part-time status is currently derived from a
24-hour weekly-hours threshold; the authored `part_time_hours_ratio` is not
used by the seeder.

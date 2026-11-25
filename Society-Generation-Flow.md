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

After residents and livelihood contracts exist, `RouteRoundSeeder` identifies
roundsmen, insurance collectors, rent collectors, and eligible depot
establishments. The manifest's `route_rounds.json` defines delivery/collection
windows, fixed versus rotating patches, districts per worker, seasonal
multipliers, absence coverage, and anti-collision penalties. The seeder writes
`service_routes` rows keyed by worker, service, district, and day; it skips
when no eligible workers or residential districts exist. This is schedule
seeding only and is separate from turn-time route execution.

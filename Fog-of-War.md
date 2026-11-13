# Fog of War

The raw-to-perceived boundary is mandatory:

> Raw society data may be read by the model/query layer, but only the
> perception policy decides what the player can see.

## Request path

1. `city_view.gd` records the selected district in `GameState`.
2. `GameState.get_district_view()` calls
   `DistrictPerceptionFilter.get_perceived_district_view()`.
3. The filter reads canonical state and, for known districts, obtains raw
   records through `SocietyQueries`.
4. The filter resolves the relevant `knowledge_pools`/`intel_scores`, then
   masks, rounds, fuzzes, buckets, and marks stale data.
5. The resulting projection is passed to indicators and `ViewHost`.

Views must consume this projection. They must not query SQLite, call
`SocietyQueries` directly, or reconstruct intelligence status.

## Configuration ownership

`data_modules/core/spatial/districts/fog_of_war_rules.json` owns unknown masks,
stale thresholds, demographic rounding, and spatial indicator presentation.
Metric-specific perception rules are discovered from `profile.json` files under
`data_modules/` and are applied by the same filter. Every new key requires a
loader, validation, runtime consumer, and focused test.

For reusable observer-to-target scores and field exposure thresholds, use
[[Intelligence-and-Perception]]. `DistrictPerceptionFilter` remains the final
boundary even when a score has unlocked a field; score storage belongs in
`knowledge_pools`, not in a view projection.

Do not silently fall back when bucket or limit configuration is malformed:
log or fail explicitly so an information boundary cannot be weakened.

## Required checks

* Unknown districts contain no census, income, unemployment, or establishment detail.
* Known values use the configured rounding and any applicable profile
  perception policy.
* Stale boundaries are tested at exactly `N` and `N+1` days.
* Map indicators and dossiers render the same projection.
* Legacy views do not bypass the perception service.
* Intelligence scores are compartmentalized by observer and target and never
  become a global visibility flag.

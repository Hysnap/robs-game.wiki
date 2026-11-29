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
The filter obtains public/zero-score district fields from the `DISTRICT`
zero-score tier in `intel_exposure_rules.json`; there is no separate
`universally_known_fields` setting in the fog rules. Because that tier is
non-empty, districts are navigable at zero intel while their population,
economic, and metric details remain gated by the higher intelligence tiers.
Metric-specific perception rules are discovered from `profile.json` files
under `data_modules/` and are applied by the same filter. Every new key
requires a loader, validation, runtime consumer, and focused test.

For reusable observer-to-target scores and field exposure thresholds, use
[[Intelligence-and-Perception]]. `DistrictPerceptionFilter` remains the final
boundary even when a score has unlocked a field; score storage belongs in
`knowledge_pools`, not in a view projection.

When changing what players learn as knowledge grows, change the relevant
`scopes.<SCOPE>.thresholds` in `intel_exposure_rules.json`. Change the fog
rules only for how unexplored/stale data is masked or presented, metric
`profile.json` `perception` blocks for metric bucket/fuzz behavior, and
`map_overlay_profiles.json` for overlay-specific colors and buckets. The
district filter intersects metric presentation with the district's exposed
fields; a perception profile cannot independently unlock a hidden field.

Do not silently fall back when bucket or limit configuration is malformed:
log or fail explicitly so an information boundary cannot be weakened.

## Map overlays

The city map overlay is a presentation projection over the same perceived
district views used by indicators and dossiers. Overlay profiles are authored
in `data_modules/core/spatial/districts/map_overlay_profiles.json` and
registered by the active society manifest under `map_overlays`.

`MapOverlayProjector` exposes the ordered selector profiles and projects a
normalized payload:

```gdscript
{
    "overlay_id": String,
    "label_token": String,
    "mode": String,
    "districts": Dictionary,
    "legend": Array[Dictionary]
}
```

The current profiles are `NONE`, `INTEL_COVERAGE`, `POLICE_HEAT`,
`ZONE_HEALTH`, `DISPOSABLE_INCOME`, `UNEMPLOYMENT`, and
`ORG_JURISDICTION`. The projector applies perception thresholds, stale and
unexplored visual states, bucket colors, and organization-mandate coverage;
the renderer and HUD consume only this normalized projection. Selecting an
overlay is persisted in `world_state["ui_state"]["active_map_overlay"]`.

`ORG_JURISDICTION` is derived from active organization mandates and may
display assigned, overlapping, and unassigned territory. The legend is
generated from the profile plus any applicable stale, unexplored, or overlap
modifiers, so it must not be reconstructed in a scene.

## Required checks

* Unknown districts contain no census, income, unemployment, or establishment detail.
* Known values use the configured rounding and any applicable profile
  perception policy.
* Stale boundaries are tested at exactly `N` and `N+1` days.
* Map indicators and dossiers render the same projection.
* Map overlays consume perceived views and never read raw district data in the
  HUD or renderer.
* Legacy views do not bypass the perception service.
* Intelligence scores are compartmentalized by observer and target and never
  become a global visibility flag.

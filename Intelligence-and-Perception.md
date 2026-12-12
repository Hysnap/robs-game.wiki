# Intelligence and Perception

RobsGame separates raw society truth from the information available to the
player. `IntelManager` provides the reusable score and exposure layer;
`DistrictPerceptionFilter` applies those rules when preparing a view.

## Authoritative inputs

| Concern | Source |
|---|---|
| Score storage | `GameState.world_state["knowledge_pools"]` |
| Curve, scope, thresholds, and weekly decay | `data_modules/core/spatial/districts/intel_exposure_rules.json` |
| Metric registration and sink routing | `data_modules/core/impacts/intel_score/profile.json` and `routing_manifest.json` |
| Role-based inherited clearance | The active era/effective society chain's `job_definitions` module (`intel_clearance`) |
| Player-facing district masking and stale rules | `data_modules/core/spatial/districts/fog_of_war_rules.json` |

The active society manifest must register the intelligence rules module. Loaders
and filters fail explicitly when required rules are missing or malformed.

## Score lifecycle

1. An action or observation calls `IntelManager.apply_effort_impulse()`.
2. Distance, access permeability, observer organization size, and the target's
   half-saturation effort determine effective effort.
3. The hyperbolic curve raises the observer-to-target score toward, but not
   beyond, the configured asymptotic cap.
4. `INTEL_SCORE` is routed through `ImpactRouter` and
   `UniversalMetricSink`; the direct write fallback exists for isolated
   harnesses only.
5. `get_effective_score()` may inherit an organization's score using the
   observer role's clearance. `get_collective_score()` selects the best
   effective score across observers.
6. Weekly cooling and other ambient updates must preserve the 0–100 bounds.

Scores are compartmentalized by observer scope/id and target scope/id. They
must not be treated as global knowledge.

During starting-crew bootstrap, `CrewScoutBootstrapper` seeds personal
knowledge for the home district, personal anchors, direct contacts, and local
establishments. `IntelManager.share_actor_intel_with_org()` can then expand a
scope through `SocietyQueries` and transfer only knowledge the actor already
knows. The organization pool also receives configured public-directory and
HQ-radius seeds.

Disclosure is controlled by `disclosure_tiers` in
`intel_exposure_rules.json`. The slider is clamped to 0–1 and resolves to a
share ratio, maximum score cap, and localization token. The default starting
crew level is `0.8`; the configured tiers cap shared scores at 25, 55, 79, or
100 depending on the selected level. `SELF` aliases to the actor's resident
scope, while `ALL` enumerates the actor's existing pool entries.

## Exposure and projection

Each target scope defines ordered, inclusive `thresholds` in
`intel_exposure_rules.json`. `get_exposed_fields()` accumulates the `fields`
from every tier whose `min_score` is at or below the score; `"*"` unlocks the
whole record. `project_record()` returns an allowlisted copy and includes
`_measure_score`. Fuzz attenuation reduces configured noise as the score
rises, but the perception filter still owns the final player-facing
projection.

Entity existence normally requires reaching `existence_threshold`. There is
one deliberate exception: if a scope exposes any fields at score `0`, the
entity is considered known at score `0` too. Currently, `DISTRICT` has a
zero-score public-geography tier, so districts can be navigated before they
have been investigated. `ESTABLISHMENT`, `RESIDENT`, and `EVENT` have empty
zero-score tiers and still require positive discovery score.

### Current release tiers

The currently configured threshold progression is:

| Scope | Score | Newly exposed fields |
|---|---:|---|
| `DISTRICT` | 0 | District identity, borough, sector, grid/spatial data, and civic features |
|  | 1 | `type_title` |
|  | 20 | `active_population`, `total_households` |
|  | 40 | `unemployment_bucket_token`, `establishments_summary` |
|  | 60 | Zone-health, income, and police-heat bucket tokens |
|  | 80 | Raw police heat, zone health, unemployment, disposable income |
|  | 100 | All fields (`*`) |
| `ESTABLISHMENT` | 0 | No fields |
|  | 1 | Identity, name, category, district, street address |
|  | 20 | Capacity and worker-count bucket |
|  | 40 | Known employees and residents |
|  | 60 | All employees/residents and schedule window |
|  | 80 | Catchment and neighboring demographic summaries |
|  | 100 | All fields (`*`) |
| `RESIDENT` | 0 | No fields |
|  | 1 | ID, name components, gender |
|  | 20 | Age, role, home address/establishment, district |
|  | 40 | Employer and relationship details |
|  | 60 | Schedule, education, known household members |
|  | 80 | Wage, affinity, all household members |
|  | 100 | All fields (`*`) |
| `EVENT` | 0 | No fields |
|  | 1 | Event ID/type and district |
|  | 20 | Scheduled day and category |
|  | 40 | Establishment and venue |
|  | 60 | Known participants and estimated scale |
|  | 80 | All participants and security level |
|  | 100 | All fields (`*`) |

These are score thresholds, not individual disclosure flags. To release a
field later, add it to the desired scope's threshold tier; to release it
earlier, add it to a lower tier. Keep thresholds sorted and test values just
below, exactly at, and just above each changed boundary. Do not copy raw fields
into a view to bypass the allowlist.

### Changing information release

Use the owner that matches the information being changed:

1. **Entity fields as knowledge grows:** edit
   `scopes.<SCOPE>.thresholds` in
   `data_modules/core/spatial/districts/intel_exposure_rules.json`. The
   threshold field list controls reusable exposure and is cumulative.
   `discovery_floor` and `weekly_decay` affect how discovered knowledge is
   retained, not which fields a tier contains.
2. **District projection and unknown/stale presentation:** edit
   `data_modules/core/spatial/districts/fog_of_war_rules.json`. It owns
   unexplored masks, stale status, rounding, and related view presentation.
   The district's public fields at score zero now come from the `DISTRICT`
   zero-score tier above, not a duplicate `universally_known_fields` list in
   the fog rules.
3. **Metric-specific buckets/fuzz:** edit the metric's `profile.json`
   `perception` channels. The district filter applies these channels only
   when their target fields are also allowed by the district exposure tier.
4. **Map-only colors and buckets:** edit
   `data_modules/core/spatial/districts/map_overlay_profiles.json`; overlays
   still consume the perceived district projection.

For a new field, also verify the producer supplies it, the projection knows
how to shape it, and the relevant UI consumes the projected result. Test at
least the unknown/zero-score case, each changed threshold boundary, stale
knowledge where applicable, and full exposure. Relevant regression suites
include `test_intel_saturation_engine.gd` and `test_crew_intel_and_fow.gd`.

The current scopes are `DISTRICT`, `ESTABLISHMENT`, `RESIDENT`, and `EVENT`.
To add a scope or field:

1. Add the threshold and access rules to `intel_exposure_rules.json`.
2. Add any metric/profile or manifest registration required for score updates.
3. Add the loader and projection behavior in the owning system.
4. Add tests for unknown, each relevant threshold, stale/decayed, malformed,
   and fully exposed cases.
5. Update this page and [[Fog-of-War]].

## Developer rules

* Never expose raw society records directly to a scene or generated view.
* Never use a single global score for multiple observers.
* Keep score mutation in the impact path; keep field selection in
  `IntelManager`/perception services.
* Treat thresholds as inclusive (`score >= min_score`) and test boundary
  values explicitly.
* Keep organization sharing separate from direct personal knowledge; sharing
  must never create a score above the actor's known score or disclosure cap.

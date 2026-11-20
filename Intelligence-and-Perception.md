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
| Role-based inherited clearance | `data_modules/core/spatial/society/job_definitions.json` (`intel_clearance`) |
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

Each target scope defines threshold brackets. At a score below
`existence_threshold`, the target is unknown. At higher thresholds,
`get_exposed_fields()` unlocks only the configured fields; `project_record()`
returns an allowlisted copy and includes `_measure_score`. Fuzz attenuation
reduces configured noise as the score rises, but the perception filter still
owns the final player-facing projection.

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

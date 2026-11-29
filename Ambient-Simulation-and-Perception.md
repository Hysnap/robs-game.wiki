# Ambient Simulation and Perception

Ambient simulation updates raw state. Player-facing projections must pass
through the perception filter before reaching a view.

```mermaid
flowchart LR
    Cycle[SimController cycle start] --> Reset[ImpactRouter.dispatch_cycle_start]
    Reset --> State[GameState canonical truth]
    Tick[SimController turn/tick] --> Ambient[ImpactRouter.dispatch_ambient_tick]
    Ambient --> Sink[UniversalMetricSink.process_ambient]
    Ambient --> Decay[AmbientDecayProcessor]
    Sink --> State
    Decay --> State
    State --> Queries[SocietyQueries / state queries]
    State --> Filter[DistrictPerceptionFilter]
    Rules[fog_of_war_rules.json] --> Filter
    Profiles[metric profile perception rules] --> Filter
    Filter --> Projection[player-facing district projection]
```

The perception layer must be applied before raw district truth reaches a player
view. It can delay, fuzz, redact, or channel metrics according to authored
rules.

At the start of each `SimController.process_turn_cycle()`, the impact router
resets existing leaves for profiles with `tuning.reset_on_cycle: true`.
Ambient ticks remain a separate boundary event. Inventory decay scans resident,
establishment, and cache records, applies each commodity's authored decay
calculation to the entity-owned stock quantity, and adds any `degrades_to`
yield in the same inventory pool. It does not use a root-level inventory route.

```mermaid
sequenceDiagram
    participant Action as Observation/action
    participant Intel as IntelManager
    participant Router as ImpactRouter
    participant Sink as UniversalMetricSink
    participant State as knowledge_pools
    participant Filter as DistrictPerceptionFilter
    participant View as Prepared view payload

    Action->>Intel: apply_effort_impulse(observer, target, context)
    Intel->>Intel: distance/access/org-size saturation
    Intel->>Router: dispatch_delta(INTEL_SCORE)
    Router->>Sink: apply knowledge delta
    Sink->>State: store compartmentalized score
    Intel-->>Filter: effective score and exposed fields
    Filter-->>View: masked/projected record
```

Starting-crew knowledge is initialized before the first save. Each operative
receives home-district, personal-anchor, direct-contact, and local-venue
knowledge. `IntelManager.share_actor_intel_with_org()` expands configured share
scopes and applies the selected disclosure tier (share ratio and score cap)
before writing organization knowledge. Public civic landmarks, city-centre
venues, and commercial establishments within the configured HQ radius are
seeded directly for the crew organization.

# Ambient Simulation and Perception

Ambient simulation updates raw state. Player-facing projections must pass
through the perception filter before reaching a view.

```mermaid
flowchart LR
    Tick[SimController turn/tick] --> Ambient[ImpactRouter.dispatch_ambient_tick]
    Ambient --> Sink[UniversalMetricSink.process_ambient]
    Ambient --> Decay[AmbientDecayProcessor]
    Sink --> State[GameState canonical truth]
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

# Transit and Transport Route Planning

```mermaid
sequenceDiagram
    participant City as CitySpatialAdapter
    participant Planner as SpatialRoutePlanner
    participant Modes as transport_modes.json
    participant State as GameState.world_state
    participant Catalog as CommodityManager
    participant Primitive as ActionPrimitives
    participant Impact as ImpactRouter

    City->>Planner: deploy_transit_stops(world_state)
    Planner->>Modes: load road, mode, and stop-placement rules
    Planner->>State: store transit_stops
    State->>Catalog: load transport_profile.json leaves
    Primitive->>Planner: plan_route(origin, destination, options)
    Planner->>State: build district/road graph
    Planner->>Planner: select service and run policy-weighted A*
    Planner->>Planner: calculate access, wait, fare, time, and fatigue
    Planner-->>Primitive: route_plan
    Primitive->>State: move actor and retain route_plan in directive context
    Primitive->>Impact: dispatch travel-route impact
```

`GameState.initialize_fresh_state()` reads the three catalog roots from
`business_rules.cfg` and loads transport leaves separately from commodities
and recipes. `CitySpatialAdapter` deploys stops after ingesting districts;
stop placement is deterministic and is driven by each mode's strategy,
eligible road classes, minimum spacing, and district-density multiplier.

`MOVE_ACTOR` rejects an invalid destination or an unreachable route before
changing the resident's district. `AUTO` tries the configured fallback
hierarchy (`SERVICE_BLACK_CAB`, `SERVICE_MINI_CAB`,
`SERVICE_BUS_TRANSIT`, `SERVICE_WALK`), skipping services outside the calendar
era, unavailable required items, or unaffordable fares. An explicit service is
validated strictly and does not silently fall back.

The planner builds a graph from district anchors, junctions, road edges, and
access links. `SHORTEST`, `FASTEST`, `LEAST_POPULATED`, and `LEAST_POLICED`
change the A* edge cost; waypoint routing splits the journey into ordered
segments. Walk/bike-style modes use a direct graph journey. Stop-based modes
use origin access, service travel, and destination access legs. The returned
plan contains per-leg and total distance, duration, operational time, fare,
fatigue, crowd exposure, and police exposure.

Travel impact files under each service's `travel/` directory are evaluated
against distance units. Waiting time contributes operational time, while fare
and fatigue are applied through the route-plan impact contract. The route plan
is retained in directive context so feedback and later impact processing can
use the same computed journey.

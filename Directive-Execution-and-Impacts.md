# Directive Execution and Impacts

This is the staged player-order path. Docketed staff work has a separate
scheduler, and see [[Standing-Order-Hydration-and-Queue-Conflict]] for recurring
orders.

```mermaid
sequenceDiagram
    participant View as ViewHost / CityView
    participant Ops as OperationsController
    participant Sim as SimController
    participant Registry as TargetDomainRegistry
    participant Resolver as Pluggable target resolver
    participant Router as VerbRouter
    participant Pipeline as ActionPipelineRunner
    participant Primitive as ActionPrimitives
    participant Result as EngineResult
    participant Impact as ImpactRouter
    participant Sink as UniversalMetricSink
    participant State as GameState

    View->>Ops: execute_staged_cycle(queue)
    Ops->>Sim: process_turn_cycle()
    Sim->>Registry: resolve targets and scopes
    Registry->>Resolver: resolve category candidates
    Sim->>Router: dispatch directive
    Router->>Pipeline: run action pipeline
    Pipeline->>Primitive: execute registered steps
    Primitive-->>Result: success/failure and deltas
    Sim->>Impact: dispatch_delta()
    Impact->>Sink: apply_delta()
    Sink->>State: mutate canonical metric
    Sim-->>Ops: cycle report and feedback payload
    Ops-->>View: refreshed views and filed slips
```

`ConditionEvaluator` is used during target/directive validation and gate
evaluation. `DocketManager` handles scheduled staff work separately from the
staged directive queue. `EngineResult` is the normalized action result passed
through the feedback pipeline.

`TargetDomainRegistry` scans verb `target_scope.json` files and mounts
resolvers from `systems/target_resolvers/`. Resolver scripts return normalized
candidate dictionaries for catalog, obligation, obligation-type, and static
domains; they do not execute actions or mutate simulation state.

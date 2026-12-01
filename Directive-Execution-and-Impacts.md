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
    participant Feedback as FeedbackTranslator
    participant Records as OrgRecordLedger
    participant DB as SQLite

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
    Sim-->>Ops: cycle report and witnessed events
    Ops->>Feedback: triggers_to_slip_cards(events)
    Feedback-->>Ops: normalized feedback cards
    Ops->>Records: record cards as PENDING
    Ops->>Records: record diary memos as FILED / DIARY / DAY
    Records->>DB: insert org_records
    Ops->>View: push pending cards and refresh active view
```

`ConditionEvaluator` is used during target/directive validation and gate
evaluation. `DocketManager` handles scheduled staff work separately from the
staged directive queue. `EngineResult` is the normalized action result passed
through the feedback pipeline. `OperationsController` persists translated
feedback cards and diary memos through `OrgRecordLedger` before updating the
inbox and active view; the cards remain pending until filed or discarded.

`TargetDomainRegistry` scans verb `target_scope.json` files and mounts
resolvers from `systems/target_resolvers/`. Resolver scripts return normalized
candidate dictionaries for catalog, obligation, obligation-type, and static
domains; they do not execute actions or mutate simulation state.

`process_turn_cycle()` accepts an optional progress callback. `SimController`
emits one timeline-slice dictionary at each scheduled action, standing-order,
idle, rollover, or boundary step. The dictionary identifies the simulation day,
calendar date, hour bucket, phase, actor, verb, source district, target district,
step index, and progress ratio. `OperationsController` wraps these events,
adds a `bucket_changed` flag for hourly UI work, and forwards valid listeners
through `set_turn_slice_listener()`. It is an observational callback: it does
not bypass the staged directive queue or alter turn execution.

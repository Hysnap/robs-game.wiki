# Obligation and Settlement Lifecycle

```mermaid
sequenceDiagram
    participant Directive as Directive
    participant Sim as SimController
    participant Verb as VerbRouter / JSON verb
    participant Ledger as ObligationLedger
    participant DB as SQLite obligations
    participant Clock as CalendarHelper

    Directive->>Sim: execute_directive()
    Sim->>Verb: dispatch CREATE/COLLECT/SETTLE_OBLIGATION
    Verb-->>Sim: transfer result
    Sim->>Ledger: process_verb_impact()
    Ledger->>DB: create or adjust obligation
    Ledger->>Clock: validate rail and working-day clearance
    Ledger-->>Sim: immediate or pending settlement outcome
    Sim->>Ledger: process_daily_tick(next_sim_day)
    Ledger->>DB: deliver mail, clear floats, accrue, flag overdue
```

`CREATE_OBLIGATION` and `COLLECT_OBLIGATION` require a co-located target and
transfer `CASH` through the declarative verb pipeline. `SETTLE_OBLIGATION`
transfers the requested item and delegates financial timing to the ledger.
Physical cash can settle immediately; clearing rails create a
`PENDING_CLEARANCE` record until `process_daily_tick()` matures it. Rail
availability is era-windowed by the active scenario, and banking/postal
working days come from the same civic calendar.

# Operative Planning and Return-to-Base

The generated planner filters the shared staged queue for display and can set
an automatic return-to-base policy for the selected operative.

```mermaid
sequenceDiagram
    participant Planner as Generated action planner
    participant Queue as ActionQueuePresenter
    participant Cmd as UI command handlers
    participant State as GameState.world_state
    participant Ops as OperationsController
    participant Sim as SimController
    participant Route as SpatialRoutePlanner

    Planner->>Cmd: cycle_planner_operative
    Cmd->>Queue: set_active_operative_filter(operative_id)
    Queue-->>Planner: filtered staged queue and active operative display
    Planner->>Cmd: toggle_return_to_base
    Cmd->>State: mutate residents[operative].auto_return_to_base
    Planner->>Cmd: commit_turn_cycle
    Cmd->>Queue: get_staged_directives()
    Queue-->>Cmd: all staged directives, including unchecked rows
    Cmd->>Ops: execute_staged_cycle(all staged directives)
    Ops->>Sim: process_turn_cycle()
    Sim->>Sim: execute received staged directives in order
    Sim->>Route: plan automatic return for enabled operatives
    Route-->>Sim: route plan or explicit travel failure
    Sim->>State: advance the canonical day and persist snapshot
    Ops->>Queue: clear_staged_directives()
```

The planner filter is a presentation filter over the shared staged queue:
reordering and selection changes apply to the active operative's visible
sequence. Cycling advances through sorted active crew IDs and then returns to
the all-operatives view. Return-to-base can only be toggled for a selected
operative; the setting is stored on that operative's canonical resident
record.

The current commit path does not honor the queue's selection flags:
`cmd_commit_turn_cycle` reads the complete staged queue with
`get_staged_directives()`, and `OperationsController` clears the queue after
the cycle. Thus checked and unchecked directives are both executed and all
drafts are removed. Although `ActionQueuePresenter` exposes
`consume_selected_directives()` to execute checked rows while preserving
unchecked drafts, the commit command does not currently call it. Treat the
checkbox behavior as an implementation gap, not an execution filter.

At the end of every turn cycle, after staged directives (including failures and
strict-FIFO halts) and before the daily ledger tick, each crew resident with
`auto_return_to_base` enabled is routed to `base_district_id`, falling back to
the enterprise home district. A return is skipped when the operative is
already at base or no base is configured. Automatic returns are recorded as
ordinary travel resolution events and do not bypass route validation.

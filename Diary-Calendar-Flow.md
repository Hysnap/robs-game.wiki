# Diary Calendar Flow

```mermaid
sequenceDiagram
    participant Nav as Navigation bar
    participant View as Generated Diary / CalendarNavigator
    participant Host as ViewHost
    participant Ops as OperationsController
    participant Cmd as cmd_open_diary / cmd_diary_select_date
    participant Agenda as DiaryAgendaBuilder
    participant Ledger as ObligationLedger
    participant Queries as SocietyQueries
    participant Records as OrgRecordLedger
    participant DB as SQLite

    Nav->>Host: NAV_ROUTE(DIARY)
    Host->>Ops: dispatch_ui_command(open_diary)
    Ops->>Cmd: execute(payload)
    View->>Host: diary_select_date(sim_day or month_offset)
    Host->>Ops: dispatch_ui_command(diary_select_date)
    Ops->>Cmd: cmd_diary_select_date.execute(payload)
    Cmd->>Cmd: delegate to cmd_open_diary(keep_domain=true)
    Cmd->>Agenda: build_calendar_payload(world_state, current_day, payload)
    Agenda->>Ledger: read calendar events
    Agenda->>Queries: read crew-linked obligations
    Ledger->>DB: query event window
    Queries->>DB: query linked and standalone obligations
    Cmd->>Records: get_filed_inscriptions(org_id, DIARY, selected_day)
    Records->>DB: query FILED / ARCHIVED records
    Cmd-->>Host: bind calendar, counters, and inscriptions
    Host-->>View: update active Diary view
```

`CalendarHelper` owns date, holiday, and working-day rules.
`cmd_open_diary` owns the prepared view binding. `cmd_diary_select_date`
delegates to it with `keep_domain=true`; `DiaryAgendaBuilder` prepares the
perception-scoped calendar payload, while `CalendarNavigator` only renders it
and emits intent. The command also binds the current week, dispatched-order
count, and diary inscriptions for the selected simulation day. Private events
are omitted unless linked to the active crew, and event attendance re-enters
the standard order-composer path.

The life-cycle processor creates `LIFE_BIRTH`, `LIFE_DEATH`,
`ILLNESS_ONSET`, and `ILLNESS_OUTBREAK` rows in this same calendar stream.
Private family and illness events are subject to event intelligence thresholds;
public outbreak alerts are open. Daily resolution consumes activated life-cycle
impacts after `process_daily_tick()` advances the ledger. See
[[Life-Cycle-and-Demographics]] for scheduling, birth/death mutations,
illness records, and recovery behaviour.

## Diary and filed records

Turn feedback cards are persisted as `PENDING` organizational records before
they are pushed to the desk inbox. Turn diary memos are persisted directly as
`FILED` records scoped to the current simulation day. Filing a card updates its
record with the chosen domain and scope; the Diary view queries filed or
archived records for its selected day. The complete inbox and record lifecycle
is described in [[UI-Contracts#viewhost-and-inbox]] and
[[Persistence-and-Audit-Flow]].

## Turn task timing and feedback visibility

The simulation builds one chronological day queue from staged directives and
hydrated standing orders. Operative clocks start at 08:00; unassigned/player
tasks start at 09:00. An explicit `start_hour` takes precedence over
`time_window`; otherwise these window anchors are available: `EARLY_MORNING`
06:00, `MORNING` 08:00, `DAYTIME` 09:00, `MIDDAY` 12:00, `AFTERNOON` 13:00,
`EVENING` 18:00, `NIGHT` 22:00, and `LATE_NIGHT` 23:00. A task cannot start
before its actor's current clock, and its duration advances that clock by at
least 15 minutes (using `estimated_hours`, then `duration_hours`, then one
hour). This allows a long task to push a later window past its nominal anchor.
The combined queue sorts by hourly bucket, exact start time, descending
priority for equal start times, then stable insertion order.

Simulation feedback slips have a separate visibility filter from the
calendar's selected-day agenda. Crew actions/interactions, owned-establishment
events, co-located events where crew are present, and public/global/
jurisdiction calendar events are surfaced. Cohort or personal calendar events
are surfaced when they involve the crew or a first-degree associate, or their
event target is itself a witnessed district or owned establishment; unrelated
cohort events and unwitnessed remote NPC activity are suppressed. This feedback
filter does not change the calendar agenda query.

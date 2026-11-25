# Diary Calendar Flow

```mermaid
sequenceDiagram
    participant View as Generated Diary / CalendarNavigator
    participant Host as ViewHost
    participant Cmd as cmd_diary_select_date
    participant Agenda as DiaryAgendaBuilder
    participant Ledger as ObligationLedger
    participant Queries as SocietyQueries
    participant DB as SQLite

    View->>Host: diary_select_date(sim_day or month_offset)
    Host->>Cmd: dispatch UIActionCommand
    Cmd->>Agenda: build_calendar_payload(world_state, current_day, payload)
    Agenda->>Ledger: read calendar events
    Agenda->>Queries: read crew-linked obligations
    Ledger->>DB: query event window
    Queries->>DB: query linked and standalone obligations
    Agenda-->>Host: perception-scoped month and selected-day payload
    Host-->>View: bind_calendar(payload)
```

`CalendarHelper` owns date, holiday, and working-day rules.
`DiaryAgendaBuilder` owns the prepared payload; `CalendarNavigator` only
renders it and emits intent. Private events are omitted unless linked to the
active crew, and event attendance re-enters the standard order-composer path.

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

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

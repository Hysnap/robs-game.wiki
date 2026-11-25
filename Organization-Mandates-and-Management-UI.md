# Organization Mandates and Management UI

The management view presents mandate and organization data; the mandate
manager owns state changes and persistence. Horizon evaluation and manager
policy are shown in [[Mandate-and-Managerial-AI-Cycle]].

```mermaid
sequenceDiagram
    participant Nav as Navigation bar
    participant Host as ViewHost
    participant City as CityView
    participant Ops as OperationsController
    participant Open as cmd_open_management
    participant CreateCMD as cmd_create_org_mandate
    participant Assist as cmd_grant_mandate_assistance
    participant Revoke as cmd_revoke_org_mandate
    participant Mandates as OrgMandateManager
    participant AI as ManagerAIResolver
    participant Cohort as MandateCohortCatalog
    participant State as GameState.world_state
    participant DB as SQLite org_mandates
    participant Docket as Org management generated view

    Nav->>Host: action_clicked("NAV_ROUTE", MANAGEMENT)
    Host->>City: UIActionCommand(ROUTE_REQUEST)
    City->>Ops: dispatch_ui_command(command, view_host, context_refs)
    Ops->>Open: execute(payload, view_host, context_refs)
    Open->>Host: switch_to_domain("MANAGEMENT")
    Open->>State: read organizations, mandates, residents
    Open->>AI: evaluate dyadic collisions
    Open->>Cohort: build allocator catalog and mandate review
    Open->>Docket: bind prepared management payload

    Docket->>Host: action_clicked(action_code, payload)
    Host->>City: UIActionCommand(ACTION_CLICKED)
    City->>Ops: dispatch_ui_command(command, view_host, context_refs)
    Ops->>CreateCMD: execute(create_org_mandate payload)
    CreateCMD->>Mandates: create_mandate(world_state, spec)
    Mandates->>State: mirror mandate record
    Mandates->>DB: insert active mandate
    CreateCMD->>Open: refresh with keep_domain=true

    Ops->>Assist: execute(grant_mandate_assistance payload)
    Assist->>Mandates: grant_assistance_window(world_state, id, expiry)
    Mandates->>State: update assistance expiry
    Mandates->>DB: update active mandate
    Assist->>Open: refresh with keep_domain=true

    Ops->>Revoke: execute(revoke_org_mandate payload)
    Revoke->>Mandates: revoke_mandate(world_state, id, current_day)
    Mandates->>State: deactivate mandate
    Mandates->>DB: update active mandate
    Revoke->>Open: refresh with keep_domain=true
```

A mandate has a four-axis scope filter: `spatial`, `premises`, `commodities`,
and `verbs`. `*` is the wildcard for an axis. Planning horizons are `DAY`,
`WEEK`, `MONTH`, or `QUARTER`. The management view is a presentation projection:
it does not decide intervention authorization or mutate mandate state.
`OrgMandateManager` owns mandate normalization, persistence, assistance
windows, revocation, and remittance behavior. `ManagerAIResolver` owns
managerial policy decisions based on the adaptation-rules catalog.

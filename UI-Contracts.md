# UI Contracts

## Generated views

Generated views under `generated/ui/` expose stable contracts such as:

* `bind_data(data: Dictionary)` for current domain state
* `inscribe_entry(entry: Dictionary)` for diary, ledger, or docket entries
* `item_selected(target_route, filter_key)` for linked-list navigation
* `action_clicked(action_code)` for planner commands
* `action_clicked(action_code, payload)` for the navigation bar

Change the source schema under `data_modules/core/ui_schemas/` and regenerate.
Never edit generated output directly.

## Organization management docket

The `MANAGEMENT` navigation route opens the generated
`gen_org_management_docket.gd` view. Its source contract is
`data_modules/core/ui_schemas/views/org_management_docket.json`.

The view binds:

```gdscript
{
	"enterprise_title": String,
	"cycle_summary": String,
	"active_mandate_count": int,
	"arms_length_count": int,
	"organization_nodes": Array[Dictionary],
	"active_mandates": Array[Dictionary],
	"dyadic_collisions": Array[Dictionary],
	"allocator_catalog": Dictionary,
	"selected_mandate_review": Dictionary
}
```

Organization and mandate rows emit `item_selected`; action buttons emit
`action_clicked` for `create_org_mandate`, `grant_mandate_assistance`, and
`revoke_org_mandate`. `cmd_open_management.gd` prepares the payload from
`world_state["organizations"]`, `world_state["org_mandates"]`, resident
records, `ManagerAIResolver`, `HierarchyTreeProjector`, and
`MandateCohortCatalog`.

The management view now includes two prepared-data components:

* `HierarchyNavigator` renders a normalized tree from
  `HierarchyTreeProjector`. Nodes contain `node_id`, `parent_id`, `depth`,
  `node_type`, entity scope/id, labels, optional metrics and feedback digests,
  children, and an optional detail route. `KNOWN`, `STALE`, `TBC_BRIDGE`, and
  `TBC_LEAF` are presentation states; unknown middle tiers are contracted
  rather than exposed as raw hierarchy data. Drill-down emits
  `item_selected(detail_route, entity_id)`, while bridge investigation emits
  `action_clicked("INVESTIGATE_BRIDGE", node_data)`.
* `MandateAllocatorPanel` consumes `allocator_catalog` and
  `selected_mandate_review`. The catalog contains assignees, four scope axes
  (`spatial`, `premises`, `commodities`, `verbs`), mandate modes, and planning
  horizons. The composer emits `action_clicked("create_org_mandate", spec)`;
  review actions emit assistance and revoke commands. Unscouted districts are
  included in the catalog and flagged for reconnaissance rather than hidden.

`HierarchyTreeProjector.project_player_org_tree()` builds the player's
collated personnel/mandate tree. `project_external_org_tree()` applies
organization intelligence and contracts unknown hierarchy tiers into
`TBC_BRIDGE`/`TBC_LEAF` nodes. `MandateCohortCatalog.build_mandate_review_summary()`
reports lock/assistance state, target metrics, heat ceiling, and whether
reconnaissance is required.

## Unified UI command flow

Interactive generated controls do not call domain systems directly. Their
signals are translated by `ViewHost` into a `UIActionCommand` and emitted
through `ui_command_dispatched`:

```text
generated control signal
  -> ViewHost adapter
  -> UIActionCommand
  -> CityView
  -> OperationsController.dispatch_ui_command()
  -> ViewHost presentation update
```

`UIActionCommand` has four command types:

| Type | Meaning | Typical source |
| --- | --- | --- |
| `ROUTE_REQUEST` | Switch to a registered domain | Navigation bar |
| `ITEM_SELECTED` | Open a selected linked item | Docket linked list |
| `ACTION_CLICKED` | Perform a planner or inbox action | Action planner/inbox |
| `SLIP_FILED` | File a feedback card into a ledger | Feedback inbox |

`CityView` supplies presentation context such as the directive modal and
action component, then delegates the command to
`OperationsController.dispatch_ui_command()`. `ViewHost` must remain generic:
it adapts signals, mounts controls, binds prepared data, and emits commands;
it must not contain domain-specific routing or simulation behavior.

## ViewHost component registration

The active city bootstrap registers components as follows:

```gdscript
view_host.set_navigation_component(nav_bar)
view_host.register_view("DOSSIER", dossier_view)
view_host.register_view("FINANCE", finance_view)
view_host.register_view("DIARY", diary_view)
view_host.register_view("ROSTER", roster_view)
view_host.register_view("ESTABLISHMENT_DOCKET", establishment_view)
view_host.register_view("RESIDENTIAL_DOCKET", residential_view)
view_host.set_action_component(action_planner)
view_host.set_desk_inbox(feedback_inbox)
```

`set_navigation_component()` mounts the navigation bar and translates its
`action_clicked("NAV_ROUTE", {"domain": "..."})` signal into a
`ROUTE_REQUEST`. `set_action_component()` connects planner
`action_clicked(action_code)` signals. `register_view()` connects
`item_selected` and view-level `action_clicked` signals.

The active city bootstrap registers the cashbook ledger view under the
`FINANCE` domain; `CASHBOOK` describes the ledger's UI role, not the route key.
The pocketbook shell can provide a view variant from
`data_modules/core/ui_schemas/views/pocketbooks/`; generated scripts under
`generated/ui/core/pocketbooks/` are disposable compiler output. The other
schema-backed pocketbook domains are `DISTRICT_DOCKET`,
`ESTABLISHMENT_DOCKET`, `RESIDENTIAL_DOCKET`, `ROSTER`, and `DIARY`. Payloads
are prepared by the host/controller and must already be perception-filtered.

Registered content views are persistent. Switching domains detaches the
previous view from the `CONTENT` slot without freeing it. `ViewHost.cleanup()`
owns final destruction when the city view exits. The action component is
retrieved through `get_action_component()`; controllers must not look up shell
slots such as `"ACTION"` directly.

### Finance / cashbook open flow

The navigation bar routes finance requests to `FINANCE`. `CityView` registers
the shell-resolved `gen_cashbook_ledger.gd` under that domain, and
`cmd_open_finance` switches to it and binds the generated view's
`reported_cash` and `total_filed_expenses` fields.

`reported_cash` uses `world_state["player_knowledge"]["reported_cash"]` when
that key exists. Otherwise, the command derives the display amount from the
HQ establishment's `CASH` plus `CASH` held by establishments owned by the
crew organization, counting the HQ only once. `total_filed_expenses` comes
from `player_knowledge` and defaults to zero. This is a reported/establishment
cash projection, not a sum of the crew's personal cash. The current command
does not derive `total_filed_expenses` from `org_records`. The cashbook view
schema provides an inscriptions area populated from filed or archived
`OrgRecordLedger` records in the `FINANCE` domain.

## Family Bible contract

The navigation bar can route to the generated `FAMILY_BIBLE` domain. The
source schema is `data_modules/core/ui_schemas/views/family_bible.json`;
the pocketbook variant is under `data_modules/core/ui_schemas/views/pocketbooks/`.
Do not edit the compiled scripts under `generated/ui/`.

`cmd_open_family_bible` resolves a subject from `subject_resident_id`,
`resident_id`, or `filter_key`; if none is supplied, it selects the first
active crew resident in the player intel context. It calls
`SocietyQueries.get_subject_family_tree(subject_resident_id, player_context,
current_sim_day)`, which gates relative records using crew knowledge and
returns:

```gdscript
{
    "document_title": String,
    "enterprise_subtitle": String,
    "subject_resident_id": int,
    "subject_name": String,
    "subject_summary": String,
    "parents": Array[Dictionary],
    "spouses": Array[Dictionary],
    "siblings": Array[Dictionary],
    "children": Array[Dictionary],
    "extended_kin": Array[Dictionary],
    "crew_lineages": Array[Dictionary],
    "vital_records": Array[String]
}
```

The current generated schema renders `crew_lineages` and `vital_records`; it
does not yet render the returned categorized subject fields (`parents`,
`spouses`, `siblings`, `children`, and `extended_kin`). The schema includes an
inscriptions container, but `cmd_open_family_bible` does not currently bind
filed inscriptions.

## District dossier notes

`cmd_open_dossier` obtains the district projection from
`GameState.get_district_view()` and adds filed/archived `DOSSIER` inscriptions
scoped to that district. When filing a slip to `DOSSIER`, the filing command
uses the slip's district target, resolves an establishment target to its
district, or falls back to the currently selected district.

## Diary calendar binding

`cmd_open_diary` binds `current_week_tick`, `total_dispatched_orders`,
`calendar_payload`, and `inscriptions`. The inscription query is scoped to the
selected simulation day. `cmd_diary_select_date` delegates back to
`cmd_open_diary` with `keep_domain=true`; see
[[Diary-Calendar-Flow]] for the calendar and record lifecycle.

## Roster docket contract

The personnel view is the generated
`data_modules/core/ui_schemas/views/roster_docket.json` contract, compiled
through the active shell's view variant. `ViewHost` registers the generated
docket under the `ROSTER` domain and refreshes it from
`GameState.world_state` when the domain is selected.

The roster view accepts:

```gdscript
{"enterprise_title": String,
 "home_district_name": String,
 "crew_members": [{
            "resident_id": int,
            "name": String,
            "summary_line": String
        }
    ]
}
```

`crew_members` is a linked list. Selecting an operative emits
`item_selected("OPERATIVE_DETAIL", operative_id)` through the generated linked
list binder. `ViewHost` translates that signal into an
`ITEM_SELECTED` command, and `OperationsController` resolves the operative's
next docket. Missing or malformed list items are contract failures; an empty
list renders the localized masked-empty state. The roster schema has an
inscriptions container, but `cmd_open_roster` does not load persisted
inscriptions into it. Filed `ROSTER` notes for an individual are instead
queried by `cmd_operative_detail` and bound in that operative's dossier.

The visible dossier headers are authored as localization tokens
`UI_HDR_CREW_DOSSIER` and `UI_HDR_ACTIVE_OPERATIVES` in
`data_modules/core/localization/ui_strings.csv`; the compiled English
translation is regenerated from that source. Do not replace these tokens with
hard-coded scene labels.

### Operative dossier and planner controls

Selecting an active crew resident routes to the generated
`OPERATIVE_DOSSIER` domain. Its prepared payload is:

```gdscript
{
    "operative_name": String,
    "role_title": String,
    "current_location_name": String,
    "base_location_name": String,
    "return_to_base_status": String,
    "fatigue_display": String,
    "cash_display": String,
    "inventory_lines": Array[String],
    "inscriptions": Array[Dictionary],
    "navigation_links": Array[Dictionary],
}
```

The dossier reads the operative's canonical resident record and displays
current/base districts, the `auto_return_to_base` state, fatigue, cash, and
positive inventory quantities. It also binds filed/archived `ROSTER`
inscriptions filtered by the operative's resident ID. A non-crew resident
selected from the same roster route is sent to the residential docket instead.

The action planner binds `active_operative_display`, `return_to_base_display`,
and `staged_queue` in addition to its queue payload. `cycle_planner_operative`
cycles through sorted active crew IDs and the all-operatives view. While an
operative is selected, `toggle_return_to_base` flips that resident's
`auto_return_to_base` flag; the command refuses to mutate state while the
all-operatives view is active. The queue's visible row indices are translated
back to the shared underlying queue before reorder, remove, or selection
operations.

The action-planner schema also exposes `save_standing_order` and
`pause_standing_orders`. Save converts the selected directives for the active
numeric operative into a SQLite `standing_orders` row. Pause dispatches
`PAUSE_STANDING_ORDERS` for that operative and stamps a one-day exact simulation
day pause. Both commands require a selected single operative and route feedback
through the diary/inbox contract.

## Street residences docket

The `STREET_RESIDENCES` route is compiled from
`data_modules/core/ui_schemas/views/street_residences_docket.json` (with the
pocketbook variant under `views/pocketbooks/`). Its prepared payload is:

```gdscript
{
    "district_id": String,
    "district_name": String,
    "street_name": String,
    "units_summary": [{
        "establishment_id": int,
        "unit_door_number": String,
        "occupant_summary": String
    }]
}
```

`cmd_open_street_residences.gd` accepts a district/street pair or the
normalized `district_id::street_name` filter key, obtains the
perception-filtered unit list from `SocietyQueries`, and switches to the
generated domain. Empty or vacant units render localized summaries; the
linked-list selection routes to the residential docket. The generated view
only renders this prepared payload and must not read raw household/resident
rows.

## Sticky order pad and staged directives

`StickyOrderPad` is the composer-facing form boundary. It obtains registered
verbs, staff, targets, locations, contacts, and estimates from
`DirectiveComposerController`; it does not resolve simulation rules itself.
`open_for_district(district_id)` and `open_for_context({"target_district_id":
...})` require a non-empty district, and pinning emits a validated directive
through `directive_committed`.

The pad's **File** button emits the directive and closes the pad.
**Pin Another** emits the same validated directive but leaves the pad open for
another order; it clears target/location search text, resets the selected
contact to the first option, and carries the selected operative into the next
order when that operative is still available.

The generated action planner owns its `ActionQueuePresenter`. The planner can
add, reorder, remove, select/unselect, select-all, clear, and consume
directives. `consume_selected_directives()` returns selected directive
dictionaries and preserves unselected rows, but the active
`cmd_commit_turn_cycle` path instead reads the full queue with
`get_staged_directives()`. `OperationsController` then clears the queue after
execution, so checkbox selection currently does not filter execution and
unchecked drafts are not preserved. See
[[Operative-Planning-and-Return-to-Base]] for the active turn-cycle sequence.
`ViewHost.set_action_component()` connects planner actions to the unified
command signal without knowing planner-specific behavior.

## Turn progress presentation

`CityView` mounts a `TurnProgressBanner` and registers as the
`OperationsController` turn-slice listener. The banner presents the slice's
date/time, activity, and district movement, and pulses when the reported hour
bucket changes. The listener is observational: turn execution still runs
synchronously through `SimController`; the banner does not pace or pause the
simulation. `CityView` also starts a 20-second, presentation-only clock
interpolation across a 24-hour visual day on commit, but synchronous turn
execution is not delayed to let that clock render; the banner is hidden when
the turn-advanced signal fires or the city view exits. Although the banner
defines an optional bucket-pacing helper, the current turn path does not call
it.

## ViewHost and inbox

`ViewHost` registers views, switches domains, binds prepared data, sends
simulation results to the inbox, and files feedback into the selected domain.
The desktop inbox accepts normalized cards:

```gdscript
{
	"stationery_profile": "STICKY_NOTE",
	"destination": "DIARY",
	"display_text": "Task settled.",
	"tick": 1,
	"week": 1,
	"success": true,
	"author": "Runner Dispatch",
	"record_id": 42
}
```

`DesktopSlipStack.push_cards(cards)` accepts these cards. The top-card action
emits `top_card_action(action_id, card_payload)` with action IDs
`file_slip` and `discard_slip`. The record ID is present on cards persisted
from a turn; `ViewHost` forwards the action as a `UIActionCommand` to
`OperationsController`, which dispatches the matching command handler.

After a turn, `OperationsController` stores translated cards as `PENDING`
`org_records` rows, attaches the returned `record_id`, and then pushes them to
the inbox. `CityView` hydrates pending records for the crew organization after
mounting the inbox. `cmd_file_slip` either changes the pending row to `FILED`
with its selected destination/scope or inserts a directly filed record;
`cmd_discard_slip` marks a persisted card `DISCARDED` with disposal method
`BINNED`. Turn diary memos are stored as filed `DIARY` records separately.

The open handlers bind persisted inscriptions for `DOSSIER` by district,
`DIARY` by selected day, `FINANCE` by domain, and `OPERATIVE_DOSSIER` by
resident author ID. The `ROSTER` list and Family Bible open handlers do not
currently reload filed inscriptions. `ViewHost.show_feedback_inbox()` makes
the inbox and its containing canvas layer visible; presentation visibility
does not itself mutate `world_state`.

## Adding the inbox

1. Instance `res://scenes/ui/feedback/desktop_slip_stack.tscn`.
2. Pass it to `ViewHost.set_desk_inbox()`.
3. Ensure it is reachable from the active `ViewHost`.
4. On inbox creation, call `OperationsController.hydrate_pending_slips()` to
   restore persisted unread cards.
5. Push normalized simulation cards only.

The active city bootstrap already follows this path. Stationery and stack
rules come from the inbox manifest declared by the selected shell manifest.
`StationeryRenderer` builds cards from those authored definitions and palette
settings. Other shells may provide their own inbox and order-composer
manifests; do not hard-code a stationery manifest in a scene or controller.

## Navigation and page connections

The compiled navigation schema declares:

```gdscript
signal action_clicked(action_code: String, payload: Dictionary)
```

Each tab emits `NAV_ROUTE` with a `domain` payload. `ViewHost` converts that
to `UIActionCommand.CommandType.ROUTE_REQUEST`; the controller calls
`switch_to_domain()` and prepares any domain-specific payload, such as the
roster projection or selected district dossier.

Back buttons in sub-docket schemas currently declare
`route_requested(domain_token, target_page_name)`. If those controls are
used, they must be migrated to the same `action_clicked`/command contract or
given an explicit generic adapter in `ViewHost`; do not add page-specific
handlers to `ViewHost`.

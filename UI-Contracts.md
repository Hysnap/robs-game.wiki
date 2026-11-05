# UI Contracts

## Generated views

Generated views under `generated/ui/` expose stable contracts such as:

* `bind_data(data: Dictionary)` for current domain state
* `inscribe_entry(entry: Dictionary)` for diary, ledger, or docket entries
* `action_clicked(action_code: String)` for planner commands

Change the source schema under `data_modules/core/ui_schemas/` and regenerate.
Never edit generated output directly.

## Roster docket contract

The personnel view is now the generated
`data_modules/core/ui_schemas/views/roster_docket.json` contract, compiled to
`generated/ui/gen_roster_docket.gd`. The former `roster.json` /
`GenRoster` pair is retired. `ViewHost` creates the generated docket by
default under the `ROSTER` domain and refreshes it from `GameState.world_state`
when the domain is selected.

The roster view accepts:

```gdscript
{
	"enterprise_title": String,
	"home_district_name": String,
	"crew_members": [
		{
			"resident_id": int,
			"name": String,
			"summary_line": String
		}
	]
}
```

`crew_members` is a linked list. Selecting an operative emits
`operative_selected(operative_id)`, which `ViewHost` translates to
`item_selected("OPERATIVE_DETAIL", operative_id)`. Missing or malformed list
items are contract failures; an empty list renders the localized masked-empty
state. The docket also exposes an inscriptions container for field notes.

The visible dossier headers are authored as localization tokens
`UI_HDR_CREW_DOSSIER` and `UI_HDR_ACTIVE_OPERATIVES` in
`data_modules/core/localization/ui_strings.csv`; the compiled English
translation is regenerated from that source. Do not replace these tokens with
hard-coded scene labels.

## Sticky order pad and staged directives

`StickyOrderPad` is the composer-facing form boundary. It obtains registered
verbs, staff, targets, locations, contacts, and estimates from
`DirectiveComposerController`; it does not resolve simulation rules itself.
`open_for_district(district_id)` and `open_for_context({"target_district_id":
...})` require a non-empty district, and pinning emits a validated directive
through `directive_committed`.

`ViewHost` owns the staged queue after that signal. It can add, reorder,
remove, select/unselect, select-all, clear, and consume directives. Queue rows
are display data; `consume_selected_staged_directives()` returns selected
directive dictionaries for `OperationsController`, while unselected rows
remain staged. The host also forwards planner actions, feedback-card triage,
and filing events without putting presentation text into `SimController`.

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
	"author": "Runner Dispatch"
}
```

`DesktopSlipStack.push_cards(cards)` accepts these cards. The top-card action
emits `top_card_action(action_id, card_payload)` where `action_id` is `FILE` or
`DISCARD`; legacy filing and discard signals remain available.

`ViewHost.set_desk_inbox()` connects `slip_filed` and `top_card_action`.
`show_feedback_inbox()` makes the inbox and its containing canvas layer
visible, so feedback can be surfaced after a turn without changing canonical
state.

## Adding the inbox

1. Instance `res://scenes/ui/shells/filofax/desktop_slip_stack.tscn`.
2. Pass it to `ViewHost.attach_action_system()`.
3. Ensure it is reachable from the active `ViewHost`.
4. Push normalized simulation cards only.

The active city bootstrap already follows this path. Stationery and stack
rules come from
`res://data_modules/core/ui_schemas/stationary/manifests/filofax_1984_inbox.json`.

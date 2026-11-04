# UI Contracts

## Generated views

Generated views under `generated/ui/` expose stable contracts such as:

* `bind_data(data: Dictionary)` for current domain state
* `inscribe_entry(entry: Dictionary)` for diary, ledger, or docket entries
* `action_clicked(action_code: String)` for planner commands

Change the source schema under `data_modules/core/ui_schemas/` and regenerate.
Never edit generated output directly.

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

## Adding the inbox

1. Instance `res://scenes/ui/shells/filofax/desktop_slip_stack.tscn`.
2. Pass it to `ViewHost.attach_action_system()`.
3. Ensure it is reachable from the active `ViewHost`.
4. Push normalized simulation cards only.

The active city bootstrap already follows this path. Stationery and stack
rules come from
`res://data_modules/core/ui_schemas/stationary/manifests/filofax_1984_inbox.json`.

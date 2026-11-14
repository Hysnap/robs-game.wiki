# UI Widget and Binder Reference

Each schema row is processed twice:

* A **widget emitter** creates controls and stores them in the generated
  `_value_labels` dictionary.
* A **binder** writes values into those controls when `bind_data()` receives a
  payload.

The row `type` selects both sides. Type names are case-insensitive.

## Common row properties

| Property | Used by | Purpose |
|---|---|---|
| `id` | all | Unique generated control/key name. Use snake_case. |
| `type` | all | Widget and binder type. Defaults to `TEXT_METRIC`. |
| `field` | binders | Payload key to read. Rows without a field are display-only. |
| `token` | text/button/input widgets | Localization key for the label. |
| `autowrap` | label/button widgets | Enables word wrapping; defaults to `true`. |
| `default_text` | compiler token harvesting | Fallback localized text for a row token. |

## Supported types

### `TEXT_METRIC`

Creates a label/value row. The binder supports:
`STRING` (default), `INT`, `FLOAT`, `CURRENCY`, `PERCENT`, `DATE`, and
`TOKEN`. Use `suffix` for a literal suffix such as `" citizens"`.
Missing or null values display `UI_INTEL_MASKED_BLANK`.

```json
{
  "id": "population",
  "type": "TEXT_METRIC",
  "field": "active_population",
  "token": "UI_LBL_ACTIVE_POPULATION",
  "format": "INT",
  "suffix": " citizens"
}
```

### `HEADER_BLOCK`

Creates a title, optional subtitle, and optional separator. Use
`field` for the title and `subtitle_field` for the subtitle.
`show_separator` defaults to `true`.

### `HEADER_TITLE` and `HEADER_SUBTITLE`

Create standalone themed labels. They are useful when a schema needs a title
or subtitle without the complete header block. Bind them with a `field` when
runtime text is needed.

### `BADGE_STATUS`

Creates a centered themed status label. Bind its `field` with the normal
string/token behavior; `format: "TOKEN"` translates the payload value.

### `BUTTON`

Creates a localized button and emits `action_signal` when pressed.
`emit_args` is a GDScript argument expression, so quote string arguments and
use JSON/GDScript literals deliberately.

```json
{
  "id": "btn_back",
  "type": "BUTTON",
  "token": "UI_BTN_BACK_DOSSIER",
  "action_signal": "action_clicked",
  "emit_args": "\"NAV_ROUTE\", {\"domain\": \"DOSSIER\"}"
}
```

The navigation bar uses `action_clicked(action_code, payload)` and emits
`NAV_ROUTE` with a `domain` payload. `ViewHost` translates that event into a
`ROUTE_REQUEST` `UIActionCommand`; it does not switch pages from the raw
button signal.

The special expression `"SELECT_ALL"` toggles every entry in an action queue.

### `ITEM_LIST`

Creates an `ItemList` and binds an array of displayable values from `field`.
`min_height` defaults to `120`. Set `reorderable: true` only for an action
planner queue; this adds move-up, move-down, remove, and selection controls
backed by the generated queue API.

### `LINKED_LIST`

Creates a container of clickable buttons from an array of dictionaries.
Required item data is controlled by:

| Property | Default | Meaning |
|---|---|---|
| `key_field` | `establishment_id` | Item key emitted with the signal |
| `label_field` | `name` | Main button text |
| `sublabel_field` | `category_title` | Optional parenthesized text |
| `target_route` | `ESTABLISHMENT_DETAIL` | Route when `route_field` is absent |
| `route_field` | empty | Per-item route override |
| `action_signal` | `item_selected` | Signal to emit |

Each item must be a dictionary and must contain `key_field`. Missing keys are
contract errors, not silently ignored.

### `OPTION_DROPDOWN`

Creates an `OptionButton` from the string array in `options`.
The widget emitter is available, but there is currently no dedicated
`OPTION_DROPDOWN` binder. Binding therefore falls back to the text-metric
binder and does not populate/select options from a runtime field. Use static
`options` for now, or add a dedicated binder before depending on runtime
selection state.

### `SPIN_INPUT`

Creates a `SpinBox` with `min`, `max`, `step`, and `default_value`.
The binder copies a numeric value from `field`, or restores
`default_value` when the field is absent/null.

### `INSCRIPTIONS_CONTAINER`

Creates a container stored under the row id and used for dynamic notes.
An `INSCRIPTIONS` section is the preferred shorthand for a section-level
inscription area. Generated views with inscriptions expose
`inscribe_entry(entry)` and accept `text` plus an optional `author`.

## Compatibility aliases

The compiler accepts these compatibility aliases before dispatch:

| Alias | Canonical type |
|---|---|
| `LIST` | `ITEM_LIST` |
| `DROPDOWN` | `OPTION_DROPDOWN` |
| `CIVIC_SUMMARY` | `LINKED_LIST` |

Prefer canonical names in new schemas.

See [[UI-Compiler-Process]] and [[Creating-New-UI-Elements]].

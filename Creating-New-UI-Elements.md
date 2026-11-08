# Creating New UI Elements

Use this workflow when adding a generated page or a new row to an existing
page. The source of truth is the view schema, not `generated/ui/`.

## 1. Define the payload first

Choose the system/controller that owns the data and document the payload
shape before writing the schema. Keep the payload presentation-ready:

```gdscript
{
    "display_name": "North Ward",
    "active_population": 1842,
    "establishments_summary": [
        {
            "establishment_id": "pub_17",
            "name": "The Crown",
            "category_title": "Public House",
            "detail_route": "ESTABLISHMENT_DOCKET"
        }
    ]
}
```

Do not make a generated view query global state or perform simulation work.
The host/controller should call `bind_data(payload)` after preparing the
projection.

## 2. Add or select a schema

Create a JSON file in
`data_modules/core/ui_schemas/views/`. Use `_meta.target_class` for the
generated class name and give every row a unique `id`.

```json
{
  "_meta": {
    "target_class": "GenWardSummary",
    "extends": "VBoxContainer",
    "description": "Prepared ward summary"
  },
  "sections": [
    {
      "id": "identity",
      "rows": [
        {
          "id": "ward_header",
          "type": "HEADER_BLOCK",
          "field": "display_name",
          "show_separator": true
        }
      ]
    },
    {
      "id": "population",
      "header_token": "UI_HDR_WARD_SUMMARY",
      "rows": [
        {
          "id": "active_population",
          "type": "TEXT_METRIC",
          "field": "active_population",
          "token": "UI_LBL_ACTIVE_POPULATION",
          "format": "INT",
          "suffix": " citizens"
        }
      ]
    },
    {
      "id": "venues",
      "header_token": "UI_HDR_CIVIC_FEATURES",
      "rows": [
        {
          "id": "venue_links",
          "type": "LINKED_LIST",
          "field": "establishments_summary",
          "key_field": "establishment_id",
          "label_field": "name",
          "sublabel_field": "category_title",
          "route_field": "detail_route",
          "target_route": "ESTABLISHMENT_DOCKET",
          "action_signal": "item_selected"
        }
      ]
    },
    {
      "id": "signals",
      "type": "SIGNALS",
      "signals": [
        "item_selected(target_route, filter_key)"
      ]
    }
  ]
}
```

The compiler also auto-declares `item_selected(target_route, filter_key)` for
linked lists, but declaring it explicitly makes the contract easy to review.
Use a `SIGNALS` section for page actions such as
`action_clicked(action_code: String, payload: Dictionary)`. The canonical
navigation action is `NAV_ROUTE` with a `domain` payload; `ViewHost` converts
it into a `ROUTE_REQUEST` command.

## 3. Add localization tokens

Use a stable `UI_...` token for each visible label. Compilation appends missing
tokens to `data_modules/core/localization/ui_strings.csv`, using
`default_text` or the section/row id as the default. Review the generated CSV
entry and add translations as required.

## 4. Compile and inspect the generated class

Run:

```powershell
godot --headless --path . --script res://tools/ui_compiler/compile_all.gd
```

Inspect `generated/ui/gen_<schema-name>.gd` only as build output. If a widget
is missing or a value does not bind, fix the schema or the corresponding
emitter/binder under `tools/ui_compiler/`, then regenerate.

## 5. Mount and connect the page

Register the generated class in the same host/registry path used by the
existing domain pages. Mount it in the appropriate domain, connect its
declared signals, and pass the prepared payload to `bind_data()`.

For a linked list, the receiving controller should use the emitted route and
key to request the next prepared view. For a navigation button, emit the
declared action signal and let `ViewHost` create the command; do not put
controller logic in generated code.

## 6. Add focused verification

Add or update a headless test under `tests/` that verifies:

* the generated script loads and instantiates;
* declared signals exist;
* representative payload fields bind and format correctly;
* missing/null fields use the expected masked/default behavior;
* linked-list item dictionaries contain the required key;
* interactive signals emit the expected route/action arguments.

Run the focused test and then the UI pipeline tests when the change crosses
shared compiler or host behavior:

```powershell
godot --headless --path . --script res://tests/test_ui_pipeline_<page>.gd
```

## Adding a new widget type

1. Add `tools/ui_compiler/widgets/emit_<type>.gd` with a static
   `emit_build(row: Dictionary) -> Array[String]`.
2. Add `tools/ui_compiler/binders/bind_<type>.gd` with a static
   `emit_binding(row: Dictionary) -> Array[String]` when runtime data is
   needed.
3. Let the disk-scanned registries discover the files; no central switch is
   required.
4. Add a schema example and a focused test.
5. Update [[UI-Widget-and-Binder-Reference]] with every supported property and
   any limitations.

Keep generated output disposable and preserve the boundary: schemas describe
the view, emitters construct controls, binders map prepared data, and systems
own domain behavior.

See [[UI-Compiler-Process]] for the full build lifecycle.

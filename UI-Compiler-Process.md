# UI Compiler Process

The UI compiler turns authored JSON view schemas into runtime GDScript
controls. It is the boundary between data-authored UI layout and the
presentation code used by `ViewHost`.

## Pipeline

```text
data_modules/core/ui_schemas/views/*.json
                |
                v
tools/ui_compiler/compile_all.gd
                |
                v
tools/ui_compiler/ui_compiler.gd
       |                         |
       v                         v
widget_emitters.gd        binder_emitters.gd
       |                         |
       v                         v
widgets/emit_*.gd         binders/bind_*.gd
                \         /
                 v       v
generated/ui/gen_*.gd
                 |
                 v
ViewHost mounts and calls bind_data()
```

Run the complete build from the repository root:

```powershell
godot --headless --path . --script res://tools/ui_compiler/compile_all.gd
```

## What compilation does

For each `.json` file in
`data_modules/core/ui_schemas/views/`, `UICompiler.compile_schema()`:

1. Reads `_meta` to determine the generated class name and base class.
2. Scans `sections` and collects declared signals.
3. Auto-declares `item_selected(target_route, filter_key)` for linked lists
   when it is not already declared.
4. Creates the `build_ui()` function by dispatching each row to a widget
   emitter discovered from `tools/ui_compiler/widgets/emit_*.gd`.
5. Creates `bind_data(data: Dictionary)` by dispatching each row to a binder
   discovered from `tools/ui_compiler/binders/bind_*.gd`.
6. Adds section and row localization tokens to `ui_strings.csv`.
7. Writes `generated/ui/gen_<schema-name>.gd`.
8. Loads and instantiates the generated script, then verifies its signals.

`SIGNALS` sections participate in signal generation but do not create visible
controls. Sections with `type: "INSCRIPTIONS"` create a container and enable
the generated `inscribe_entry()` method. When `bind_data()` receives an
`inscriptions` array, it clears the existing inscription children and rebuilds
them from that array. If the key is omitted, the current entries are left as
they are; callers that treat inscriptions as a snapshot should therefore
include the key on every bind.

Emitter and binder registries are initialized once per process, cache scripts
by upper-case filename token, and fail visibly if the default text handler is
missing. Add a new widget by adding its emitter and, when runtime binding is
needed, its binder; do not extend a central type switch.

## Runtime contract

Generated views are presentation-only. A host or controller prepares a
dictionary and passes it to `bind_data()`. The schema field names must match
the keys in that dictionary. Domain logic, simulation changes, and payload
assembly belong in systems/controllers, not in generated files.

Interactive rows emit signals declared by the schema. The owning view or
`ViewHost` connects those signals to navigation, queue, or action handling.
For example, a linked list emits its route and item key; it does not fetch the
destination data itself.

## Generated files and localization

Never edit `generated/ui/` directly. Generated files are disposable compiler
output; edit the source schema or emitter instead and regenerate.

Every `token` and `header_token` is harvested into
`data_modules/core/localization/ui_strings.csv` if it is missing. Review new
defaults and translations after compilation, especially when adding a new
page.

## Failure modes

The compiler uses assertions and validation to fail visibly for missing
schemas, invalid JSON roots, unwritable output, failed generated-script loads,
or missing declared signals. An unknown widget type produces a warning and
falls back to `TEXT_METRIC`; treat that warning as a schema or emitter bug
rather than relying on the fallback.

After compilation, run the focused generated-view test for the affected page.
For a new view, add a headless test that checks its generated signals,
`bind_data()` payload, and any interactive contract.

See [[UI-Widget-and-Binder-Reference]] for row options and
[[Creating-New-UI-Elements]] for a complete authoring workflow.

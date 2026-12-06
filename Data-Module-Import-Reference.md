# Data Module Import Reference

The `.import` files adjacent to `localization/ui_strings.csv` are Godot
importer sidecars. They connect the text CSV source to generated translation
resources; they are not game-authored translation data.

## Current sidecars

There is one sidecar in each of `core`, `crime`, `uk_1870_1914`, and
`uk_1970_2000`, all configured with `importer = "csv_translation"` and
`type = "Translation"`. Each names its `source_file`, resource `uid`,
generated `files`/`dest_files`, and parameters:

| Parameter | Current meaning |
|---|---|
| `compress` | Translation resource compression setting (`1`) |
| `delimiter` | CSV delimiter setting (`0`, Godot's comma default) |
| `unescape_keys` | Whether to unescape localization keys (`false`) |
| `unescape_translations` | Whether to unescape translated text (`true`) |

The generated locale list differs by module; see
[[Data-Module-Translation-Reference]]. Change the source CSV through the
normal authoring workflow and let Godot maintain/reimport the sidecar and
resources. Avoid manually changing `uid`, `files`, or `dest_files`; stale
paths can leave the import graph inconsistent.

See [[Data-Module-CSV-Reference]] for the source-table contract.

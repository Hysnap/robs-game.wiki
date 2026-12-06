# Data Module CSV Reference

The current CSV files under `data_modules/` are localization sources named
`localization/ui_strings.csv`. They are imported by Godot's `csv_translation`
importer into `.translation` resources. These are distinct from the optional
commodity/verb bulk-import CSVs described in [[Data-Authoring]]; those examples
and their importer live under `tools/importers/`, not `data_modules/`.

## Current files and columns

| Module | Key column | Translation columns |
|---|---|---|
| `core` | `keys` | `en`, `en_GB`, `en_US`, `de_DE`, `fr_FR`, `es_ES`, `es_US` |
| `crime` | `key` | `en_GB` |
| `uk_1870_1914` | `keys` | `en`, `en_GB`, `en_US`, `de_DE`, `fr_FR`, `es_ES`, `es_US` |
| `uk_1970_2000` | `keys` | `en`, `en_GB`, `en_US`, `de_DE`, `fr_FR`, `es_ES`, `es_US` |

Rows use a stable, case-sensitive UI token (normally `UI_*`) in the first
column. Each remaining column is the human-readable value for that locale.
Blank values are permitted for overlay packs that rely on the base language
resources; do not treat an empty translation as a new token.

## Usage and limitations

* The active module chain loads base translations and then matching
  era/flavour overlays. A token's availability depends on the translation
  resources mounted for that chain.
* Keep tokens stable when changing copy. Runtime schemas and scripts refer to
  tokens, not the English text.
* Quote commas, newlines, and quotation marks according to CSV rules. The
  authoring tools parse quoted rows; avoid hand-splitting CSV on commas.
* The key header is inconsistent: three files say `keys`, while crime says
  `key`. Current readers use the first column and the bulk importer accepts
  either spelling, but standardizing the header requires coordinating all
  readers and tools.
* `tools/ui_compiler` may append missing tokens to the core UI string file.
  Run the compiler after adding tokens to UI schemas and check the resulting
  CSV diff; do not change token IDs just to alter displayed wording.

See [[Data-Module-Translation-Reference]] for the generated resources and
[[Data-Module-Import-Reference]] for each CSV import sidecar.

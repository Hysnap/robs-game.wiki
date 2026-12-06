# Data Module Translation Reference

Files ending in `.translation` under `data_modules/` are Godot-imported
translation resources, not editable text tables. Their source is the adjacent
`localization/ui_strings.csv`; Godot's `csv_translation` importer writes the
resource files listed by the CSV's `.import` sidecar.

## Current resources

| Module | Locale resources |
|---|---|
| `core` | `en`, `en_GB`, `en_US`, `de_DE`, `fr_FR`, `es_ES`, `es_US` |
| `crime` | `en_GB` |
| `uk_1870_1914` | `en`, `en_GB`, `en_US` |
| `uk_1970_2000` | `en`, `en_GB`, `en_US` |

## Usage and limitations

* Edit the corresponding `ui_strings.csv`, not the binary `.translation`
  resource. Reimport the CSV or run the Godot UI compiler as appropriate.
* Translation lookup uses stable token IDs. UI schemas, labels, and scripts
  must reference the same token spelling and case as the CSV.
* An overlay translation only supplies its listed tokens/locales; it is not a
  complete replacement for the base localization set.
* A `.translation` file is a build/import output. Do not hand-edit or copy
  binary resources between modules to repair a missing token.

See [[Data-Module-CSV-Reference]] for CSV columns and
[[Data-Module-Import-Reference]] for importer settings.

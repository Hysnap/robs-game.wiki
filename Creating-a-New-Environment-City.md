# Creating a New Environment (City)

Use the main menu's **New City** option to generate a city and its starting
society. The base scenario is selected by `data_modules/core/business_rules.cfg`
and its registered manifest. The map menu can select one era and one compatible flavour. Those layers can
replace or overlay scenario modules, including population, economy, district,
jurisdiction, and startpoint data; they are not merely layout modifiers.

## 1. Open the city creator

From the main menu, choose **New City**. The map menu collects generation
settings, then hands them to the city-generation loader. Choose **Back** to
return to the main menu without generating a city.

## 2. Choose a city name and seed

* **City Name** is required and allows up to 40 characters.
* **Seed ID** is required and allows up to 30 characters. The seed is used by
  city generation; keep it unchanged when you want to recreate the same layout
  with the same settings.

The map menu saves the submitted settings as JSON in `user://cities/`, using a
sanitized city-name/seed filename, and also replaces
`user://cities/last_generated.json`. The current menu has no preset browser or
load-preset control.

**Save-name limitation:** the entered city name is stored in this settings
JSON, but the current generation pipeline does not copy it into
`GameState.world_state.metadata`. Save-list metadata uses the world's city name
when one exists, otherwise it displays the generated save-slot ID. Do not rely
on the City Name field to rename the save slot.

## 3. Set the map size and zoning

* **City Radius** ranges from 6 to 25 and defaults to 14. The generated grid
  width and height are both set to twice this value. A larger radius produces
  a larger generation workload.
* **Vacant Block Chance** defaults to 5%. It is converted from a percentage to
  the fractional value used by the city configuration.
* **Residential**, **Commercial**, and **Industrial** are relative zoning
  weights. Their values are normalized automatically, so they do not need to
  add up to 100. At least one must be greater than zero.
* **Residential Density** selects one of the profiles registered in the
  active scenario's `archetypes` module. The standard profiles are suburban,
  balanced, and dense; the module supplies the labels and multipliers.

Some other layout settings exist in the configuration resource but are hidden
in the current menu. The menu applies its defaults for those settings.

## 4. Choose an era and flavour (optional)

The menu discovers installed eras by `era_manifest.json` and flavours by
`flavour_manifest.json`. Choose at most one from each selector; either may be
**None**. The flavour list is filtered by its optional `compatible_eras` and
the era's year/jurisdiction, so an unavailable pairing is not offered. The
current default pair is `core_era` + `core_flavour`.

The save records the selected order in `metadata.active_flavours`: era first,
then flavour. This metadata key remains the save-format compatibility field.
See
[[Scenario-Flavour-and-Module-Loading]] for merge behavior, current packs, and
the unregistered UK 1970-2000 startpoint.

## 5. Generate and open the city

Choose **Generate City**. The menu validates the required text fields and
zoning weights, saves the settings JSON, and opens the progress screen. The
loader selects the next available save slot and runs the generation pipeline:

1. Prepare the slot and its fresh SQLite society database.
2. Generate streets and the city layout from the selected settings and seed.
3. Initialize the scenario state and ingest generated districts.
4. Generate the society, choose a home district, and recruit the starting
   crew.
5. Save the world state, city layout, slot metadata, and society database.
6. Open the generated city view.

The generated save is stored under `user://saves/<slot>/`. Use **Continue
Game** from the main menu to choose a saved city later. If generation fails,
the progress screen reports an error; see the runtime logs for the failure
details. The settings JSON is written before generation starts, so it remains
available even if generation does not complete.

## Changing the authored environment

The map menu controls generated layout inputs and selects installed era and
flavour modules; it is not an editor for archetypes, buildings, population
rules, or scenario manifests. To change authored rules, update the owning data
module and base or layer manifest, then follow [[Society-and-Scenarios]] and
[[Data-Authoring]].

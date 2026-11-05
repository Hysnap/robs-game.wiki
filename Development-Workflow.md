# Development Workflow

## Key Development Rules

CORE RULES & CONSTRAINTS:
1. Enforce MVC design principals - 
a - Model: Manages the application's data, business logic, validation rules, and database interactions. It does not care how the data is displayed.
b - View: Handles the presentation layer and user interface elements (such as HTML pages, mobile screens, or graphical components). It displays data provided by the model.
c - Controller: Acts as the central brain or intermediary. It accepts user input, talks to the Model to update or fetch data, and decides which View to render next

2. SEPARATION OF CONCERNS: Strictly separate Atomic Entity Definitions (the nouns/json definitions, e.g., stationery files) from Scenario/Interface Manifests (the UI groupings) and Simulation Logic (SimController). Never mix UI styling or presentation data into core simulation rules.

3. MODULAR DESIGN: Design systems like Lego bricks. Favor component-based composition (child nodes like HealthComponent, Hurtbox) over monolithic 1,000-line scripts.

4. GODOT SCENE HIERARCHY: When generating or reviewing .tscn files, always ensure that parent nodes are declared strictly before their children to prevent parsing errors.

5. UI & TEXT FORMATTING: The ui_strings.csv file contains the translation text for all UI_LABELS in the code.  NO HARDCODING of labels or feedback text - except for developer development feedback items - should exist in the code. All formating will be controlled by the either the ui_string where it varies internationally or the  view/presentation layer.

6. TONE & CONTEXT: Maintain a direct, technical, and precise tone focused on clean GDScript, robust error handling, and data-driven scalability.

7. APPROACH: Before generating any code the concepts need to be discussed with potential issues and proposed approach clarified.  The editting should the be undertaken 1 file at a time. with  validation that the current version of the file in source is  the correct one.

8. FOLDER AND FILE Structure

 - all files in data_modules are config files, 
 - all files in tools are related to the compilation of the UI, 
 - all files in tests are headless code tests,
 - all files in systems/impacts control the implementation of changes to underlying measure triggered by actions(verbs) and  how they then alter after each tick, 
 - all files in systems/multilayer_info_loop are related to how data is delayed and obfustrated to provide fog_of_war and imperfect information, 
 - all files in system_society are related to the creation and population of the city_view and its map, 
 - all files in scripts/world are related to the custom implementation of city_crafter that using instructions from systems builds the underlying data model of the city, 
 - all files in scripts/world/camera control the cameras used in the environmetn, 
 - all files in scenes and its sub folders are pure presentation elements using godot and implementing godot best practice - they should contain no logic, and where possible defer to configs for actual formating and presentation elemetns, 
 - all files in resources hold relevant resources for use by the scenes to define colors and presentation elements for  the ui, 
 - files in reports and refactored are either  obsolete elements or  investigation code to validate the model and will not be presented in the final game, 
 - all files in generated/ui are the outputs of the ui_compiler based off the files in data_modules/core/ui_schemas/view, 
 - data_modules is divided into multiple folders holding Core configeration (in core), or Flavour configeration (in other folders like crime), within these folders 
 -- commodities hold config information on consumables,  durables and services , 
 -- containers contains the definitions for any form of packaging that commodities/consumables or commodities/durables can be put in,
 --  dialects hold text used to finese feedback messages to change tone and slang in use, 
 -- feedback contains the config files associated with presenting information back to the user, 
 -- impacts contains the measure specific rules to control changes triggered by verbs,   
 -- localization contains the db_labels file and the ui_strings file which handle label titles and translations along  with language specific (auto generated translation files), 
 -- recipes contains the config files that define and enable users to use the make action, 
 -- spatial contains all the manifest files that guide the mechanics,
 -- theme_profiles contains various pre-defined themes that can be applied to various elements in the ui, 
 -- ui_schemas contain the config files to construct any and all elements associated with the ui and referenced by any other code,
 -- verbs contains the definitions and associated impacts for all possible actions a user can undetake or ask subordinates to undertake.

## Ownership rule

Every change has one clear owner:

1. `data_modules/` describes content, limits, labels, feedback, and contracts.
2. `systems/` implements reusable mechanics, state, persistence, and routing.
3. `scripts/world/` builds the city model.
4. Controllers coordinate model requests and view payloads.
5. `scenes/` and generated views render prepared data and emit intent.
6. `tests/` verify contracts without becoming runtime dependencies.

The detailed dependency and contract map for these two directories is in
[[Tools-and-Tests-Reference]]. It records the source schema or runtime service
each tool/test consumes, the generated or observed output, and which failures
are expected versus regressions.

Do not solve a data problem with a view workaround, or a presentation problem
by changing simulation state. Views must not query SQLite, calculate impacts,
mutate `GameState`, or decide whether information is visible.

## Change sequence

1. Identify the owning layer and the narrowest source file.
2. Search for an existing helper, loader, schema, or test before adding logic.
3. Change authored data/configuration before generated output.
4. Keep errors explicit; do not silently fall back to permissive behavior.
5. Run the smallest relevant headless test.
6. Run generation/compiler checks when schemas or generated inputs changed.
7. Review the diff for unrelated files and generated artifacts.
8. Update this wiki when the workflow or contract changes.

## Generated files

Files under `generated/ui/` are compiler output. Change the source JSON schema
under `data_modules/*/ui_schemas/` and run the UI compiler. Do not edit
generated files directly.

## Review checklist

* Is the change in the correct directory?
* Is there one authoritative owner for each rule?
* Does any scene bypass a controller or perception service?
* Does any action bypass `ImpactRouter` and metric sinks?
* Is every configuration value loaded, validated, and used?
* Are raw model data and player-visible projections distinct?
* Are masked, stale, empty, and error cases tested?
* Are `reports/` and `refactored/` kept out of production dependencies?

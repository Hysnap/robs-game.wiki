# Development Workflow

## Ownership rule

Every change has one clear owner:

1. `data_modules/` describes content, limits, labels, feedback, and contracts.
2. `systems/` implements reusable mechanics, state, persistence, and routing.
3. `scripts/world/` builds the city model.
4. Controllers coordinate model requests and view payloads.
5. `scenes/` and generated views render prepared data and emit intent.
6. `tests/` verify contracts without becoming runtime dependencies.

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

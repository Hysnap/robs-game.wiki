# Development Workflow

## Architecture rules

RobsGame uses a data-driven MVC boundary:

1. `data_modules/` owns authored content, limits, labels, feedback, and UI
   contracts.
2. `systems/` owns reusable mechanics, state transitions, persistence, routing,
   validation, and perception.
3. `scripts/world/` owns CityCrafter and world construction.
4. Controllers coordinate model requests and prepared view payloads.
5. `scenes/` and `generated/ui/` render prepared data and emit user intent.
6. `tests/` verifies contracts without becoming runtime dependencies.

Views must not query SQLite, calculate impacts, mutate `GameState`, or decide
whether information is visible. Raw society data must pass through
`DistrictPerceptionFilter` before it reaches a player-facing view.

Keep atomic entity definitions, scenario manifests, UI schemas, and simulation
logic separate. Keep systems composable rather than adding unrelated behavior
to a large scene or controller script. In `.tscn` files, declare parent nodes
before their children.

User-facing labels and feedback belong in localization and authored feedback
configuration. Do not hard-code presentation text in systems or controllers
when a data contract can provide it.

## Repository boundaries

| Area | Responsibility |
|---|---|
| `data_modules/` | Core and optional authored scenario/configuration modules |
| `systems/` | Runtime domain services, state, persistence, routing, and audits |
| `scripts/world/` | City layout and world-model construction |
| `scenes/` | Presentation, scene composition, and user intent |
| `generated/ui/` | UI compiler output; never edit directly |
| `tools/ui_compiler/` | UI schema compiler and code emitters |
| `tests/` | Headless Godot contract and integration tests |
| `resources/` | Shared scene resources and presentation assets |

Within `data_modules/`, use the narrowest owner: catalogs under
`commodities/`, `containers/`, and `recipes/`; metric rules under `impacts/`;
feedback and dialect content under their respective directories; scenario and
world configuration under `spatial/`; and UI contracts under
`ui_schemas/views/` and `ui_schemas/stationary/`.

## Change sequence

1. Identify the owning layer and narrowest source file.
2. Search for an existing loader, helper, schema, or test.
3. Change authored source data before generated output.
4. Keep malformed input and runtime errors explicit; do not add silent
   permissive fallbacks.
5. Run the smallest relevant headless test.
6. Run the UI compiler when a UI schema or localization token source changes.
7. Review the diff for unrelated files and generated artifacts.
8. Update the relevant wiki page when a contract or workflow changes.
   Update [[In-Memory-State-Reference]] whenever a runtime state container,
   nested key, fallback token, or persistence boundary changes.
9. When engine features, project configuration, manifests, config sections, or
   CLI tools change, update the corresponding wiki truth page and remove stale
   names or values. Check [[Home]] and the index pages for broken or obsolete
   cross-references.

For authoring commodities, recipes, or macro verbs, use the
[[Developer-Authoring-Workbench]] workflow. For intelligence, perception, or
knowledge changes, update [[Intelligence-and-Perception]] and [[Fog-of-War]],
then test score thresholds and the raw-to-player projection boundary.

## Generated UI workflow

UI schemas under `data_modules/core/ui_schemas/views/` are compiled into
`generated/ui/`. Run the compiler from the repository root:

```powershell
godot --headless --path . --script res://tools/ui_compiler/compile_all.gd
```

The compiler also synchronizes localization tokens. Commit the generated
output with its source schema changes. Never edit generated scripts directly.
The Filofax order pad and inbox contracts are authored under
`data_modules/core/ui_schemas/stationary/manifests/`.

## Ownership and review checklist

* Is the change in the correct directory and does it have one authoritative
  owner?
* Does a scene bypass a controller, query SQLite, or read raw state?
* Does an action bypass `ImpactRouter` and the metric sinks?
* Is every configuration value loaded, validated, and used?
* Are raw model data and player-visible projections distinct?
* Are masked, stale, empty, malformed, and error cases tested?

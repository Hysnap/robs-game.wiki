## Current ownership

| Store | Authoritative owner | Boundary |
|---|---|---|
| `GameState.world_state` | `GameState`, with mutations by simulation and controller systems | Canonical in-memory simulation state and prepared runtime convenience data |
| `world_state.metadata` | `GameState` plus `SimController` | Persisted to JSON and mirrored into SQLite `world_metadata` |
| Society records | `DBManager` and society-generation systems | SQLite is authoritative; slot databases store generated people, households, contracts, relationships, and census views |
| Scenario module cache | `ScenarioManifestManager` | Rebuilt from manifest and authored modules; reset when scenarios change |
| SQLite connection and label cache | `DBManager` | One process-wide connection may be remounted to a save slot; close and reinitialize across slot changes |
| `knowledge_pools` and `player_knowledge` | `IntelManager`, `GameState`, and perception services | Persisted in state JSON; views receive filtered projections, never raw mutation access |
| District state | `CitySpatialAdapter`, society systems, and impact sinks | In-memory runtime district projections; authoritative generated census remains in SQLite |
| Impact sink registry | `ImpactRouter` | Rebuilt from routing configuration and registered sinks; not persisted |
| UI staged queue | UI/action pipeline controllers | Passed through the staged-order contract; assignee and target IDs must retain their declared types |

Database tables and views are declared by the numbered modular SQL files
selected by the scenario manifest.

## Current SQLite invariants

* `db_schema` is required in the active manifest.
* `extra_schema_dir` is optional and may contribute scenario overlay SQL.
* Schema files are crawled recursively and sorted by numeric tier prefix.
* Views are dropped before tables during a reset.
* Foreign keys are enabled for society generation.
* The active `db_labels` dictionary and matching flavour label overlays must
  load after core/overlay schema creation. Taxonomy harvesting is an
  authoring-time synchronization step, not part of runtime database setup.
* OCEAN values are resident columns in the modular resident table.
* Census and entity overview data is exposed through SQL views rather than
  reconstructed ad-hoc in scenes.

## Validation limitation

Godot is not available on the current PATH, so I could not execute the repository’s headless tests. This is a static audit based on production scripts, authored data, routing configuration, SQLite schema, tests, and repository documentation. 
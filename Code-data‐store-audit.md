| Store | Type | Control/owner | Main risk |
|---|---|---|---|
| `GameState.world_state` | `Dictionary` | [game_state.gd](H:/GodotGames/robs-game/systems/game_state.gd:44), persisted by [save_manager.gd](H:/GodotGames/robs-game/systems/save_manager.gd:52) | Schema is inconsistent across systems |
| `world_state.metadata` | `Dictionary` | `GameState`, `SimController`, SQLite `world_metadata` | JSON and SQLite must remain synchronized |
| `world_state.obligations` | Expected `Array` | [game_state.gd](H:/GodotGames/robs-game/systems/game_state.gd:46) | Startpoint supplies a `Dictionary`, not an array |
| `world_state.staff` | `Dictionary&lt;String, Dictionary&gt;` | `GameState`, `CitySpatialAdapter`, legacy impact profiles | Conflicts with canonical `residents` model |
| `world_state.residents` | `Dictionary&lt;int, Dictionary&gt;` | action pipeline, crew bootstrapper, UI commands | Created later; absent during initial state |
| `world_state.establishments` | `Dictionary&lt;int, Dictionary&gt;` | action pipeline, crew bootstrapper | Competes with district `venues` |
| `world_state.inventory` | `Dictionary&lt;String, Dictionary&gt;` | ambient decay and inventory impact routing | Separate from per-entity inventories |
| `resident.inventory` / `establishment.inventory` | `Dictionary&lt;String, float&gt;` | action pipeline helpers | Not processed by ambient decay |
| `world_state.knowledge_pools` | Nested `Dictionary` | `IntelManager`, perception filters | Generally well-bounded, but dynamically created |
| `world_state.districts` | `Dictionary&lt;String, Dictionary&gt;` | generation, impacts, views | Raw truth also exists in SQLite |
| Scenario cache | Static dictionaries | [scenario_manifest_manager.gd](H:/GodotGames/robs-game/systems/scenario_manifest_manager.gd:7) | Global cache must be reset between scenarios |
| SQLite connection | Untyped static object | [db_manager.gd](H:/GodotGames/robs-game/systems/db_manager.gd:10) | One process-wide connection can be remounted to another save slot |
| UI staged queue | `Array[Dictionary]` | [action_queue_presenter.gd](H:/GodotGames/robs-game/scenes/ui/components/action_queue_presenter.gd:9) | Assignee IDs require exact type equality |
| Impact sink registry | Static `Dictionary` | [impact_router.gd](H:/GodotGames/robs-game/systems/impacts/impact_router.gd:8) | Profiles and routing manifest disagree |

## Validation limitation

Godot is not available on the current PATH, so I could not execute the repository’s headless tests. This is a static audit based on production scripts, authored data, routing configuration, SQLite schema, tests, and repository documentation. 
# Architecture

## Runtime layers

```text
scene/view
  -> controller
  -> model/system
  -> canonical state or persistence
  -> prepared view payload
```

`GameState` owns live state. `DBManager` owns SQLite persistence.
`SocietyQueries` reads authoritative society records. `systems/impacts/`
applies metric changes through sinks. `systems/multilayer_info_loop/` produces
player-permitted projections.

## City creation

`MapMenu` sends settings to `CityGeneratorLoader`, which generates the spatial
layout, initializes `GameState`, ingests the layout, generates society passes,
initializes SQLite, and saves the new slot. The loader then opens the city view.
Continue/load restores the saved state, database, and optional visual layout.

## Directive execution

1. A view or `DocketManager` sends a directive to `SimController`.
2. `SimController` asks `VerbRouter` to resolve aliases and dispatch an action.
3. The `action_*.gd` script validates the request and calculates configured
   deltas, returning an `EngineResult`.
4. `ImpactRouter` dispatches each delta to the matching `sink_*.gd`.
5. Sinks mutate canonical state; the normalized result returns to the view.
6. Ambient heartbeats use the same impact router and sink path.

Actions do not own global metric state. Sinks do not decide which UI initiated
an action.

## Catalog and scenario loading

`CommodityManager` recursively loads commodities, containers, and recipes.
`ScenarioManifestManager` reads the CFG-selected society manifest, validates
registered paths, parses JSON modules, and caches them. `TaxonomyHarvester`
normalizes labels and `DBManager` stores generated society data in
`user://game_society.db`.

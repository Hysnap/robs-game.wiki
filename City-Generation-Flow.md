# City Generation Flow

The map menu saves settings before handing off to the asynchronous generator.
See [[Creating-a-New-Environment-City]] for the user-facing controls and
[[Society-Generation-Flow]] for the population-building stages.

```mermaid
sequenceDiagram
    participant Map as MapMenu
    participant Loader as CityGeneratorLoader
    participant Gen as CityGenerationController
    participant Save as SaveManager
    participant Manifest as ScenarioManifestManager
    participant Crafter as CustomCityCrafter
    participant State as GameState
    participant Adapter as CitySpatialAdapter
    participant Society as SocialNetworkGenerator
    participant DB as DBManager / SQLite
    participant Crew as CrewScoutBootstrapper

    Map->>Save: write city settings under user://cities/
    Map->>Loader: pending_city_settings incl. era/flavour active_flavours
    Loader->>Gen: run_pipeline(seed, next slot, settings)
    Gen->>Manifest: classify and mount core -> era -> flavour
    Gen->>Save: prepare_new_slot(slot)
    Gen->>Crafter: generate_city_async(seed)
    Gen->>Crafter: apply settings matching CityConfiguration properties
    Crafter-->>Gen: generated streets and wards
    Gen->>State: initialize_fresh_state(selected_layers)
    Gen->>Adapter: ingest_citycrafter_generation()
    Adapter-->>State: canonical districts and spatial metadata
    Gen->>Society: generate_city_society()
    Society->>DB: schema, labels, premises, people, contracts, ties
    Society-->>Gen: society generation complete
    Gen->>Adapter: resolve_verified_home_district()
    Adapter-->>State: home district
    Gen->>Crew: scout_and_bind_starting_crew()
    Crew->>Queries: resolve crew contacts and establishment anchors
    Crew->>Intel: seed personal knowledge and share to crew organization
    Intel->>State: persist knowledge_pools and crew affiliations
    Crew->>DB: bind operative contracts
    Gen->>Save: save_game(slot, city layout)
    Save-->>Loader: completed or failed
    Loader->>Loader: open city view on success
```

Progress callbacks are emitted by `CityGenerationController`; society
generation supplies nested progress for its population stages. The temporary
city-crafter node is attached to the scene tree only while asynchronous
generation requires it and is removed before completion.

The map-menu settings and the generated save are separate: settings are written
before generation starts, while the loader chooses the next available save
slot. The map menu selects at most one era and one compatible flavour. The
ordered slugs are stored under the historical `active_flavours` key, then
validated and classified by manifest filename. Save loading restores the same
core -> era -> flavour order.

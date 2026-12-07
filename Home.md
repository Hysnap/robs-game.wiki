# RobsGame Wiki

RobsGame is a Godot 4.7, data-driven, turn-based economic and society
simulation. This wiki is the single source of truth for project guidance.

## Start here

### Play the game

* [[How-to-Play]] - a plain-language introduction to the city, your crew, orders,
  turns, money, and the information available to you

### Implement or review code

* [[Development-Workflow]] - ownership rules and change workflow
* [[Architecture]] - runtime boundaries and component relationships
* [[Systems-Reference]] - system responsibilities aligned to game progress
* [[Function-Directory]] - current callable signatures and process ownership
* [[Core-Configuration-and-System-Function-Library]] - one index for configuration families and runtime function folders
* [[Business-Rules-Configuration]] - each active config key, its current value, and supported entries
* [[Scenario-Flavour-and-Module-Loading]] - era/flavour selection, module layering, and save behavior

### Understand a runtime flow

* [[Process-Flows]] - index of focused, individual process-flow pages
* [[Actions-and-Impacts]] - actions, primitives, impact routing, and metric mutation
* [[Standardised-Modular-Verb-System-Specification]] - declarative verb contract
* [[Fog-of-War]] - district masking and raw-to-perceived boundaries
* [[Intelligence-and-Perception]] - knowledge, exposure, disclosure, and decay

### Start a new environment

* [[Creating-a-New-Environment-City]] - generate a new city from the map menu,
  choose its layout inputs, and understand the resulting save

### Author data or UI

* [[Data-Authoring]] - choose and add authored content
* [[Data-Module-JSON-Reference]] - JSON module families and loader contracts
* [[Commodity-Data-Modules]] - commodity, recipe, container, impact, and
  transport profile fields and limits
* [[Data-Module-SQL-Reference]] - SQL files and schema execution order
* [[Data-Module-CSV-Reference]] - localization source CSVs and columns
* [[Data-Module-Translation-Reference]] - imported translation resources
* [[Data-Module-Config-Reference]] - ConfigFile sections and overlays
* [[Data-Module-Import-Reference]] - Godot CSV import sidecars
* [[Developer-Authoring-Workbench]] - validated WIP/live authoring workflow
* [[Creating-New-UI-Elements]] - schema-to-view authoring
* [[UI-Contracts]] - generated controls and command contracts
* [[UI-Compiler-Process]] - compilation lifecycle
* [[UI-Widget-and-Binder-Reference]] - widget and binder contracts
* [[Society-and-Scenarios]] - manifests, city data, and overlays

### Inspect state and verify

* [[In-Memory-State-Reference]] - canonical `world_state`, caches, and persistence
* [[Database-Schema]] - SQLite tables, relationships, and indexes
* [[Testing-and-Verification]] - completion checks and headless tests
* [[Tools-and-Tests-Reference]] - compiler, audit, and test pipelines

The [[Architecture]] page includes the current component relationship,
generation sequence, and directive/feedback sequence diagrams.

## Documentation rule

Update the relevant page in this wiki when behavior or a workflow changes.
The repository root `README.md` is only a landing page; runtime directories
must not contain replacement README or HOWTO guides.

## Repository map

| Area | Purpose |
|---|---|
| `data_modules/` | Authored scenario data and configuration |
| `systems/` | Runtime domain services and state transitions |
| `scenes/` | Presentation, scene composition, and user intent |
| `generated/ui/` | Compiler output; never edit directly |
| `scripts/world/` | City/world construction |
| `tests/` | Headless SceneTree verification |
| `tools/` | Build, generation, and validation utilities |

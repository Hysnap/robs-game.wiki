# RobsGame Wiki

RobsGame is a Godot 4.7, data-driven, turn-based economic and society
simulation. This wiki is the single source of truth for project guidance.

## Start here

* [[Development-Workflow]] - setup, ownership rules, change workflow, and review
* [[Architecture]] - runtime boundaries and major data flows
* [[Process-Flows]] - core runtime process-flow diagrams and system hand-offs
* [[Systems-Reference]] - system files, function contracts, mechanic groups, and game-progress involvement
* [[Function-Directory]] - current functions, parameters, and process ownership by file
* [[In-Memory-State-Reference]] - canonical world state, runtime caches, schemas, and persistence boundaries
* [[Database-Schema]] - complete SQLite society database tables, views, indexes, and relationships
* [[Testing-and-Verification]] - focused headless tests and completion checks
* [[Tools-and-Tests-Reference]] - tool pipelines, test dependencies, inputs, outputs, and expected failures
* [[Creating-New-UI-Elements]] - step-by-step UI authoring and verification
* [[Data-Authoring]] - choose the right module and add authored content
* [[Core-Configuration-and-System-Function-Library]] - indexed catalogue of core configuration files, runtime function folders, valid entries, and creation patterns
* [[Actions-and-Impacts]] - verbs, impact definitions, and metric sinks
* [[Standardised-Modular-Verb-System-Specification]] - verbs, impact definitions, and metric sinks
* [[Fog-of-War]] - district intelligence and the raw-to-perceived boundary
* [[Intelligence-and-Perception]] - reusable knowledge scores, exposure thresholds, and decay
* [[Developer-Authoring-Workbench]] - WIP/live authoring workflow for commodities, recipes, and verbs
* [[UI-Contracts]] - generated UI and the Filofax inbox contract
* [[UI-Compiler-Process]] - schema-to-generated-view compilation lifecycle
* [[UI-Widget-and-Binder-Reference]] - widget types, row properties, and payload binding
* [[Society-and-Scenarios]] - manifests, city data, and optional overlays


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
| `reports/`, `refactored/` | Investigation and migration work, not production dependencies |

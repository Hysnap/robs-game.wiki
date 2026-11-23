# RobsGame Wiki

RobsGame is a Godot 4.7, data-driven, turn-based economic and society
simulation. This wiki is the single source of truth for project guidance.

## Start here

### Implement or review code

* [[Development-Workflow]] - ownership rules and change workflow
* [[Architecture]] - runtime boundaries and component relationships
* [[Systems-Reference]] - system responsibilities aligned to game progress
* [[Function-Directory]] - current callable signatures and process ownership
* [[Core-Configuration-and-System-Function-Library]] - one index for configuration families and runtime function folders

### Understand a runtime flow

* [[Process-Flows]] - boot, generation, directives, turn, feedback, and mandate paths
* [[Actions-and-Impacts]] - actions, primitives, impact routing, and metric mutation
* [[Standardised-Modular-Verb-System-Specification]] - declarative verb contract
* [[Fog-of-War]] - district masking and raw-to-perceived boundaries
* [[Intelligence-and-Perception]] - knowledge, exposure, disclosure, and decay

### Author data or UI

* [[Data-Authoring]] - choose and add authored content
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

### Recent implementation references

* [[Society-and-Scenarios#street-addresses-and-residential-drill-down]] -
  generated streets, residential units, and perception-filtered address views
* [[UI-Contracts#street-residences-docket]] - source schema and prepared payload
  for the street/building residential drill-down
* [[Process-Flows#society-generation-passes]] - current generation order,
  including workplace, housing, demographic, and anchor allocation
* [[Testing-and-Verification#focused-validation]] - focused checks for the
  latest hierarchy, cohort allocation, management, and street-residence work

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

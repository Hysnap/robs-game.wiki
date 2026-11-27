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
* [[Scenario-Flavour-and-Module-Loading]] - flavour selection, module layering, and save behavior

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

* [[How-to-Play]] - player guide for operating a crew and reading the city's
  changing economic and social conditions
* [[Diary-Calendar-Flow#diary-and-filed-records]] /
  [[Persistence-and-Audit-Flow#organizational-paper-trail]] - persisted turn
  slips, inbox filing, and domain inscriptions
* [[Society-and-Scenarios#historical-economy-liquidity-and-behavioural-profiles]] -
  historical UK tax and benefit regimes, resident cash, household caches,
  and individual behavioural drains
* [[Weekly-Economy-Rollover]] - week-boundary wage, benefit, housing, district
  liquidity, and idiosyncratic behaviour processing
* [[Testing-and-Verification#focused-validation]] - macro-economic liquidity
  and historical fiscal-regime headless verification
* [[Society-and-Scenarios#street-addresses-and-residential-drill-down]] -
  generated streets, residential units, and perception-filtered address views
* [[UI-Contracts#street-residences-docket]] - source schema and prepared payload
  for the street/building residential drill-down
* [[Society-Generation-Flow]] - current generation order,
  including workplace, housing, demographic, and anchor allocation
* [[Testing-and-Verification#focused-validation]] - focused checks for the
  latest hierarchy, cohort allocation, management, and street-residence work
* [[Society-Generation-Flow#service-route-round-seeding]] and
  [[Diary-Calendar-Flow#turn-task-timing-and-feedback-visibility]] - current
  route territory options, continuous day scheduling, and feedback visibility
* [[Testing-and-Verification#focused-validation]] - crime route overlay,
  timeline spillover, and witness-filter regression test
* [[Society-and-Scenarios#generation-performance-and-service-rounds]] -
  deferred-index generation, phased batching, benchmark coverage, and
  route-round seeding
* [[Testing-and-Verification#city-generation-performance]] - the radius-10
  headless benchmark and generation-pipeline checks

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

## Code status and obsolete material

The `refactored/` tree is archived migration material. Its duplicate
controllers, actions, views, sinks, tests, and copied source files are not
runtime dependencies and must not be used as implementation examples.

The pocketbook street-residence source and generated files retain the
historical `streed_residences` spelling, while the primary route uses
`street_residences`. Treat the misspelled pocketbook pair as compatibility
debt; do not add new references to it until it is deliberately migrated and
the compiler output is regenerated.

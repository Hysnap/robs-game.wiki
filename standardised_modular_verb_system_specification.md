# Wiki Architecture Specification: Standardised Modular Verb System & Interleaved Timeline Simulation

## 1. System Vision & Overview
The simulation is evolving from hardcoded sequential GDScript action handlers into a **data-driven, declarative, interleaved timeline execution model**. 

Under this architecture:
* **Zero GDScript in Verbs:** High-level actions (Action Verbs) and atomic building blocks (Micro Verbs) contain no imperative code. They are authored strictly in declarative JSON.
* **Unified Execution Engine:** A single reference runner (`ActionPipelineRunner`) under `systems/` executes actions by orchestrating atomic micro-verb transitions.
* **Interleaved Progress Analysis:** All active operative schedules advance along a shared, unified timeline (ticks / shift minutes). Time is treated as a universal sink, allowing dependencies, co-location rendezvous, and trade-offs across actors.
* **Dual-Layer Impact System:** Macro/contextual impacts (e.g. district zhi, local reputation, police heat) are declared at the Action Verb level, while commodity-level activations (e.g. contraband heat, licensing friction) are triggered dynamically during physical inventory exchange.
* **Forward Compatibility:** The declarative JSON pipeline format serves as the native backend for both core engine verbs and the upcoming player-facing visual Action Verb Creator.

---

## 2. Core Architectural Rules & Constraints

1. **MVC Boundary (Core Rule 1):**
   * **Model:** Authoritative state is stored in `GameState.world_state` (RAM) and `society.db` (SQLite). Actions and micro-verbs mutate this state only through verified reductions.
   * **View:** UI shells and generated views are passive renderers. They never evaluate gates, query SQLite, or execute verbs directly.
   * **Controller:** Intermediaries (`OperationsController`, `DocketManager`) translate player intent into staged directives and invoke the simulation runner.
2. **Separation of Concerns (Core Rule 2):**
   * Atomic definitions and verb sequences live in `data_modules/core/verbs/`.
   * Execution logic lives in `systems/action_pipeline_runner.gd`.
   * UI forms and scopes live in `data_modules/core/ui_schemas/` and `target_scope.json`.
3. **No GDScript in Data Modules (Core Rule 8):**
   * Legacy `action_<verb>.gd` files are deprecated and replaced with `verb_definition.json` and associated `impacts/` directories.
4. **Fail Early, Fail Loud:**
   * No silent fallbacks or implicit coercion. If a required parameter is missing, a condition gate fails, or an operative runs out of shift time, an explicit `EngineResult.fail` is emitted and logged.
5. **Thread Safety & Multi-Core Strategy:**
   * **Pure Compute Phase:** Step validation, condition evaluation (`ConditionEvaluator`), travel time, and arithmetic are executed concurrently via `WorkerThreadPool`. No direct mutation of `world_state` or direct SQLite queries occurs on worker threads.
   * **Synchronized Commit Phase:** State deltas (`EngineResult.impact_deltas`, inventory handovers, cash mutations) are committed deterministically on the main simulation thread.

---

## 3. Domain Definitions & State Mapping

* **Actor:** Any person entity in simulation RAM or SQLite:
  * *Player / HQ Entity:* `"PLAYER"`, `""`, or `"HQ"` (maps to `world_state["finances"]`, `world_state["operations"]`).
  * *Subordinate / Crew Operative:* `world_state["staff"][slot_id]`.
  * *Counterparty / NPC:* `world_state["counterparties"][actor_id]` or SQLite `residents`.
* **Commodity:** Any item defined within `world_state["commodity_registry"]`:
  * *Consumable:* Degrades, decays, or dissipates on use (e.g. food, fuel, alcohol). Tracked by float quantity.
  * *Durable:* Reusable physical asset (tools, vehicles, weapons, containers). Usage alters wear and tear (`condition`), not count.
  * *Service:* Intangible economic contracts (taxi rides, courier tasks, cleaning). Consumes actor time/fatigue/cash; zero physical inventory weight.
* **Storage vs. Inventory (Custody Boundary):**
  * *Storage:* Commodities held at a physical **Location** (e.g. `world_state["inventory_registry"]` for HQ, or `districts[d]["venues"][v]["stock"]` for establishments).
  * *Inventory:* Commodities held on the person of an **Actor** (`staff[s]["inventory"]` bounded by carry limits).
* **Location:** Any borough, district (`world_state["districts"][id]`), or establishment node (`establishments.estab_id`).
* **Impact:** Intangible instantaneous delta emitted by an action or item (`{"POLICE_HEAT": 0.05, "REPUTATION": -1.0}`).
* **Sink:** Mathematical rules (`UniversalMetricSink`) that take impact impulses, apply clamping, cooling, drift, and persist mutations.

---

## 4. Micro-Verb (Primitive) Declarations

Micro-verbs are atomic, reusable state-transition primitives executed by `ActionPipelineRunner`. Each primitive has strict input schemas and produces deterministic deltas.

```
data_modules/core/verbs/primitives/
  ├── require.json             # Conditional evaluation & gating
  ├── move_actor.json          # Spatial migration, travel time, and transit fatigue
  ├── transfer_funds.json      # Cash movement across accounts/actors
  ├── transfer_item.json       # Physical stock exchange between Storage and Inventory
  ├── mutate_actor.json        # Personal metric mutation (fatigue, intoxication)
  └── dispatch_impact.json     # ImpactRouter delta triggers (macro & commodity)
```

### Core Primitive Contracts

| Primitive | Category | Responsibilities & Sinks |
| :--- | :--- | :--- |
| `REQUIRE` | Gate | Evaluates conditions via `ConditionEvaluator`. Zero time spent ($\Delta t = 0$). No sinks. Returns halt on failure. |
| `MOVE_ACTOR` | Transit | Moves actor to target location. Calculates transit time ($\Delta t = \text{dist} / \text{speed}$). Sinks: `FATIGUE`, `SHIFT_TIME`. |
| `TRANSFER_FUNDS` | Economic | Moves cash between source and destination accounts. Sinks: `SHIFT_TIME`. |
| `TRANSFER_ITEM` | Custody | Moves units between Storage and Inventory or Actor-to-Actor. Verifies capacity. Sinks: `SHIFT_TIME`. |
| `MUTATE_ACTOR` | Personal | Directly alters operative metrics (fatigue, intoxication, stress). Sinks: Actor state. |
| `DISPATCH_IMPACT`| Metric | Emits impulse deltas to `ImpactRouter` (scanned from verb's `impacts/` folder or commodity activations). |

---

## 5. Action Verb Declarative Specification

An Action Verb combines micro-verbs into a directed sequence or graph. It defines execution inputs, pre-conditions, sequential steps, failure handlers, and contextual macro impacts.

### Directory Layout (Mirrors Commodities Structure)
```
data_modules/core/verbs/<verb_name>/
  ├── target_scope.json        # Form composer scopes and categories
  ├── verb_definition.json     # Graph sequence of micro-verbs
  └── impacts/                 # Action-level macro impacts (District Zhi, Police Heat)
        ├── police_heat.json
        └── district_zhi.json
```

### JSON Schema Contract (`verb_definition.json`)
```json
{
  "_meta": {
    "verb_token": "BUY",
    "version": 1,
    "user_creatable": true,
    "description": "Commercial wholesale or retail purchase"
  },
  "parameters": {
    "item_id": { "type": "STRING", "required": true },
    "quantity": { "type": "FLOAT", "default": 1.0 },
    "location_id": { "type": "STRING", "required": true },
    "supplier_id": { "type": "STRING", "required": true }
  },
  "steps": [
    {
      "step_id": "gate_cash",
      "primitive": "REQUIRE",
      "params": {
        "actor": "ORDER_ACTOR",
        "metric": "LIQUID_CASH",
        "operator": ">=",
        "value": "CALCULATED_TOTAL_COST"
      },
      "on_failure": { "action": "HALT", "error_code": "INSUFFICIENT_FUNDS" },
      "next_step": "transit"
    },
    {
      "step_id": "transit",
      "primitive": "MOVE_ACTOR",
      "params": {
        "actor": "ORDER_ACTOR",
        "destination": "PARAM.location_id"
      },
      "on_failure": { "action": "HALT", "error_code": "ROUTE_UNREACHABLE" },
      "next_step": "verify_stock"
    },
    {
      "step_id": "verify_stock",
      "primitive": "REQUIRE",
      "params": {
        "actor": "PARAM.supplier_id",
        "metric": "PARAM.item_id",
        "operator": ">=",
        "value": "PARAM.quantity"
      },
      "on_failure": { "action": "HALT", "error_code": "OUT_OF_STOCK" },
      "next_step": "pay_supplier"
    },
    {
      "step_id": "pay_supplier",
      "primitive": "TRANSFER_FUNDS",
      "params": {
        "from": "ORDER_ACTOR",
        "to": "PARAM.supplier_id",
        "amount": "CALCULATED_TOTAL_COST"
      },
      "next_step": "receive_stock"
    },
    {
      "step_id": "receive_stock",
      "primitive": "TRANSFER_ITEM",
      "params": {
        "from": "PARAM.supplier_id",
        "to": "ORDER_ACTOR",
        "item_id": "PARAM.item_id",
        "quantity": "PARAM.quantity"
      },
      "next_step": "trigger_macro_impacts"
    },
    {
      "step_id": "trigger_macro_impacts",
      "primitive": "DISPATCH_IMPACT",
      "params": {
        "load_from_folder": "res://data_modules/core/verbs/buy/impacts/",
        "commodity_activations": true
      },
      "next_step": null
    }
  ]
}
```

---

## 6. End-of-Day / Period Lifecycle Verb (`CLOCK_OFF`)

Every operative concludes their scheduled shift through a standardized composite action:
1. **Travel to Nominated Base (`MOVE_ACTOR`):** Operative relocates from their last active coordinate to designated HQ or safehouse.
2. **Deposit Corporate Cash (`TRANSFER_FUNDS`):** All enterprise cash collected during the shift is swept from `staff.pocket_cash` into `finances.vault_cash`.
3. **Deposit Commodities (`TRANSFER_ITEM`):** Collected commodities are transferred from `staff.inventory` into `inventory_registry`.
4. **Log Shift Feedback (`MUTATE_ACTOR` / Feedback):** Operational time spent is evaluated, fatigue curves are settled, and shift report cards are queued for `OperationsController` and `DesktopSlipStack`.
5. **Clock Off:** Operative status switches to `OFF_DUTY`.

---

## 7. Timeline Interleaving & Execution Model

Rather than iterating sequentially actor-by-actor, `SimController` and `ActionPipelineRunner` interleave execution across operatives using a discrete timeline:

```
Timeline Progress (Minutes 0 -> 480)
--------------------------------------------------------------------------------->
Operative 1: [ TRAVEL: 40m ]──►[ INTERACT: 10m ]──►[ WAIT FOR CASH ]──►[ BUY: 15m ]
Operative 2: [ TRAVEL: 15m ]──►[ WITHDRAW: 5m  ]──►[ DELIVER CASH TO OP 1: 20m  ]
--------------------------------------------------------------------------------->
Synchronized Timeline Steps: t=0m     t=15m       t=40m              t=60m
```

### Halting Semantics (Planning on Margin)
* Actions are planned optimistically. If an operative arrives at a venue that closed or ran out of stock, earlier spent time and travel fatigue remain permanently committed to the operative.
* Subsequent steps abort cleanly.
* An `EngineResult.fail` is returned with the aborting step ID, and the operative transitions into an idle or abort state at their current spatial location.

---

## 8. Migration & Implementation Phasing

Following **Development Rule 7 (discuss concepts, clarify issues, edit 1 file at a time)**:

* **Phase 1: Micro-Verb Primitives Schema:** Create declarative schemas under `data_modules/core/verbs/primitives/`.
* **Phase 2: Unified Execution Engine:** Implement `systems/action_pipeline_runner.gd` to parse JSON graphs, evaluate gates, and execute state transitions.
* **Phase 3: Core Action Verbs Migration:**
  * Convert `buy`, `sell`, and `make` to JSON pipelines.
  * Establish `give` and `retrieve` custody transfer actions.
  * Implement the canonical `clock_off` verb.
* **Phase 4: Timeline Interleaver Integration:** Update `SimController` to step operative schedules concurrently by elapsed shift time.
* **Phase 5: Headless Test Suite:** Verify dependencies, multi-actor rendezvous, margin bounces, and zero memory leaks.
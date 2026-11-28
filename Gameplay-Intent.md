# Architectural Design, Intent, & Implementation Plan: Engaging Gameplay, Contextual Ordering, & Hierarchical Delegation

## Part I: Design & Intent Document

### 1. Core Design Vision & Intent

The simulation transitions the player from a **tactical street-level operator** (issuing granular, step-by-step directives to individual crew members) into a **strategic regional executive** (defining organizational boundaries, assigning standing routines, delegating mandates with resource envelopes, and reacting to delayed, imperfect feedback).

Four architectural pillars govern this expansion:

1. **Compact Verb Lexicon via Cascading Intents:** Keep canonical root verbs compact (~20–24 verbs) and express tactical intent, intensity, and collateral through cascading sub-options in `target_scope.json` and `ImpactRouter` rather than multiplying root verb directories.
2. **Projected-State Contextual Map Ordering:** Allow players to point-and-click pawns and locations on the 3D city map to stage sequential orders directly into `ActionQueuePresenter` without bypassing `StickyOrderPad`, `DirectiveComposerController`, or `UIActionCommand`.
3. **Standing Orders (Recurring Routines):** Eliminate repetitive daily clicking in the early game—and provide the concrete operational substrate that Regional Managers inherit, execute, and autonomously modify in the mid/late game.
4. **Polymorphic 4-Axis Organizational Mandates & OCEAN Management:** Empower players to carve up their organization along any combination of **Spatial**, **Premises**, **Commodity**, and **Activity** axes with zero UI conflict blockers—letting OCEAN personality traits drive managerial adaptation, inter-manager cooperation or turf friction, splinter-faction risk, and solicited vs. unsolicited executive intervention.

---

### 2. Core Architectural Rules & Guardrails

All work under this specification must strictly adhere to the project's canonical constraints:

- **Rule 1 (MVC Separation):** Models (`systems/`) own simulation state, validation, and SQLite persistence; Views (`scenes/`, `generated/ui/`) are passive renderers; Controllers (`OperationsController`, `DirectiveComposerController`, `ui_commands/`) mediate user input and state updates.
- **Rule 2 (Separation of Concerns):** Atomic definitions (`data_modules/`) contain pure JSON/SQL/CSV data with zero `.gd` scripts. UI shells (`scenes/ui/shells/`) define visual layout and aesthetics only, never simulation logic.
- **Rule 3 (Modular Lego-Brick Design):** Build small, single-responsibility scripts (`RefCounted` resolvers, command handlers, and pipeline steps) discovered dynamically via `FileSystemCrawler` rather than monolithic switch blocks.
- **Rule 4 (Godot Scene Hierarchy):** In `.tscn` files, declare every parent node strictly before its children.
- **Rule 5 (Localization Purity):** Zero hardcoded user-facing English strings in `.gd` or `.json` files; emit canonical `UI_*` tokens resolved through `ui_strings.csv`.
- **Rule 7 (Strict Development Workflow):** Discuss concepts and ambiguities first, inspect active source files on disk before modifying them, and execute edits **strictly one file at a time**.
- **Zero-Fallback & Fail-Loud Invariant:** Never write silent defaults, shadow lookup tables, or duplicate entity pools. Action actors resolve through `world_state["residents"]`; `world_state["staff"]` is roster/task-support data, not an actor fallback. Physical inventory belongs to resident, establishment, or cache records. Live obligation records are SQLite-owned by `ObligationLedger`; `world_state["obligations"]` is startpoint-provided initialization data, not the live ledger. Do not add root-level `venues` or `known_districts` aliases.

---

### 3. Pillar Specifications

#### 3.1 Cascading Verb Intents (Lexicon Control)

1. **Design Rule:** Keep separate root verbs when physical primitives, entity types, or failure semantics differ completely (`BUY`, `SELL`, `TRAVEL`, `MAKE`, `REST`, `GIVE`, `DELIVER_TO`, `COLLECT_FROM`). Use **cascading sub-options** (`intent` / `mode`) when actions share 80%+ of the same step pipeline and co-location gates, differing primarily in social tone, depth, or optional collateral.
2. **Target Verbs & Cascading Modes:**
   - `COMMUNICATE` (`intent`): `FRIENDLY`, `QUESTION`, `THREATEN`, `BRIBE`, `RECRUIT`.
   - `INVESTIGATE` (`mode`): `CASUAL_PROBE`, `STAKEOUT`, `CASE_JOINT` (scales duration, fatigue cost, exposure risk, and `IntelManager` observer-to-target score).
   - `MAINTAIN` (`mode`): `CLEAN`, `REPAIR_GEAR`, `FORTIFY` (consumes consumables/parts or `CASH` at a location to restore durability/condition on durables or premises).
   - `CLOCK_OFF` (Composite End-of-Shift Macro): `MOVE_ACTOR` (return to nominated base) $\rightarrow$ `TRANSFER_ITEM` (deposit corporate `CASH` and inventory into establishment storage) $\rightarrow$ `REST` / shift settlement.
3. **Data Contract:**
   - `target_scope.json` declares a secondary parameter selector (`intent_section` / `mode_section`) with conditional visibility rules (e.g., `BRIBE` reveals `amount_section` for `CASH` offer; `QUESTION` hides `amount_section`).
   - `verb_definition.json` uses conditional step branching (`logic_gate` / `switch` on `PARAM.intent`) only where physical primitives diverge (e.g., `TRANSFER_ITEM` for `BRIBE`), then dispatches to `impacts/*.json` where `ImpactRouter` evaluates `PARAM.intent` to apply distinct `POLICE_HEAT`, `REPUTATION`, `LOYALTY`, and `DialogueResolver` outcomes.

#### 3.2 Interactive Point-and-Click Contextual Ordering

- **Design Principle:** Map clicking is an **ergonomic accelerator** that feeds the exact same `DirectiveComposerController` $\rightarrow$ `ActionQueuePresenter` $\rightarrow$ `UIActionCommand` pipeline as `StickyOrderPad`.

1. **Projected Staged State (`DirectiveComposerController.project_actor_context`):**
   - Because staged orders in `ActionQueuePresenter` have not yet executed against `world_state`, evaluating contextual actions against live coordinates would misreport a pawn's position after a queued `TRAVEL` order.
   - On map click, `DirectiveComposerController` replays the selected operative's staged directives in sequence to compute their **projected state** (`projected_district_id`, `projected_establishment_id`, `projected_inventory`, `projected_remaining_shift_hours`).
2. **Contextual Filtering & Action Execution:**
   - **Target District != Projected District:** Surfaces `TRAVEL` (with estimated transit time/fare via `SpatialRoutePlanner`).
   - **Target District == Projected District:** Surfaces co-located actions (`SCOUT`, `INVESTIGATE`, `REST`, `MAKE`, `BUY`, `SELL`, `COMMUNICATE`, `CLOCK_OFF`) filtered strictly through `IntelManager` knowledge (`world_state["knowledge_pools"]`) so fog-of-war is never leaked.
   - **Single-Parameter Verbs (`TRAVEL`, `SCOUT`, `REST`):** Append directly to `ActionQueuePresenter` on click.
   - **Multi-Parameter Verbs (`BUY`, `SELL`, `COMMUNICATE`):** Open `StickyOrderPad` pre-populated with the selected operative, projected location, and verb via `UIActionCommand` (`OPEN_COMPOSER`).

#### 3.3 Standing Orders (Recurring Routines)

- **Dual Purpose:**

1. **Early Game:** Eliminates repetitive daily manual entry for routine logistics (`TRAVEL` $\rightarrow$ `BUY`/`COLLECT_FROM` $\rightarrow$ `DELIVER_TO` $\rightarrow$ `CLOCK_OFF`).
2. **Mid/Late Game:** Serves as the operational unit that Regional Managers assign, monitor, and tinker with for their subordinate crews.

3. **Data & Execution Model:**
   - Stored per operative/unit (`standing_orders` table in SQLite / `world_state["standing_orders"]`) with cadence rules (`DAILY`, `WEEKDAYS`, `SPECIFIC_DAYS`, `ON_STOCK_BELOW_THRESHOLD`) and an ordered list of canonical directive templates.
   - At shift/cycle start, `DocketManager` hydrates each operative's `ActionQueuePresenter` from their active standing orders unless overridden.
   - On macro horizons (`week` / `month` / `quarter`), `SimController` fast-resolves repeated standing routines across the multi-day window while surfacing exceptions, bottlenecks, and consolidated managerial reports.

#### 3.4 Polymorphic 4-Axis Regional Mandates & OCEAN Management

1. **Unified 4-Axis Scope Filter (`org_mandates`):**
   - Every Regional Manager's remit is defined by a single `scope_filter` dictionary combining any mix of four existing taxonomy axes (empty list = unrestricted):
   - `spatial`: `["BOROUGH:<id>", "DISTRICT:<id>"]`
   - `premises`: `["ESTABLISHMENT:<id>", "CATEGORY:<building_class>"]`
   - `commodities`: `["<n_tier_commodity_branch>"]`
   - `verbs`: `["<verb_token>"]`

- **Zero UI Conflict Guards:** The Org Chart chip picker imposes no blockers against overlapping remits. Matrix overlaps (e.g., Manager A owns _all pubs in Borough A & B_ while Manager B owns _vice & protection in Borough A & B_) are permitted and resolved dynamically at runtime.

- **Financial Envelope via `ObligationLedger`:**

1. Each managerial mandate pairs with bilateral `obligations` rows between `ORG:CREW_ENTERPRISE` and `RESIDENT:<manager_id>`:
   - `OPERATING_FLOAT`: Working capital advanced to the manager.
   - `REMITTANCE_TARGET`: Recurring `weekly` or `monthly` cash return due back to HQ, tracked automatically by `ObligationLedger.process_daily_tick()`.
2. **OCEAN-Driven Managerial Adaptation (Theory X / Theory Y / Tinkering / Reporting):**
   - **Standardization vs. Autonomy:** Low-Openness / High-Conscientiousness managers enforce rigid uniform standing orders and reject worker proposals; High-Openness / High-Agreeableness managers empower high-initiative workers ("Billy" profiles) to optimize routes and adopt successful tweaks.
   - **Tinkering ("I Know Better"):** High-Openness / Low-Agreeableness / High-Extraversion managers autonomously alter standing orders mid-horizon (swapping suppliers, quantities, or schedules), creating upside margin potential alongside unapproved risk.
   - **Reporting Cadence (Micromanager vs. Management by Exception):** High-Neuroticism / High-Conscientiousness managers emit frequent granular progress slips; Low-Neuroticism managers operate by exception and report only on period close or KPI breach.
3. **Emergent Inter-Manager Collision Outcomes:**
   - When two managers' `scope_filter` predicates match the same entity/event, resolution branches on their dyadic `social_relationships` (`trust_score`, `affinity_score`) and OCEAN vectors:
   - **Rivalry & Turf War (Both Low Agreeableness / High Extraversion):** Duplicate activity, spike `POLICE_HEAT`, erode mutual `trust_score`, and emit conflicting blame memos.
   - **Peer Co-Operation (Both High Agreeableness + High Conscientiousness):** Informally partition the overlapping remit (splitting venues or days), avoiding duplicate heat and increasing mutual `trust_score`.
   - **Dominant + Submissive Alliance (Splinter Risk):** A dominant manager (Low Agreeableness, High Extraversion) subordinates a compliant peer (High Agreeableness, Low Extraversion/High Neuroticism), pooling floats and `IntelManager` knowledge into an informal sub-syndicate that filters upward reports and risks becoming an internal rival if loyalty to the player drops.
4. **Executive Intervention Rules (Unsolicited Micromanagement vs. Solicited Assistance):**
   - **Default (Unsolicited Interference):** Directly issuing tactical orders to a subordinate or venue governed by an active Regional Manager's mandate inflicts an immediate `loyalty` penalty and `stress` spike on that manager (scaled by `Neuroticism` and inverse `Agreeableness`), consumes executive bandwidth, and grants the manager an **accountability excuse** if they miss their `REMITTANCE_TARGET` or breach their `POLICE_HEAT` ceiling.
   - **Exception — Manager-Requested Assistance (`assistance_request_active`):** When a manager believes they are under-resourced (insufficient crew headcount, depleted `OPERATING_FLOAT`, or unrealistic `REMITTANCE_TARGET` relative to territory capacity) or overwhelmed by an acute crisis/rival pressure, they can formally emit a **Request for Executive Support / Direct Intervention** slip (`MemoGenerator` / `DesktopSlipStack`).
   - While an active assistance window is open for that mandate/district (until resolved or expired), the player may deploy direct tactical orders or loan trouble-shooters into that manager's scope **with zero `loyalty` penalty, zero `stress` spike, and no accountability excuse**—though chronically failing to grant requested resources or relief still erodes the manager's trust in HQ's competence.

---

## Part II: Phased Implementation Plan (Bottom-Up)

Per **Rule 7**, every phase builds strictly from the bottom up, inspecting active files on disk first and applying changes **one file at a time**, validated by headless Godot tests (`godot --headless --path . --script ...`).

### Phase 1: Cascading Verb Intents & Core Street Verbs

_Goal: Expand tactical depth without bloating the root verb registry._

1. **Inspect & Extend `COMMUNICATE` for Cascading Intents:**
   - Inspect `data_modules/core/verbs/communicate/target_scope.json` and `verb_definition.json`.
   - Add `intent_section` (`FRIENDLY`, `QUESTION`, `THREATEN`, `BRIBE`, `RECRUIT`) to `target_scope.json` and conditional `CASH` transfer gating (`BRIBE` / `RECRUIT`) to `verb_definition.json`.
   - Author `data_modules/core/verbs/communicate/impacts/social_and_heat.json` so `ImpactRouter` routes intent-specific `POLICE_HEAT`, `REPUTATION`, and `LOYALTY` deltas.
   - Update `DirectiveComposerController` and `StickyOrderPad` to render cascading sub-options dynamically from `target_scope.json`.
   - Validate with `tests/test_live_communicate_verb_definition.gd`.
2. **Author `INVESTIGATE` (Cascading Recon Modes) & `CLOCK_OFF` (End-of-Shift Macro):**
   - Upgrade `data_modules/core/verbs/investigate/` with `CASUAL_PROBE`, `STAKEOUT`, and `CASE_JOINT` modes feeding `IntelManager`.
   - Author `data_modules/core/verbs/clock_off/` (`verb_definition.json`, `target_scope.json`, `impacts/`) chaining return-to-base, cash/stock deposit, and shift settlement.
   - Add localization tokens (`UI_*`) to `data_modules/core/localization/ui_strings.csv`.

### Phase 2: Standing Orders (Recurring Shift Routines)

_Goal: Eliminate early-game repetitive daily order entry and create the reusable operational unit for managers._

The runtime foundation is now implemented:

1. **SQLite & World-State Schema (`db_manager.gd` + `schema/`):**
   - `standing_orders` is keyed by assigned resident, optional issuer resident and organization, cadence, ordered JSON steps, estimated hours, priority, and active period.
   - `world_state["standing_orders"]` is the runtime-order view; `world_state["operations"]["paused_standing_orders_day"]` records single-day pauses.
2. **Routine Hydration & Fast-Resolution (`standing_order_processor.gd`, `docket_manager.gd`, `sim_controller.gd`):**
   - `DocketManager` delegates due-order hydration and operative shift-plan resolution.
   - `StandingOrderProcessor` supports `DAILY`, `WEEKDAYS`, `SPECIFIC_DAYS`, and `ON_STOCK_BELOW_THRESHOLD` cadence rules.
   - `SimController` combines or resolves due standing tasks with ad-hoc tasks using shift capacity and operative OCEAN/cognitive traits.
3. **Remaining UI integration (`action_planner.json` + `ui_commands/`):**
   - There is no current `"Save Queue as Standing Order"` command or dedicated standing-order editor. A future UI should reuse `StandingOrderProcessor` and the existing SQLite schema rather than inventing a parallel queue format.

### Phase 3: Interactive Point-and-Click Contextual Map Ordering

_Goal: Allow direct map-based order chaining backed by projected pawn state._

1. **Projected State Engine (`directive_composer_controller.gd`):**
   - Implement `project_actor_context(actor_id, world_state, staged_queue)` and `get_contextual_actions_for_actor(actor_id, target_context, world_state, staged_queue)`.
2. **Command & Map Input Plumbing (`ui_commands/cmd_open_map_context_menu.gd` + `city_view.gd`):**
   - Emit `UIActionCommand` when clicking a district, establishment, or visible contact while an operative is selected.
   - Render a lightweight contextual popover (`scenes/ui/components/contextual_order_popover.gd`) listing only projected-valid verbs; append single-step verbs directly to `ActionQueuePresenter` or launch `StickyOrderPad` pre-populated for multi-parameter verbs.
3. **Planned Route Visualization (`city_view.gd`):**
   - Render queued movement legs and district action markers on the map so chained orders read clearly at a glance.

### Implemented: 4-Axis Polymorphic Mandates & OCEAN Managerial Engine

_Goal: Enable strategic delegation, emergent turf dynamics, solicited assistance windows, and anti-micromanagement friction._

1. **Database & Mandate Schema (`db_manager.gd` + `systems/economy/org_mandate_manager.gd`):**
   - `org_mandates` stores `org_id`, issuer/target organizations, manager/reporting residents, `scope_filter_json` (`spatial`, `premises`, `commodities`, `verbs`), planning horizon, lock day, heat ceiling, target metrics, assistance expiry, and linked float/remittance obligations.
   - `OrgMandateManager.normalize_scope_filter()`, `matches_scope()`, and `detect_scope_overlap()` implement the four-axis contract.
2. **OCEAN Managerial AI, Assistance Requests & Dyadic Collision Resolver (`systems/economy/manager_ai_resolver.gd`):**
   - Manager adaptation rules in `data_modules/core/economy/manager_adaptation_rules.json` drive rigid SOP versus autonomous delegation, span of control and mid-horizon churn, reporting cadence, and dyadic collision outcomes from OCEAN/IQ/agility.
   - Reporting may emit routine digests, crisis alerts, or assistance-request tokens and stamp `assistance_request_expires_day`.
   - Overlapping scopes resolve to rule-authored outcomes; the current rules include **TURF_RIVALRY**, **SPLINTER_ALLIANCE**, **PEER_COOPERATION**, and **FRICTIONAL_OVERLAP**.

3. **Intervention Guard & Consolidated Reporting (`docket_manager.gd` + `memo_generator.gd`):**
   - `SimController._apply_mandate_intervention_guard()` checks direct overrides against `OrgMandateManager.evaluate_intervention_authorization(mandate, current_day, is_arms_length)`:
   - **If authorized (manager requested help):** Apply zero `loyalty`/`stress` penalty and suppress the accountability excuse.
   - **If unauthorized (unsolicited interference):** Apply immediate `loyalty`/`stress` penalties, burn executive bandwidth, and stamp an accountability excuse on the manager's periodic feedback slip.

4. **Org Chart & Mandate Chip Picker UI (`ui_schemas/views/` + `ui_commands/`):**
   - Build the 4-axis chip selector (`spatial`, `premises`, `commodities`, `verbs`) and float/remittance target contract modal with zero conflict blockers, emitting delayed managerial progress and assistance-request slips to `DesktopSlipStack`.

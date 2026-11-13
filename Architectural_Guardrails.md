# Architectural Guardrails & System Boundaries (Canonical Reference)

This document defines the strict mechanical boundaries across the simulation codebase. Any proposed code change must adhere to these constraints without exception.

## 1. Zero-Fallback & Fail-Loud Invariant
* **No Silent Defaults or Fallbacks:** Never write code that silently guesses, aliases, or defaults missing parameters, missing translations, or unconfigured entity attributes (e.g., no `params.get("duration", 1.0)` or checking `staff` if `residents` is missing).
* **Single Source of Truth:** Do not create shadow lookup tables or synonym mappers.
  * Error taxonomy belongs exclusively to `EngineResult.ErrorCode`.
  * Entity scope routing belongs exclusively to `routing_manifest.json` + `ImpactRouter`.
  * UI visibility and form schemas belong exclusively to `target_scope.json` + `TargetDomainRegistry`.
* **No Legacy Compatibility Shims:** In pre-beta development, obsolete fields (e.g., `known_districts`, `finances`, `inventory_registry`, `staff`, `venues`) must be purged and callers migrated—never bridged with backward-compatibility fallbacks.

## 2. Strict Layer Responsibilities (Lego-Brick Separation)
* **`ActionPipelineRunner` (`systems/action_pipeline/action_pipeline_runner.gd`):**
  * Pure mechanical step orchestrator. Iterates `verb_definition.json` steps, invokes `ActionPrimitives.dispatch()`, routes failure penalties to `ImpactRouter`, and returns `EngineResult`.
  * **Forbidden:** Domain-specific logic (no intel math, no SQLite queries, no special-cased `if metric_id == ...` branches, no direct state mutations).
* **`ActionPrimitives` (`systems/action_pipeline/action_primitives.gd`):**
  * Pure atomic "doing code" (`REQUIRE`, `MOVE_ACTOR`, `TRANSFER_ITEM`, `DEDUCT_ITEM`, `CREDIT_ITEM`).
  * Returns strictly `{ "success": bool }`.
  * **Forbidden:** Time/fatigue accumulation, error code translation, or secondary gate checks inside mutators (`TRANSFER_ITEM` assumes prior `REQUIRE` steps passed).
* **`ActionPipelineHelpers` (`systems/action_pipeline/action_pipeline_helpers.gd`):**
  * Flat canonical state accessors (`residents`, `establishments`, `caches`) and symbol resolution (`ORDER_ACTOR`, `TARGET_NODE`, `PARAM.<key>`, `CALCULATED_TOTAL_COST`).
  * **Forbidden:** Cross-domain guessing (never fall back from inventory commodity to entity attribute).
* **`ConditionEvaluator` (`systems/condition_evaluator.gd`):**
  * Pure stateless arithmetic, comparison operators (`==`, `!=`, `<`, `<=`, `>`, `>=`, `BETWEEN`), boolean logic gates (`AND`, `OR`, `NAND`, `NOR`), and mathematical curves (saturation, fuzz attenuation).
  * **Forbidden:** Reading `world_state` or traversing entity dictionaries.
* **`ImpactRouter` & `UniversalMetricSink` (`systems/impacts/`):**
  * Owns target resolution via `routing_manifest.json` and metric delta/impulse application across `world_state` pools (`DISTRICT`, `ESTABLISHMENT`, `RESIDENT`, `EVENT`, `INVENTORY`, `KNOWLEDGE`).
* **`IntelManager` & `DistrictPerceptionFilter` (`systems/multilayer_info_loop/`):**
  * Manages continuous `0.0–100.0` sparse knowledge pools (`world_state["knowledge_pools"]`), clearance gating, and threshold field projection.

## 3. Canonical In-Memory Data Model (`world_state`)
* **Living Actors:** `world_state["residents"][resident_id]` (holds `inventory`, `current_district_id`, `fatigue`, etc.). There is no `staff` or `counterparties` entity table.
* **Physical Premises:** `world_state["establishments"][establishment_id]` (holds `inventory`, `district_id`, etc.). There is no `venues` entity table.
* **Field Containers:** `world_state["caches"][cache_id]` (holds `inventory`).
* **Currency:** Physical notes/coins are stored uniformly as `inventory["CASH"]` (float) via `TRANSFER_ITEM`. Institutional claims reside in `world_state["obligations"]`.
* **Intelligence:** Sparse continuous scores reside in `world_state["knowledge_pools"]`, keyed by observer (`RESIDENT:<id>` or `ESTABLISHMENT:<id>`) and subject (`DISTRICT:<id>`, `ESTABLISHMENT:<id>`, `RESIDENT:<id>`).

## 4. Data Modules & UI Rules
* **Pure Data in `data_modules/`:** Zero `.gd` scripts inside `data_modules/`. All verb mechanics live in `verb_definition.json`, UI form layouts in `target_scope.json`, dialogue in `feedback.json`, and metric changes in `impacts/*.json`.
* **Localization (`ui_strings.csv`):** Zero hardcoded user-facing English strings in `.gd` or `.json` files; use `UI_*` tokens only.
* **Workflow (Rule 7):** Discuss architecture and clarify ambiguities first; inspect the active source file on disk; edit strictly **one file at a time**.
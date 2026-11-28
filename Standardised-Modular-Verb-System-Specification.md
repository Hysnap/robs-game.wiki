# Standardised Modular Verb System

This page describes the implemented declarative verb pipeline. It replaces
the earlier proposal for an interleaved timeline engine; that timeline model
is not part of the current runtime contract.

## Runtime path

```text
directive
  -> VerbRouter
  -> verb_definition.json
  -> ActionPipelineRunner
  -> ActionPrimitives
  -> world_state
```

`VerbRouter` mounts `verb_definition.json` files recursively from
`data_modules/core/verbs/`, then mounts each active module in order and loads
its `verb_mappings.json`. A matching module definition overlays the previous
definition by default; `_meta.replace_core: true` replaces it instead.
Overlays replace matching parameter keys, merge steps by `step_id` (append
unmatched steps), and accumulate impact directories. Later alias mappings
override earlier mappings with the same key. `target_scope.json` is loaded by
`TargetDomainRegistry` for the composer and target resolution; it is not an
execution definition.

`SimController.execute_directive()` is the simulation entry point. It dispatches
the result's impact deltas through `ImpactRouter`; the router and universal
metric sinks own metric mutation.

## Verb definition

Each verb folder contains `verb_definition.json`:

```text
data_modules/core/verbs/<verb_name>/
  verb_definition.json
```

The `_meta.verb_token` is the uppercase registry key. `steps` is an ordered
sequence. A step has a `step_id`, a registered `primitive`, optional
`params`, optional `next_step`, and an `on_failure.error_code`.

Parameter values are resolved by `ActionPipelineHelpers.resolve_param_value()`.
Supported symbols are `ORDER_ACTOR`/`INITIATOR`, `TARGET_NODE`/`LOCATION`,
`PARAM.<directive-key>`, and `CALCULATED_TOTAL_COST` (`amount * unit_cost`);
unrecognized strings and non-string values pass through unchanged. The actor
resolves from `assigned_to`, then `initiator_id`, then `"PLAYER"`. Numeric
string entity IDs normalize to integer dictionary keys. Keep the JSON
parameter names aligned with the composer and the live verb test.

## Pipeline behavior

`ActionPipelineRunner`:

1. Rejects an empty step list with `INVALID_PARAMETER`.
2. Starts at the first step and dispatches each primitive through
   `ActionPrimitives`.
3. On success, follows `on_true`, then `next_step`, then implicit sequential
   order. `COMPLETE` ends successfully.
4. On failure, a non-empty `on_false` step ID branches; `on_false: COMPLETE`
   ends successfully, while `on_false: HALT` proceeds to failure handling.
5. Otherwise, dispatches `on_failure.penalties` through `ImpactRouter` using
   the directive's `target_node_id`, then returns an `EngineResult` failure
   with the halted step and completed step IDs. An unknown error-code token
   logs an error and becomes `INTERNAL_SIM_ERROR`.
6. Limits visits to four times the number of steps. Current behavior returns
   success if that budget is exhausted, so definitions must not rely on loops.

The runner does not roll back earlier primitive mutations when a later step
fails. `TRANSFER_ITEM`, `DEDUCT_ITEM`, and `CREDIT_ITEM` change physical
inventory records; only a preceding `REQUIRE` gate prevents an insufficient
stock deduction. The current entity inventory helper searches `residents`,
`establishments`, and `caches`, not `staff` or a finance registry.

`SimController.execute_directive()` dispatches the verb and, only on success,
routes returned `impact_deltas` and the mounted verb impact files. A direct
metric delta uses the initiator as its target only when the sink's declared
scope is exactly `ACTOR`; otherwise it uses the directive/result target node.
The sink then routes to its profile's path in `routing_manifest.json`. See
[[Actions-and-Impacts#adding-a-metric-profile]] for the route table and the
distinction between metric inventory and physical inventory.

The current primitive registry is implemented in
`systems/action_pipeline/action_primitives.gd`. It includes `REQUIRE`,
`MOVE_ACTOR`, `TRANSFER_ITEM`, `DEDUCT_ITEM`, and `CREDIT_ITEM`. Primitive
implementations mutate the supplied state through the existing pipeline
helpers; they are not separately authored JSON files. `REQUIRE` supports
`PARAM`, `COMMODITY`, `LOCATION`, and `ATTRIBUTE` domains. Commodity and
attribute checks are distinct: a commodity reads the entity's `inventory`,
while an attribute reads a field on the resident, operations record, or
establishment. Missing entities/attributes and unknown domains fail the gate
and log an error.

## Authoring and verification

1. Add or update the JSON definition and any alias mapping.
2. Use only registered primitive names and valid parameter references.
3. Add a focused `test_live_*_verb_definition.gd` test for a new or changed
   definition.
4. Run `test_verb_router_declarative.gd` and
   `test_action_primitives_pipeline.gd`.
5. Run `test_verbs_feedback_integration.gd` when impacts or feedback change.

Definitions must use registered primitives and explicit gates; unknown
primitives fail the step. The runner does not pre-validate all transition
targets, so exercise every branch in tests. Do not put domain behavior in the
UI layer.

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

`VerbRouter` mounts core definitions recursively from
`data_modules/core/verbs/`, then mounts each selected flavour in order and
loads each module's `verb_mappings.json`. A matching flavour definition
overlays the existing definition by default; `_meta.replace_core: true`
replaces it instead. Flavour overlays can add or update parameters and steps,
and their impact directories are accumulated. Later alias mappings override
earlier mappings with the same key.

The active runtime registry is declarative: definitions are executed through
`ActionPipelineRunner` and `ActionPrimitives`. Archived action scripts under
`refactored/` are not discovered by the production router. The map menu warns
when more than one flavour is selected because combinations are not currently
verified; see [[Creating-a-New-Environment-City]].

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

Supported parameter references are resolved by
`action_pipeline_helpers.gd`, including directive values such as
`PARAM.item_id`, `ORDER_ACTOR`, `TARGET_NODE`, and calculated values supplied
by the directive contract. Keep the definition's parameter names aligned with
the composer and the live verb test.

## Pipeline behavior

`ActionPipelineRunner`:

1. Rejects an empty step list.
2. Executes the first step and follows explicit or sequential transitions.
3. Dispatches each primitive through `ActionPrimitives`.
4. Stops at the first failed step and returns an `EngineResult` failure with
   the halted step and completed step IDs.
5. Applies configured failure penalties through `ImpactRouter`.
6. Stops after a bounded number of visits to prevent an infinite cycle.
7. Returns the completed step IDs on success.

The current primitive registry is implemented in
`systems/action_pipeline/action_primitives.gd`. It includes `REQUIRE`,
`MOVE_ACTOR`, `TRANSFER_ITEM`, `DEDUCT_ITEM`, and `CREDIT_ITEM`. Primitive
implementations mutate the supplied state through the existing pipeline
helpers; they are not separately authored JSON files.

## Authoring and verification

1. Add or update the JSON definition and any alias mapping.
2. Use only registered primitive names and valid parameter references.
3. Add a focused `test_live_*_verb_definition.gd` test for a new or changed
   definition.
4. Run `test_verb_router_declarative.gd` and
   `test_action_primitives_pipeline.gd`.
5. Run `test_verbs_feedback_integration.gd` when impacts or feedback change.

Definitions must fail loudly for unknown primitives, invalid transitions, or
failed gates. Do not add a silent script fallback or put domain behavior in
the UI layer.

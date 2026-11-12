# Actions and Impacts

## Adding a verb

Create a lowercase folder under `data_modules/core/verbs/` and add a
`verb_definition.json`. The `_meta.verb_token` is the canonical uppercase
registry key, and `steps` is an ordered list of primitive calls. Use
`params` values such as `ORDER_ACTOR`, `TARGET_NODE`, `PARAM.<name>`, and
`CALCULATED_TOTAL_COST` only when the corresponding directive contract
resolves them.

```json
{
  "_meta": { "verb_token": "EXAMPLE", "version": 1 },
  "steps": [
    {
      "step_id": "gate",
      "primitive": "REQUIRE",
      "params": {
        "domain": "COMMODITY",
        "actor": "ORDER_ACTOR",
        "metric": "CASH",
        "operator": ">=",
        "value": 1
      },
      "on_failure": { "error_code": "INSUFFICIENT_RESOURCE" }
    }
  ]
}
```

`VerbRouter` recursively mounts declarative definitions from the core verbs
directory, then applies any active variant overlay and aliases. The router
executes definitions through `ActionPipelineRunner` and registered
`ActionPrimitives`; new verbs must use this JSON pipeline. Add a user-facing
alias to `data_modules/core/verb_mappings.json` only when it should resolve to
the canonical token. Validate new definitions with the declarative router and
live verb tests.

## Profile-driven impacts

Place an impact activation JSON file in the relevant commodity or recipe
`buy/`, `sell/`, or `make/` directory when an item or recipe emits a delta:

```json
{
  "metric": "POLICE_HEAT",
  "model": "LINEAR_PER_UNIT",
  "factor": 0.02,
  "params": {}
}
```

The metric must match a registered metric profile. The profile's `metric_id`,
`target_scope`, `state_container`, `state_field`, `routing_mode`, and
`tuning` determine how `UniversalMetricSink` applies and bounds the value.
Perception rules can also live in the same profile.

## Adding a metric profile

Create `data_modules/<variant>/impacts/<metric>/profile.json`. The production
core path is recursively mounted with
`ImpactRouter.autoload_sinks("res://data_modules/core/impacts/")`, which creates
`UniversalMetricSink` instances from each `profile.json`. A profile may define
ambient tuning such as passive cooling, recovery, drift, or conditional creep.
Call `ImpactRouter.reset()` before mounting a different registry in a test.

There is no production requirement to add a `sink_<name>.gd` for each metric;
the universal sink is the current core implementation.

## Narrative feedback

Dialect JSON profiles provide `id`, `name`, `replacements`, and optional
`affixes`. Tokens must match the feedback templates. Adding a profile does not
select it automatically.

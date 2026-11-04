# Actions and Impacts

## Adding an action

Create a lowercase folder under `data_modules/core/verbs/` and add
`action_<verb_name>.gd` with:

```gdscript
func execute(world_state, action_directive):
	# validate, calculate, and return an EngineResult
	pass
```

`VerbRouter` discovers the filename, not the folder. Add a user-facing alias
to `data_modules/core/verb_mappings.json` only when it should resolve to the
canonical token. Keep action scripts headless and return the repository's
normalized failure codes.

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

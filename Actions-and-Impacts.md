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

## Data-driven impacts

Place an impact JSON file in the relevant commodity or recipe `buy/`, `sell/`,
or `make/` directory:

```json
{
  "metric": "POLICE_HEAT",
  "model": "LINEAR_PER_UNIT",
  "factor": 0.02,
  "params": {}
}
```

The metric must match a registered sink. Supported calculation models are
`LINEAR_PER_UNIT`, `WEIGHTED_PER_UNIT`, `EXP_PER_UNIT`, `LOG_PER_UNIT`, and
`STEPPED_PER_UNIT`.

## Adding a sink

Create `sink_<name>.gd` under the mounted impacts directory. Implement
`get_metric_key()`, `apply_delta()`, and any required `process_ambient()`
behavior. Mount the directory with `ImpactRouter.autoload_sinks()` before
testing. A sibling `rules.cfg` is read by its owning sink; adding a CFG
section does not register a sink.

## Narrative feedback

Dialect JSON profiles provide `id`, `name`, `replacements`, and optional
`affixes`. Tokens must match the feedback templates. Adding a profile does not
select it automatically.

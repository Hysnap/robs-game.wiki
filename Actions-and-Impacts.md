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

## Target scopes and resolvers

Each verb may declare `target_scope.json` beside its definition. The
`TargetDomainRegistry` scans these files and combines their target categories
with pluggable resolvers under `systems/target_resolvers/`. Resolvers return
normalized candidate dictionaries for the composer; they do not execute verbs,
mutate state, or bypass the declarative pipeline.

The current resolver domains include catalog items, obligations,
obligation types, settlement rails, postal classes, calendar events, and
delivered instruments. Register a new domain with a resolver script exposing a
`DOMAIN_TOKEN` (and optional `ALIASES`), then add the domain to the verb's
`target_scope.json`. Test both candidate filtering and the live verb contract.

## Current obligation verbs

The core obligation verbs are authored under
`data_modules/core/verbs/<verb>/` and use the standard directive keys below.
All three require `counterparty_id` and `target_node_id`; the target must be
co-located where the definition gates `current_district_id`.

| Verb | Required parameters | Optional parameters | Runtime effect |
| --- | --- | --- | --- |
| `CREATE_OBLIGATION` | `counterparty_id`, `amount`, `target_node_id`, `obligation_type` | `interest_rate`, `due_in_days` | Transfers `CASH` from the actor and creates the SQLite obligation through the `OBLIGATION` impact |
| `COLLECT_OBLIGATION` | `obligation_id`, `counterparty_id`, `amount`, `target_node_id` | `rail_code` | Transfers `CASH` from the debtor and applies a collection against the obligation |
| `SETTLE_OBLIGATION` | `obligation_id`, `counterparty_id`, `item_id`, `amount`, `target_node_id` | `rail_code` | Transfers the specified item and settles immediately or schedules clearing |

`ObligationLedger` is the authoritative ledger service. Its records use
scoped entities (`RESIDENT:<id>`, `ESTABLISHMENT:<id>`, or `ORG:<id>`),
principal/balance, interest and recurrence fields, accepted rails, status,
and created/updated days. `SimController.process_turn_cycle()` calls
`process_daily_tick()` after advancing the canonical simulation day.

Settlement rail definitions and calendar rules are authored in the active
`civic_hierarchy` module. Do not document or add a separate SQL query catalog
for obligations, postal delivery, or audits; database reads belong to the
owning typed system service.

## Calendar events and instruments

`ATTEND_EVENT`, `DEPOSIT_INSTRUMENT`, and `ENCASH_INSTRUMENT` are user-creatable
JSON verbs. They require an explicit target and co-location with that target.
Calendar events and delivered instruments are resolved from SQLite through
`CALENDAR_EVENT` and `INSTRUMENT` target domains. The diary exposes scheduled
events and crew-linked obligations through a perception-scoped month grid; an
attend action opens the normal order composer rather than calling the ledger
directly.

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

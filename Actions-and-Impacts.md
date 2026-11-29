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

### Runtime contract and step behavior

The mounted registry is built from `verb_definition.json` files only. Modules
are loaded in order (`core`, then active modules); a later definition overlays
an earlier one unless its `_meta.replace_core` is `true`. Overlay parameters
replace matching keys, steps merge by `step_id` (otherwise append), and impact
directories accumulate. Later alias mappings replace earlier mappings with
the same key. `target_scope.json` is separate composer/resolver metadata; it
does not define execution steps or enforce the verb's gameplay rules.

The runner starts at the first step, dispatches its `primitive`, then chooses
`on_true`, `next_step`, or implicit next-in-list order. A failed primitive may
use `on_false`: a step ID jumps to that step, `COMPLETE` ends successfully,
and `HALT` proceeds to the step's `on_failure`. Without a branch, failure
returns an `EngineResult` failure; `on_failure.penalties` are sent through
`ImpactRouter` using the directive's `target_node_id`. Successful primitives
and failure branches do not automatically roll back mutations already made.
Keep pipelines acyclic: the current visit budget is four times the number of
steps, and exhausting it currently exits the loop as a successful result.

`ActionPipelineHelpers.resolve_param_value()` supports:

| JSON value | Resolution |
| --- | --- |
| `ORDER_ACTOR`, `INITIATOR` | `assigned_to`, then `initiator_id`, then `"PLAYER"`; numeric strings become integer keys |
| `TARGET_NODE`, `LOCATION` | `target_node_id`, normalized the same way |
| `PARAM.<key>` | The directive's `<key>` value; absent keys resolve to an empty string |
| `CALCULATED_TOTAL_COST` | `amount` (default `1`) multiplied by `unit_cost` (default `0`) |
| Any other value | Passed through unchanged |

`REQUIRE` supports `PARAM`, `COMMODITY`, `LOCATION`, and `ATTRIBUTE`. Commodity
checks read physical inventory; attribute checks read record fields and do not
fall back to inventory. Inventory helpers search `residents`, then
`establishments`, then `caches`; an integer resident or establishment ID may
be hydrated from SQLite. They do not search `staff` or `counterparties`.
`TRANSFER_ITEM`, `DEDUCT_ITEM`, and `CREDIT_ITEM` mutate the selected record's
`inventory` (`Dictionary<String, float>`); the mutation clamps quantities at
zero. A `REQUIRE` gate is therefore needed when an action must reject an
attempted deduction that exceeds stock. These primitives move physical goods
and do not write metric inventory routes. Live verb-test fixtures must put
action actors in `residents`; a `staff`-only fixture does not satisfy the
runtime actor contract.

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
| `CREATE_OBLIGATION` | `counterparty_id`, `amount`, `target_node_id`, `obligation_type` | `interest_rate`, `due_in_days` | Gates actor `CASH`, co-location, and transfers the principal from the actor to the counterparty; the `OBLIGATION` impact creates the SQLite record |
| `COLLECT_OBLIGATION` | `obligation_id`, `counterparty_id`, `amount`, `target_node_id` | `rail_code` | Gates counterparty `CASH` and co-location, transfers the payment to the actor, then applies the collection to the SQLite obligation |
| `SETTLE_OBLIGATION` | `obligation_id`, `counterparty_id`, `amount`, `target_node_id` | `item_id`, `rail_code`, `postal_class` | The definition gates co-location; the `OBLIGATION` impact applies settlement to the SQLite obligation, immediately or through clearing as determined by the selected rail |

## Standing-order pause verb

`PAUSE_STANDING_ORDERS` is a user-creatable verb with no target or extra
parameter fields. The pause UI command resolves the selected single operative,
dispatches the verb for that resident, and stamps
`operations.paused_standing_orders_day[resident_id]` with the current
simulation day.

The stamp affects only that exact day; it does not deactivate SQLite
standing-order rows or change their cadence. Hydration checks the stamp before
loading due steps, and the pause naturally expires on the following simulation
day.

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

## Catalog items and order activation

The order UI composes a directive from a mounted, user-creatable verb and its
target-scope metadata. On execution, `SimController` dispatches the directive
through `VerbRouter` and the verb's ordered `ActionPipelineRunner` steps. A
successful pipeline first routes returned `impact_deltas`, then evaluates the
impact JSON files attached to the verb. Failed pipelines do not run those
success-only impact files.

Commodity activation data is a separate mechanism from a verb's `impacts/`
rules. `CommodityManager` builds each catalog entry by applying inherited
`_base.json` traits, then activation files at that directory level, then the
leaf profile; it recurses through child directories with those inherited
values. An activation JSON must contain a `metric` key. A child activation
with the same verb and metric replaces its inherited activation; a new metric
is appended. The final activations are stored on the item as
`impact_activations[VERB]`.

The catalog validator checks activation model names, but mounting an
activation does not execute it. The production consumer currently is
`SpatialRoutePlanner`, which reads transport-service `TRAVEL` activations to
calculate route-plan fare, time, and fatigue. `BUY`, `SELL`, and `MAKE`
activations are catalog data only unless a runtime consumer is added. Normal
order effects instead come from the verb steps and its success-only impact
rules below. When adding an activation category, implement and test the code
that consumes it; do not assume catalog loading dispatches it.

## Catalog impact activations

Commodity and recipe activation files are authored under the item/recipe's
`buy/`, `sell/`, `make/`, or applicable transport `travel/` directory. They
are loaded into the catalog profile's `impact_activations` by
`CommodityManager`; `CatalogValidator` checks activation model names. For
example:

```json
{
  "metric": "POLICE_HEAT",
  "model": "LINEAR_PER_UNIT",
  "factor": 0.02,
  "params": {}
}
```

The activation's calculation model is not a sink route. The production
`SpatialRoutePlanner` consumes transport service `TRAVEL` activations to
calculate route-plan fare, operational time, and fatigue totals. Do not assume
that a `buy/`, `sell/`, or `make/` activation automatically dispatches a metric
through `ImpactRouter`; add or verify the explicit consumer and a behavior test
for any new activation category.

`ImpactCalculator.calculate()` supports `LINEAR_PER_UNIT`,
`WEIGHTED_PER_UNIT`, `EXP_PER_UNIT`, `LOG_PER_UNIT`, and `STEPPED_PER_UNIT`.
Their optional `params` keys are `environment_weight`,
`exponent_base`/`rate_scale`, `log_scale`, and `step_size`, respectively.
Unknown models warn and return `0.0`. Route calculation code must define how
each resulting metric is applied; for transport, signed fares are converted to
positive fare totals in the route plan.

## Verb impact file dispatch

Add a rule at
`data_modules/<module>/verbs/<verb>/impacts/<rule_name>.json`. `VerbRouter`
attaches this directory automatically when mounting a verb definition; an
overlay's impact directory is appended after the core directory, including
when the overlay only adds impact files and does not replace the verb
definition. After the verb succeeds, `SimController` scans those directories
recursively (JSON paths are sorted within each directory) and applies each
rule whose guards pass.

Optional guards:

* `when` is a map of directive parameter names to expected values. Keys may
  include the `PARAM.` prefix. An array of expected values means any value may
  match.
* `conditions` is an array of `{ "metric": "PARAM.amount", "operator": ">=",
  "value": 1 }` gates. `logic_gate` combines them using `AND` (default), `OR`,
  `NAND`, `NOR`, or `XOR`. Comparisons support numeric/string `==` and `!=`,
  numeric `<`, `<=`, `>`, `>=`, string `CONTAINS`, and `BETWEEN` /
  `NOT_BETWEEN`.

After guards, dispatch is selected by the file shape:

| File shape | Current consumer |
| --- | --- |
| `metric_id: "OBLIGATION"` | `ObligationLedger.process_verb_impact()` |
| `metric_id` backed by a mounted profile with `skim_config` (currently `STAFF_SKIM`) | `SkimProcessor.process_verb_impact()` |
| `rules_module` or `model` present | `IntelManager.process_verb_impact()`; it currently handles `HYPERBOLIC_EFFORT_PER_TICK` and `COMPARTMENTALIZED_TRANSFER` |
| `delta` present (without the branches above) | `ImpactRouter.dispatch_delta()` for the named metric |

For an ordinary metric impact, create a registered sink first, then add a rule
like this under the verb's `impacts/` directory:

```json
{
  "metric_id": "POLICE_HEAT",
  "delta": 3.0,
  "when": {
    "item_id": ["ILLEGAL_GOODS", "CONTROLLED_GOODS"]
  }
}
```

`metric_id` may be omitted when the filename stem is the metric ID. The
`delta` is dispatched to the directive's target node by default; for metrics
routed to residents, `target_role` can select the actor (default),
`COUNTERPARTY`, `ESTABLISHMENT`, or `ORGANIZATION`. Confirm the chosen metric's
sink profile and route before authoring the rule.

For a raw `delta`, the metric key is `metric_id` or the filename stem. The
default recipient is the directive's target node. `ACTOR`/`RESIDENT` scopes
target the initiator unless `target_role` is `COUNTERPARTY`; an empty target
for `OPERATIONS_STAMP` targets the initiator. A file with `factor` or a generic
calculation `model` is not automatically calculated by this path: any file
with `model` is sent to `IntelManager`, and unsupported models return no
impact. Use an explicit supported shape or implement and test the consumer.

For `STAFF_SKIM`, the metric profile must be mounted and define `skim_config`.
The rule selects one of these `flow` values:

| `flow` | Required rule options | Effect |
| --- | --- | --- |
| `TAKE_FROM_SOURCE` or `RECOVER_FROM_RECIPIENT` | `entity_field`, plus `item_id` or `item_field` | Transfers the configured skim amount from that directive entity to the actor. |
| `SPLIT_ACTOR_CREDIT` | `destination` (`ACTOR_EMPLOYER`, `ACTOR_ORG`, or an actor field), plus `item_id` or `item_field` | Keeps the skim share with the actor and transfers the remainder of the action credit to the destination. |

Set the action volume with `volume_fields` (a list of directive fields whose
values are multiplied), or `result_path` (a key path into the successful
action result). A fixed item uses `item_id`; `item_field` reads the item token
from the directive. The profile's `skim_config.willingness` defines loyalty
and hydrated willingness fields plus the score scale; `calculation` defines
`threshold_loyalty`, `maximum_fraction`, and `curve_scale`. Turn-cycle startup
refreshes willingness from inverse loyalty. Add a mounted profile, one rule
per relevant verb, and behavior tests for both a successful transfer and
missing/invalid inputs.

## Adding a metric profile

Create `data_modules/<module>/impacts/<metric>/profile.json`. During fresh-state
initialization, `GameState` resets `ImpactRouter` and recursively mounts each
module's impacts directory in active module order (`core`, then selected
modules). Each `profile.json` creates a `UniversalMetricSink`; a later profile
with the same metric ID replaces the earlier registered sink. A profile may
define ambient tuning such as passive cooling, recovery, drift, or conditional
creep. Call `ImpactRouter.reset()` before mounting a different registry in a
test.

There is no production requirement to add a `sink_<name>.gd` for each metric;
the universal sink is the current core implementation.

`metric_id` is recommended explicitly; if omitted, the loader uses the profile
directory name in uppercase. `target_scope` selects a key in
`data_modules/core/impacts/routing_manifest.json` (unless a non-`DIRECT`
`routing_mode` alias overrides it). The current routes are:

| Route key | Exact state path | Create missing path | Additional behavior |
| --- | --- | --- | --- |
| `DISTRICT` | `districts.{target_id}.{state_field}` | No | `SPATIAL` is normalized to this route |
| `ESTABLISHMENT` | `establishments.{target_id}.{state_field}` | No | |
| `RESIDENT` | `residents.{target_id}.{state_field}` | No | `ACTOR` and `ACTOR_FALLBACK` normalize here for compatibility |
| `EVENT` | `events.{target_id}.{state_field}` | No | |
| `INVENTORY` | `inventory.{item_id}.{lane}` | Yes | `INVENTORY_LANE` normalizes here; lane defaults to `STOCK` |
| `KNOWLEDGE` | `knowledge_pools.{observer_scope}.{observer_id}.{target_key}.score` | Yes | Stamps `last_updated_day`; erases values at/below the minimum |
| `STANDINGS` | `standings.{observer_scope}.{observer_id}.{target_key}.{state_field}` | Yes | Stamps `last_updated_day` |
| `OPERATIONS_STAMP` | `operations.{state_field}.{target_id}` | Yes | Writes the current simulation day to the target-ID leaf |

The table lists routes available in the manifest; a profile must select the
matching route. The core `INVENTORY` profile declares
`target_scope: "INVENTORY"`, selecting `inventory.{item_id}.{lane}` with the
default lane `STOCK`. It permits leaf creation, and the sink enforces the
profile's nonnegative stock bound.

Core `WORKER_FATIGUE` selects `RESIDENT` routing and writes
`residents.{target_id}.fatigue`. Core `OPERATIONAL_TIME` selects the dedicated
`OPERATIONAL_TIME` route and searches resident, establishment, or organization
containers for the state field. The crime flavour's `STAFF_SKIM` profile selects
`RESIDENT` routing and writes `residents.{target_id}.skim_willingness`.
`state_container` and telemetry paths describe state context; the routing
manifest determines the sink path.

`GLOBAL` is not a route key: `GLOBAL_SCALAR` normalizes to `GLOBAL`, which is
unmapped and leaves the sink without a route. `GLOBAL` is, however, a valid
observer scope within the `KNOWLEDGE` and `STANDINGS` path templates. For those
pairwise paths, encode the target ID as
`<observer_scope>:<observer_id>-><target_key>` (for example
`GLOBAL:PUBLIC->ORG:POLICE`). The `STANDINGS` route is distinct from a
standalone global scalar. `IntelManager` applies its observer/org/global
inheritance when reading standings; the sink writes only to the requested
scope. Profile `inheritance_chain` metadata does not drive this behavior;
`IntelManager.get_cascading_value()` implements the read precedence.

Do not treat `state_container`, `routing_mode`, or telemetry `state_path` as
the route itself. The routing manifest controls the actual path. The current
`INVENTORY` impact route is an item/lane metric at
`world_state["inventory"][item_id][lane]`; it is not physical storage. Physical
stock is held on resident, establishment, or cache records as
`record["inventory"][item_id]`. Money, goods, and organizational records
belong to their owning records or ledgers.

## Metric classes and current profiles

`UniversalMetricSink` selects a metric class from `metric_class`, or infers
one from the configured bounds. `tuning.minimum_floor` and
`tuning.maximum_ceiling` override top-level `min_value` and `max_value`.
The sink's current classes are:

| Class | Default behavior |
| --- | --- |
| `SEVERITY_IMPACT` | Nonnegative 0–100; increasing values represent greater intensity. This is also the fallback class for unrecognized class names. |
| `BIPOLAR_IMPACT` | −100–100 with a zero baseline, for values with meaningful positive and negative directions. |
| `PERC_MEASURE` | Nonnegative 0–100 measurement. |
| `FACTUAL_COUNTER` | Defaults to a nonnegative counter with no ceiling. A finite profile ceiling is enforced; unbounded counters still obey the minimum unless negative values are allowed. |
| `CONTROL_FLAG` | Special operation stamp; a delta is converted to a day stamp rather than accumulated as an ordinary metric. |

Ambient processing uses these directions:

| Direction | Behavior | Profile setting |
| --- | --- | --- |
| `NONE` | No ambient mutation. | No recognized ambient setting. |
| `FLOOR` | Subtracts the ambient rate, stopping at the configured floor (or the knowledge discovery floor when applicable). | `passive_cooling_per_week`, `ambient_decay_step`, or top-level `ambient_rate`. |
| `CEILING` | Adds the ambient rate, stopping at the configured ceiling. | `passive_recovery_per_tick`. |
| `BASELINE` | Moves toward zero. | `passive_drift_per_tick` or `passive_decay_rate_per_tick`. |
| `RESET` | Sets existing leaves to zero. | `ambient_reset_to_zero: true`. |
| `CONDITIONAL` | Adds the ambient rate only when the configured gate matches, clamped to `ambient_max`. | `loyalty_skim_threshold`, with optional `loyalty_field`, `loyalty_operator`, `ambient_skim_increment`, and `max_ambient_skim`. |

When `metric_class` is absent, a negative minimum infers `BIPOLAR_IMPACT`, a
maximum above 100 infers `FACTUAL_COUNTER`, and other bounds infer
`SEVERITY_IMPACT`. Declare `PERC_MEASURE` and `CONTROL_FLAG` explicitly.
New values use `tuning.default_baseline` or the profile's first
`default_baseline_*` tuning value when the route allows leaf creation;
otherwise the baseline is zero. `allow_negative_balance` and
`allow_negative_stock` disable bounds clamping.

The current profiles under `data_modules/core/impacts/` and
`data_modules/crime/impacts/` resolve as follows:

| Metric | Class | Current sink route and behavior |
| --- | --- | --- |
| `ATTEND_HOSPITAL` | `CONTROL_FLAG` | Writes `current_sim_day + max(0, round(delta) - 1)` to `operations.attend_hospital_day.{resident_id}`. |
| `CONSUMER_SENTIMENT` | `BIPOLAR_IMPACT` | District `consumer_sentiment`, −100–100; drifts 2 per tick toward zero. |
| `CORRUPTION_TOLERANCE` | `BIPOLAR_IMPACT` | Defaults to district `corruption_tolerance`, −100–100; drifts 1 per tick toward zero. `target_scope` and `state_field` are omitted, so the sink uses its district/lowercase-metric defaults; `telemetry_source.state_path` does not change the route. |
| `EMPLOYMENT` | `PERC_MEASURE` | District `actual_employment_rate`, 0–100. |
| `ESTABLISHMENT_HEADCOUNT` | `FACTUAL_COUNTER` | District `actual_establishment_headcount`; no ceiling. |
| `FORCED_BEDREST` | `CONTROL_FLAG` | Writes `current_sim_day + max(0, round(delta) - 1)` to `operations.forced_bedrest_day.{resident_id}`. |
| `HOUSEHOLDS` | `FACTUAL_COUNTER` | District `actual_households`; no ceiling. |
| `INCOME` | `FACTUAL_COUNTER` | District `actual_median_income`; no ceiling. |
| `INTEL_SCORE` | `SEVERITY_IMPACT` | Knowledge score, 0–100; weekly cooling preserves the discovery floor once reached. |
| `INTOXICATION` | `SEVERITY_IMPACT` | Resident `intoxication`, 0–100. `ambient_sober_rate` is not a recognized `UniversalMetricSink` ambient setting. |
| `INVENTORY` | `FACTUAL_COUNTER` | Item/lane path `inventory.{item_id}.{lane}`, default lane `STOCK`; profile allows leaf creation and prevents negative stock. Inventory decay caps spoilage loss at available stock. |
| `MIGRATION` | `BIPOLAR_IMPACT` | District `net_migration_rate`, −100–100. |
| `OCCUPIED_PROPERTIES` | `PERC_MEASURE` | District `occupied_properties`, 0–100; the omitted `state_field` defaults to the lowercase metric ID. |
| `PAUSE_STANDING_ORDERS` | `CONTROL_FLAG` | Writes the current simulation day to `operations.paused_standing_orders_day.{resident_id}`; duration is `max(0, round(delta) - 1)` days when `delta >= 1`. |
| `POLICE_HEAT` | `SEVERITY_IMPACT` | District `actual_police_heat`, 0–100; passive cooling is 5 per week. Perception buckets use 15, 35, 60, and 85. Crime-action deltas (2–14) apply on this same point scale. |
| `POPULATION` | `FACTUAL_COUNTER` | District `actual_population`; no ceiling. |
| `REPUTATION` | `BIPOLAR_IMPACT` | Pairwise `STANDINGS` value, −100–100; decays 2 per tick toward zero. |
| `REGULATORY_SCRUTINY` | `SEVERITY_IMPACT` | District `regulatory_scrutiny`, 0–100; decays 5 toward its floor. |
| `STAFF_SKIM` | `SEVERITY_IMPACT` | Crime profile: resident `skim_willingness`, 0–100, updated each turn as inverse loyalty. Eligible verb impact files may use `SPLIT_ACTOR_CREDIT`, `TAKE_FROM_SOURCE`, or `RECOVER_FROM_RECIPIENT`. Success probability is `1 - loyalty`; below 0.60 loyalty, a successful skim uses a logarithmic fraction capped at 25% of the declared volume. Detection rolls are deferred. |
| `STANDING` | `BIPOLAR_IMPACT` | Pairwise `STANDINGS` value, −100–100; decays 1 per tick toward zero. |
| `OPERATIONAL_TIME` | `FACTUAL_COUNTER` | Resident, establishment, or organization `shift_time_spent`, in 15-minute lots with a profile ceiling of 672 lots. `reset_on_cycle` clears existing leaves at the start of `SimController.process_turn_cycle()`. |
| `WORKER_FATIGUE` | `SEVERITY_IMPACT` | Resident `fatigue`, 0–100; cools 5 per week. |
| `ZONE_HEALTH` | `BIPOLAR_IMPACT` | District `zone_health_index`; effective bounds are 0–100, and it recovers 1 per tick toward 100. Higher values mean healthier conditions, not greater severity. |
| `CRIMINAL_SUSPICION` | `SEVERITY_IMPACT` | Resident `criminal_suspicion`, 0–100; cools 3 per week. |
| `NOTORIETY` | `SEVERITY_IMPACT` | Resident `notoriety`, 0–100; cools 1 per week. |

Legacy `ACTOR_FALLBACK` profile metadata is normalized to the manifest's
`RESIDENT` route. Current core profiles use explicit `target_scope` and
`routing_mode` values instead. A profile's `state_container` and
`telemetry_source` are not sink routing instructions. `CORRUPTION_TOLERANCE`
omits `target_scope` and `state_field`, so the sink uses the `DISTRICT` and
lowercase-metric defaults. Review route, class, effective bounds, and
perception thresholds together when changing a profile; display metadata alone
does not define the stored value's scale.

On `apply_delta`, the sink adds the delta and clamps ordinary classes to their
configured floor/ceiling unless negative values are allowed. `FACTUAL_COUNTER`
bypasses a ceiling only when no finite ceiling is configured; its minimum is
still enforced unless negative values are allowed. Route settings may erase a
leaf at the minimum.
Missing routes or sinks do not mutate state: an unmapped profile emits an error
during mounting, while `ImpactRouter.dispatch_delta()` for an unregistered
metric is a no-op. Verify that every new metric actually mounts and that its
route updates the intended field.

Ambient tuning is interpreted in this priority order: weekly cooling/decay
toward a floor; per-tick recovery toward a ceiling; drift toward baseline;
reset to zero; conditional creep; then a top-level `ambient_rate` fallback
toward the floor. `reset_on_cycle` is independent of ambient ticks and resets
matching existing leaves when `SimController` starts a turn cycle. Ambient and
cycle-reset walks only change existing leaves. `CitySpatialAdapter` converts
archetype unemployment, police-heat, and corruption-tolerance fractions to
percentage points; employment telemetry is likewise multiplied by 100. The
route planner normalizes police heat against 100 for path costs. Add focused
tests for selected routes, bounds, ambient behavior, source conversions, and
missing-sink/missing-path behavior.

## Authoring checklist

1. Define the canonical uppercase token, required directive fields, and
   explicit target contract before writing steps.
2. Add `verb_definition.json`; use only registered primitives and parameter
   references listed above. Gate resources and eligibility explicitly.
3. Add `target_scope.json` only for composer target categories/form fields;
   register a resolver when a category needs custom candidates.
4. Add impact activation files under the owning commodity, recipe, or verb
   `impacts/` directory, and metric profiles under `impacts/<metric>/`.
   Confirm every `metric_id` matches a mounted sink and every `target_scope`
   maps to the routing manifest.
5. Test the live definition and its state changes, not only that the JSON
   parses. Include the route/profile behavior when adding a metric.

## Travel and transport impacts

`TRAVEL` is a user-creatable verb backed by
`data_modules/core/verbs/travel/verb_definition.json`. Its required
`destination_district_id` is checked against the actor's current district,
then `MOVE_ACTOR` asks `SpatialRoutePlanner` for a reachable route. The
primitive updates the actor location only after planning succeeds and stores
the route plan in `directive["context"]["route_plan"]`. The route planner
calculates fare, operational-time, and fatigue totals from the selected
transport service's `TRAVEL` activations and includes them in the plan. The
current `MOVE_ACTOR` primitive does not dispatch those totals as metric deltas
or debit them from inventory.

Transport services are authored as `transport_profile.json` leaves under
`data_modules/core/commodities/services/transport/`. The current live
profiles are:

| Service | Mode | Era | Fallback tier | Route shape |
|---|---|---:|---:|---|
| `SERVICE_BLACK_CAB` | `TAXI` | 1948+ | 1 | walk, taxi, walk |
| `SERVICE_MINI_CAB` | `TAXI` | 1960+ | 2 | walk, taxi, walk |
| `SERVICE_BUS_TRANSIT` | `BUS` | 1920+ | 3 | walk, bus, walk |
| `SERVICE_WALK` | `WALK` | all configured years | 4 | direct |

`transport_modes.json` defines road classes, speeds, access modes, stop
placement, routing policies, and the fallback hierarchy. Taxi and bus stops
are generated from junction or edge-midpoint rules rather than authored one
by one. A service profile selects allowed road classes, speed multiplier,
headway by district sector, off-peak wait multiplier, base fare, and capacity.

Each service's `travel/` directory contains the metric rules used by the
planner. `fare_cost.json` contributes `CASH`, `time_consumed.json` contributes
`OPERATIONAL_TIME`, and `worker_fatigue.json` contributes `WORKER_FATIGUE`.
Rules are evaluated per distance unit; wait time is added to operational time.
`data_modules/core/verbs/travel/impacts/travel_route.json` declares model
`ROUTE_PLAN_IMPACTS`. The current generic verb-impact dispatcher sends any
impact file with a `model` to `IntelManager.process_verb_impact()`, which
handles only `HYPERBOLIC_EFFORT_PER_TICK` and
`COMPARTMENTALIZED_TRANSFER`; it returns no result for
`ROUTE_PLAN_IMPACTS`. Therefore this file does not currently apply the route
totals. To make fare/time/fatigue mutate canonical state, add an explicit
consumer and a test rather than relying on this declaration.

## Narrative feedback

Dialect JSON profiles provide `id`, `name`, `replacements`, and optional
`affixes`. Tokens must match the feedback templates. Adding a profile does not
select it automatically.

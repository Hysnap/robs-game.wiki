# Standing-Order Hydration and Queue Conflict

Standing orders are hydrated into the daily execution queue and reconciled
with staged ad-hoc directives before execution.

```mermaid
flowchart TD
    Save[SaveStandingOrder UI command] --> SQL[(SQLite standing_orders)]
    Save --> Flag[world_state standing-order resident flag]
    Turn[SimController day queue] --> Load[StandingOrderProcessor hydrate_for_day]
    SQL --> Load
    Load --> Pause[Exact-day pause check]
    Pause --> Due[Cadence and validity checks]
    Due --> Steps[Parse steps_json and clone directives]
    Steps --> Plan[Planning-fat and OCEAN/cognitive resolver]
    Adhoc[Staged ad-hoc directives] --> Plan
    Plan --> Queue[Combined or conflict-resolved queue]
    Queue --> Execute[execute_directive]
    Rollover[Multi-day horizon rollover] --> Load
```

Cadence rules are `DAILY`, `WEEKDAYS`, `SPECIFIC_DAYS`, and
`ON_STOCK_BELOW_THRESHOLD`. A due order contributes one task per step, stamped
with its standing-order identity. When a resident's ad-hoc and standing hours
fit the shift limit, both run together. If they do not fit, the resolver can
manage both, escalate to a boss, favor routine, or prioritize the new ad-hoc
order and drop standing tasks depending on OCEAN traits, IQ/agility, and
behavioral tags. `PAUSE_STANDING_ORDERS` stamps one exact simulation day only.

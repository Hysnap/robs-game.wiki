# Life Cycle and Demographics

## Scope

`LifeCycleProcessor` runs the monthly and daily population lifecycle for the
active society manifest. Its authored rules come from the
`life_cycle_rules` module registered in the scenario manifest. The active
1980s UK module models age-banded mortality, maternal fertility, seasonal
illness incidence, era-windowed health conditions, scheduled births and
deaths, recoveries, and rumour leakage to co-located crew.

## Monthly scheduling

At the start of each calendar month reached by `SimController.process_turn_cycle`,
`LifeCycleProcessor.schedule_upcoming_month_events()`:

1. Selects a deterministic random seed from the world seed, year, and month.
2. Samples deaths by authored age band and cause-weight/seasonality tables.
3. Samples births for eligible living women by age band and month multiplier.
4. Samples illness cases from era-windowed condition rules.
5. Creates private or public `calendar_events` through `ObligationLedger`.
6. Applies participant-scaled rumour impulses to crew observers in the event district.

Life-cycle events use one of four event types:
`LIFE_BIRTH`, `LIFE_DEATH`, `ILLNESS_ONSET`, or `ILLNESS_OUTBREAK`.
Private case and family events carry JSON lifecycle impacts; outbreak alerts
are public district events and do not carry per-resident impacts.

The `lifecycle_last_scheduled_month` world-state metadata key prevents a turn
from scheduling the same month repeatedly. Scheduling is once per reached
month, even when the turn advances across several days or an adaptive horizon.

## Daily resolution

For every advanced day, `ObligationLedger.process_daily_tick()` first activates
the day's scheduled events. `LifeCycleProcessor.process_daily_resolution()` then
applies the lifecycle actions in the activated-event impacts:

* `BIRTH` inserts a newborn resident in the mother's household, derives name,
  ethnicity, religion, OCEAN traits, cognitive traits, and behavioural profiles,
  and creates mother/child relationship and behaviour records.
* `DEATH` closes the resident record, closes active livelihood contracts, frees
  filled workplace slots, closes active health conditions, updates household
  head succession or household/residence vacancy, and mirrors `dod` into
  hydrated in-memory resident state.
* `ILLNESS_ONSET` inserts an active `resident_health_conditions` row with
  severity, contagious/chronic flags, contracted day, and expected recovery day
  for non-chronic conditions.

After lifecycle actions, the processor closes due illness records and
re-hydrates health conditions according to the active memory-priority policy.

## Memory priority and SQLite authority

`resident_health_conditions` is authoritative in SQLite. The active core
`[memory_priorities]` policy sets `health_conditions = ACTIVE_KEY_ONLY`; this
keeps active agent/crew-linked records accessible in
`world_state["resident_health_conditions"]` and leaves other records in SQLite.
The crime flavour may change only registered overlay priorities; it inherits
`ACTIVE_KEY_ONLY` for health conditions and sets criminal activity to
`FINE_IN_MEMORY`.

Use `SQLITE_BACKGROUND` for a domain that should remain primarily database-only.
The processor clears the in-memory health dictionary for that tier rather than
inventing fallback resident-health state.

## Diary and information flow

Scheduled life-cycle events pass through the normal calendar and information
loop. Public events are open to the diary; private events require the same
knowledge/exposure checks and schedule-location thresholds as other calendar
events. Rumour leakage can reveal a private event without exposing an exact
venue; at higher intelligence exposure, its establishment location can appear.

Life-cycle outcomes are resolved state transitions, not player-facing actions:
births and deaths mutate authoritative society data, and illness onset/recovery
mutates the resident-health tables. The turn report includes scheduled and
resolved counts under `life_cycle_rollover`.

## Verification

Use `test_life_cycle_processor.gd` for layered memory priorities, monthly
scheduling, knowledge-gated diary visibility, deterministic birth/death
resolution, illness recovery, and save/reload state. Also run
`test_game_lifecycle_persistence.gd` for the broader save/turn/SQLite contract.

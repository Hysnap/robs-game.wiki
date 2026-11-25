# Weekly Economy Rollover

When `SimController` crosses a week boundary it distinguishes active districts
from the remaining coarse cohort districts and calls
`MacroEconomyProcessor.process_cycle()`.

```mermaid
flowchart TD
    Week[Calendar week boundary] --> Economy[MacroEconomyProcessor]
    Economy --> Fiscal[FiscalCalculator active historical regime]
    Fiscal --> District[District cohort wages, benefits, housing, and spending]
    Fiscal --> Residents[Active resident payroll or benefits]
    Residents --> Pocket[Pocket CASH]
    Residents --> Household[HOUSEHOLD cache CASH]
    Residents --> Bank[Demand-deposit obligation]
    Economy --> Tags[Behavioural-tag detail actors]
    Tags --> Drains[Pocket, household, or bank drains]
    Tags --> Debt[Optional shortfall obligation]
    District --> Report[Economy rollover report]
    Drains --> Report
```

The processor resolves the correct historical fiscal regime, calculates
payroll and statutory benefits, splits household disposable income according
to socioeconomic profiles, and evaluates behavioural-tag actors across the
city.

Active residents receive a dual-layer cash update: pocket cash on the resident
and household cash in `world_state["caches"]`. Banked residents also add a
change to their formal demand-deposit obligation. A tag with economic effects
can draw from each custody layer according to its severity and authored ratios.
If an authored profile creates debt on a shortfall, the processor may add a
weekly recurring informal obligation to the resident/household.

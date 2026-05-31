# Kitchen shift cheatsheet

Quick reference for common shift-scheduling math used in restaurant operations. Numbers are illustrative; check your jurisdiction for legal requirements.

## Labor cost percentage

```
labor_cost_pct = total_labor_cost / total_revenue * 100
```

Industry rule of thumb:

| Concept       | Healthy range |
|---------------|---------------|
| QSR / counter | 25 – 30%      |
| Casual dining | 28 – 33%      |
| Full service  | 30 – 36%      |
| Fine dining   | 32 – 40%      |

If labor pct > 40 in any segment, either revenue is low or the schedule is too thick. Cut the slowest hour first.

## Forecasted vs actual hours

A schedule is built from a forecast (covers, not dollars). Each hour gets a target labor budget:

```
hour_budget = forecast_covers * avg_check * target_labor_pct
required_hours = hour_budget / avg_wage
```

Once the day is over, compare:

```
variance = actual_hours - required_hours
```

A consistent +ve variance means you're overstaffing; -ve means servers are buried.

## Tip pool basics

US-style:

- Tipped employees can pool tips with other tipped roles (servers, runners, bussers, bartenders).
- Tips cannot be shared with managers or owners.
- Some states allow tip credit (lower hourly wage offset by tips); others require full minimum wage plus tips.

Pool calculation (point system):

```
employee_share = total_pool * (employee_points / sum_of_points)
```

Common point weights:

| Role     | Points |
|----------|--------|
| Server   | 10     |
| Bartender| 8      |
| Runner   | 5      |
| Busser   | 4      |
| Host     | 2      |

## Break rules (US, common patterns)

| Shift length | Meal break | Rest break |
|--------------|------------|------------|
| < 5 hours    | none required | varies   |
| 5 – 10 hours | 30 min unpaid | 10 min paid every 4h |
| > 10 hours   | second 30 min | as above |

California is stricter: 5h triggers meal break, 10h triggers a second one, with 1-hour penalty pay if missed. Always check state law.

## Overtime trigger

Federal (FLSA): > 40 hours in a workweek = 1.5x pay.

State variants:

- California: > 8 hours/day, > 40 hours/week, 2x after 12h/day or 7th consecutive day.
- Alaska, Nevada, Colorado: daily overtime variants.
- Most other states: weekly only.

## Common scheduling mistakes

1. **Stacking openers without staggers.** Two cooks at 6am when prep doesn't need both until 7am wastes 1 hour of labor each.
2. **No "anchor" closer.** A senior closer who can break a tie when the GM is gone prevents bad calls.
3. **Underestimating receiving days.** Truck days need an extra hand for 2 hours.
4. **Ignoring requested time off until publish.** Causes last-minute trades.
5. **Same closer 5 nights a week.** Burns out fast; rotate.

## Useful formulas

```
hourly_revenue_per_labor_hour = revenue / total_hours_worked
covers_per_server_hour        = covers / server_hours
sales_per_labor_hour (SPLH)   = sales / total_labor_hours
```

SPLH benchmarks (rough, full-service):

| Daypart  | SPLH target |
|----------|-------------|
| Lunch    | $80 – $120  |
| Dinner   | $90 – $140  |
| Brunch   | $70 – $110  |

Below target → cut a position. Above target → service is suffering, add a runner.

## References

- [FLSA Overtime](https://www.dol.gov/agencies/whd/overtime) — US federal overtime rules.
- [California Meal & Rest Periods](https://www.dir.ca.gov/dlse/faq_mealperiods.htm) — state-level reference.
- [Restaurant Industry Statistics (NRA)](https://restaurant.org/research-and-media/research/industry-statistics/) — labor benchmarks.

## License

[MIT](LICENSE).

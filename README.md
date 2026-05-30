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

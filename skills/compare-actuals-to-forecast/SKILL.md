---
name: compare-actuals-to-forecast
description: Compare a LivePlan company's actual results with its forecast and explain the variances. Use when the user asks if they're ahead of or behind plan, how this month or year went, budget vs. actual, or why revenue, expenses or cash differ from what they expected.
---

# Compare actuals to forecast

Use the LivePlan connector's tools.

## Gather

1. Call `list_companies`, ask which company if there's more than one and the user hasn't said, then call `select_company`.
2. Call `get_dashboard_summary` to see which Dashboard cards are available, then `get_dashboard_data` with the relevant categories (revenue, expenses, profitability, cash) for the actuals-vs-forecast figures.
3. When you need the detailed actuals by account, call `get_actuals`.
4. Call `get_forecast_summary` for context on the plan as a whole.

If the company has no actuals yet, say so, and explain that actuals come from connecting an accounting system or entering them in LivePlan. Don't compare against empty data.

## Report

- Overall: ahead of or behind plan, and by how much
- Revenue variances: which periods, how large, and likely causes
- Expense variances
- The effect on net profit
- What the variances mean for cash
- The top three areas that need attention now
- Suggested forecast adjustments, which you make only if the user asks

Name the period each figure covers, and quote amounts as LivePlan reports them.

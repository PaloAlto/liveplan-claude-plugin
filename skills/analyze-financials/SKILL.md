---
name: analyze-financials
description: Analyze the financial health of a LivePlan forecast, overall or for profitability, cash flow or growth. Use when the user asks how their numbers look, whether they'll have enough cash, whether the business is profitable, or wants their projections explained.
---

# Analyze financials

Use the LivePlan connector's tools. Pick the focus from the user's question: profitability, cash flow, growth, or overall when they don't say.

## Gather

1. Call `list_companies`, ask which company if there's more than one and the user hasn't said, then call `select_company`.
2. If the company has more than one scenario, decide which forecast to analyze (usually Original unless the user says otherwise) and pass its `forecastUuid` on every call below. Without it the tools use the most recently edited scenario, which may not be the one the user means.
3. Call `get_forecast_summary` for the headline numbers.
4. Call `get_financial_statements` with `statement="profit_and_loss"` and `period="yearly"`.
5. For a cash flow focus, or whenever cash goes low or negative in the summary, also call `get_financial_statements` with `statement="cash_flow"`, monthly for the first year.

## Report

- An executive summary in two or three sentences
- The key metrics and what each means for this business
- Strengths
- Risks and areas of concern, such as the lowest cash month and when it happens
- Specific recommendations, tied to forecast items the user can change
- How the figures compare with typical benchmarks for the business type, when that helps, saying that benchmarks vary

Quote figures as the forecast reports them, and name the fiscal year or month each figure belongs to. This analysis only reads the forecast; change it only if the user asks.

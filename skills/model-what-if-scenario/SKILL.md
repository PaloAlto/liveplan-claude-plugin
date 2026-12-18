---
name: model-what-if-scenario
description: Model a what-if change to a LivePlan forecast in a new scenario and compare it with the original. Use when the user asks what happens if they hire, raise or cut prices, add a product, take a loan, lose a customer, or change any other assumption.
---

# Model a what-if scenario

Use the LivePlan connector's tools. The user's forecast is never edited in place: the change goes into a copy.

## 1. Understand the current state

1. Call `list_companies`, ask which company if there's more than one and the user hasn't said, then call `select_company`.
2. Call `list_scenarios` and choose the baseline (usually Original unless the user says otherwise). Pass the baseline's `forecastUuid` explicitly on the calls in this step. Without it the tools use the most recently edited scenario, which changes as soon as you start editing the copy.
3. Call `get_forecast_summary` with the baseline `forecastUuid` for the baseline metrics.
4. Call `select_company` with the baseline `forecastUuid` to see the forecast's items, so you know which ones the change touches.

## 2. Create the scenario

Call `create_scenario` with a short title that names the change, such as "2 More Engineers" or "+15% Pricing", and the baseline as `sourceForecastUuid` so every item is copied.

If `create_scenario` fails because the user's LivePlan plan doesn't include more than one scenario, tell them so plainly and stop. Don't retry, and don't edit the baseline instead unless they ask you to.

## 3. Apply the change

1. The copy gives every item a new `itemUuid`. Call `select_company` with the new scenario's `forecastUuid` to get them; IDs from step 1 won't resolve in the copy.
2. Pass the new scenario's `forecastUuid` on every change:
    - To add an item, call `build_forecast_item` with an `itemType` of `revenue_stream`, `expense`, `personnel`, `direct_cost` or `funding`, and its fields.
    - To change an item, call `update_forecast_item` with its `itemType`, `itemUuid` and the fields to change. Call `get_build_schema` with the item type and `operation: "update"` when you need the exact fields.
3. Make only the change the user described.

## 4. Compare and report

1. Call `compare_scenarios` with the baseline and the new scenario. If the differences look unchanged although the writes succeeded, totals can lag briefly: call `get_forecast_summary` or retry `compare_scenarios` once.
2. Report what you changed, the effect on revenue, expenses, net profit and cash, the percentage change in each, and whether the change looks beneficial or risky, including any month where cash runs short.
3. Ask whether to keep the new scenario for more analysis or delete it.

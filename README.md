# LivePlan

![LivePlan](assets/logo.svg)

Work on your LivePlan business plan and financial forecast from a conversation with Claude. This plugin pairs the LivePlan connector with four skills that teach Claude how to review a plan, read a forecast, model a change and check results against the forecast.

## Use it

Add the plugin, then connect LivePlan from the plugin's Connectors tab and sign in with your existing LivePlan login. Ask Claude about your plan and it picks the skill that fits:

- **Review a business plan**: "Review the executive summary of my plan for an SBA loan." Claude reads the section, rates it, and suggests rewrites. It changes the plan only when you ask it to.
- **Analyze financials**: "How healthy is my forecast? Focus on cash flow." Claude reads the forecast summary and financial statements and reports strengths, risks and recommendations.
- **Model a what-if scenario**: "What happens if we hire two more engineers next quarter?" Claude copies your forecast into a new scenario, makes only that change, and compares the two.
- **Compare actuals to forecast**: "Am I ahead of or behind plan this year?" Claude reads your Dashboard and actuals and explains the biggest variances.

You choose which LivePlan company Claude works on, and the connector can only reach the plans and forecasts your login can open in LivePlan.

## Data

The skills are instructions only: the plugin runs no code on your computer and sends nothing by itself. Claude reaches LivePlan through one connector, the LivePlan MCP server at https://mcp.liveplan.com/mcp, which you sign in to with LivePlan's own OAuth. Through it Claude reads your plan text, forecast, scenarios, milestones, Dashboard and actuals, and saves the changes you ask for to your LivePlan company, where they show up in LivePlan right away. Your data is handled under the [LivePlan privacy policy](https://www.liveplan.com/policies/privacy-policy).

## Support

Help articles and contact options are at [help.liveplan.com](https://help.liveplan.com).

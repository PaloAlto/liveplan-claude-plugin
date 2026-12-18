---
name: review-business-plan
description: Review a LivePlan business plan, or one section of it, and suggest improvements. Use when the user asks for feedback on their plan, wants a section such as the executive summary or market analysis checked, or is getting a plan ready for a lender, an SBA loan or investors.
---

# Review a business plan

Use the LivePlan connector's tools.

## Gather

1. Call `list_companies`, and ask the user which company to review if they have more than one and haven't said. Then call `select_company`. Its outline shows the plan's chapters and sections and where each one fits.
2. If the user named a section, find it in the outline. When the name doesn't match, call `search_plan_content` with words from the user's description.
3. Call `get_plan_content` with the section's ID. For a whole-plan review, read the sections that matter most for the user's goal (for a lender: executive summary, company, market, financial plan) rather than every section.

## Report

For each section reviewed, give:

- A one-sentence summary of what it covers
- What's missing or unclear for the plan's audience
- Writing feedback: tone, flow and how persuasive it is
- Specific suggestions, each with an example rewrite drawn from the section's own facts
- Claims that need supporting numbers, and where in the forecast those numbers could come from
- A rating from 1 to 5

Don't change the plan during a review. If the user then asks to apply a rewrite, show the final text and call `update_plan_content` only after they agree.

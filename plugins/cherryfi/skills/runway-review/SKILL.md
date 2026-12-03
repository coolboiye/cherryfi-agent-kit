---
name: runway-review
description: Review the startup's cash runway and burn in CherryFi and suggest concrete next steps. Use when the founder asks how long the money lasts, whether they are default alive, what to cut, or for a runway or burn review.
---

# Runway review

1. Call `refresh_data` if the connection is read-write, then `get_financial_summary`.
2. Report in four lines: cash, net burn per month, runway in months with the zero-cash date, and whether the company is default alive at current growth.
3. Call `search_expenses` with `since` 90 days ago (limit 50). Group by category and name the three biggest recurring costs and anything that rose sharply.
4. Call `search_invoices` with `status: "open"`; total what is owed and flag anything overdue, using the predicted payment dates.
5. Read each alert from the summary (cause and next step) and turn them into **at most five** actions, each with an owner and a date. Examples: chase an overdue invoice, cancel an unused tool, move a hire later, start fundraising at 9+ months of runway.
6. Offer to add the actions to the planner with `add_todo` (period `week`), and do it only if the founder agrees.

Rules: use the venture's currency; never invent numbers; under 6 months of runway, say it is urgent and suggest `ask_coach` for a cut plan. This is not financial advice: say so if the founder asks about investments or tax.

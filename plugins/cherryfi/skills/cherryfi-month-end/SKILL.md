---
name: cherryfi-month-end
description: Runs a startup's month-end review in CherryFi through the cherryfi MCP server: refreshes data, checks burn, runway, overdue invoices and uncategorised expenses, and drafts to-dos and investor-update points. Use when the user asks for a month-end close, a monthly review, or help preparing an investor update.
---

# Month-end review

1. `refresh_data` (all providers), then `get_guidance` with "month end investor update" for the current checklist.
2. `get_financial_summary`: report cash, net burn, runway and any alerts.
3. `search_invoices` with status "open": list overdue and "later than usual" invoices; offer to `add_todo` follow-ups. Emailing an invoice goes through `send_invoice_email`, which waits for the founder's approval in CherryFi.
4. `search_expenses` since the 1st of the month with category "other": suggest categories, or point to Auto-categorise on the Expenses page.
5. `list_open_deals` and `get_key_metrics`: note pipeline changes and metrics off target.
6. Draft investor-update bullet points (wins, numbers, asks) in the chat for the founder to paste into CherryFi → Investor updates. Never send an update yourself.
7. End with what changed, the risks, and three to-dos for next month (add them with `add_todo` period "month" if the founder agrees).

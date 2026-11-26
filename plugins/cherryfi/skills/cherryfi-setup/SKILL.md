---
name: cherryfi-setup
description: Guides a founder through setting up CherryFi for their venture step by step, doing the data entry through the cherryfi MCP server and sending them to the app for steps that need a person (connecting a bank or Stripe). Use when the user wants to start using CherryFi, import their numbers, or get their CherryFi account set up.
---

# Setting up CherryFi

1. Call `get_guidance` with "getting started" and follow the CURRENT steps it returns (they change; do not rely on memory).
2. Call `get_financial_summary` and `get_recent_activity` to see what already exists. Do not re-create records that are there.
3. Steps the founder must do in the CherryFi app (give them the link; never collect credentials in chat):
   - Connect Stripe, a bank (Plaid or Mercury), QuickBooks, Xero or Shopify: `<CHERRYFI_URL>/settings` → Integrations.
   - Set the cash balance and monthly budget: `<CHERRYFI_URL>/cashflow`.
   - Invite teammates or an advisor: Settings → Team.
4. Steps you can do with a read-write key, after confirming the list with the founder:
   - Add recurring costs (`create_expense` with `recurring: true`), customers (`create_contact`), open deals (`create_deal`) and this week's priorities (`add_todo` with period "week").
   - For many rows, suggest the CSV import in the app instead (faster, and the founder can review it).
5. Once accounts are connected, call `refresh_data`, then `get_financial_summary`, and explain runway and the top alert in plain words.
6. Finish with what was set up, what is left for the founder, and the next best step from `get_guidance`.

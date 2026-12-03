---
name: investor-update
description: Draft the monthly investor update from the venture's live CherryFi numbers (cash, burn, runway, revenue, metrics, pipeline, wins). Use when the founder asks for an investor update, monthly update, or a summary for investors or the board.
---

# Draft the monthly investor update

Produces a DRAFT for the founder to edit and send themselves. Nothing is sent from here.

1. **Get the numbers.** Call `refresh_data` (if the connection is read-write), then `get_financial_summary` and `get_key_metrics`. Use only these figures; never estimate a number that is not returned.
2. **Get the story.** Call `get_recent_activity` (limit 30) and `list_open_deals` for wins, launches, hires and pipeline movement. Ask the founder for anything you can't see: lowlights, hires, and **one or two specific asks**.
3. **Write it** in this shape (plain text, under 350 words):
   - **TL;DR** — one line.
   - **Numbers** — cash, net burn, runway (months), MRR and growth versus last month, 2–3 key metrics against target.
   - **Highlights** — 2–4 bullets.
   - **Lowlights** — 1–3 bullets, honest and specific, each with what you are doing about it.
   - **Asks** — specific requests (an introduction to a named kind of person, a hire, feedback), each one line.
4. **Check** that every number matches the tool output and the currency is the venture's.
5. Suggest the founder paste it into CherryFi → Investor updates, which sends it with tracked links.

If runway is under 6 months or `default_alive` is false, say so plainly in the Numbers section; investors trust updates that report bad news early.

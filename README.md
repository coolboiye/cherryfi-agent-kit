# CherryFi agent kit

Connect AI assistants and coding agents to your CherryFi venture.

## Claude Code

```bash
export CHERRYFI_API_KEY=cf_live_...        # CherryFi → Settings → API keys
```

Then in Claude Code:

```
/plugin marketplace add coolboiye/cherryfi-agent-kit
/plugin install cherryfi@cherryfi
```

This adds the `cherryfi` MCP server and seven skills:

| Skill | What it does |
|---|---|
| `cherryfi` | Everyday questions and records |
| `cherryfi-setup` | Sets CherryFi up step by step |
| `cherryfi-month-end` | Month-end review |
| `log-expenses` | Records expenses from receipts, statements or a list, skipping duplicates |
| `investor-update` | Drafts the monthly investor update from live numbers (nothing is sent) |
| `runway-review` | Cash, burn, runway and default-alive check, with at most five dated actions |
| `pipeline-hygiene` | Finds deals with no next step, overdue follow-ups or no value, and fixes them with you |

Logging expenses and updating deals need a read-write key; the rest work read-only. Set `CHERRYFI_URL` if your CherryFi address is not https://cherryfi.vercel.app.

Without the plugin:

```bash
claude mcp add --transport http cherryfi https://cherryfi.vercel.app/api/mcp --header "Authorization: Bearer $CHERRYFI_API_KEY"
```

## Claude.ai and ChatGPT

Add a custom connector with the URL `https://cherryfi.vercel.app/api/mcp` and sign in.

## Other agents

See [AGENTS.md](AGENTS.md).

`evals/scenarios.json` has three test scenarios for each of the four newer skills: run each prompt with the plugin installed against a test venture and check the listed tool calls and outcomes.

The skills fetch CherryFi's current guidance from the live app (`get_guidance`, `/llms.txt`), so this kit rarely needs updating.

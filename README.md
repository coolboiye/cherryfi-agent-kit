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

This adds the `cherryfi` MCP server and three skills: `cherryfi` (everyday use), `cherryfi-setup` and `cherryfi-month-end`. Set `CHERRYFI_URL` if your CherryFi address is not https://cherryfi.vercel.app.

Without the plugin:

```bash
claude mcp add --transport http cherryfi https://cherryfi.vercel.app/api/mcp --header "Authorization: Bearer $CHERRYFI_API_KEY"
```

## Claude.ai and ChatGPT

Add a custom connector with the URL `https://cherryfi.vercel.app/api/mcp` and sign in.

## Other agents

See [AGENTS.md](AGENTS.md).

The skills fetch CherryFi's current guidance from the live app (`get_guidance`, `/llms.txt`), so this kit rarely needs updating.

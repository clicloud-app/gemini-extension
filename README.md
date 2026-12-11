# CLI for Gemini CLI

Deploy and run apps, databases, static sites and functions on [CLI](https://clicloud.app) from Gemini CLI.

```
gemini extensions install https://github.com/clicloud-app/gemini-extension
```

It runs nothing on your computer. It connects to CLI's MCP server at `https://api.clicloud.app/mcp/gemini` over HTTPS. The first time a tool is used, Gemini CLI opens CLI in your browser: sign in, choose which projects it can use and how much it may spend a day, and press **Allow**. Change those limits, or disconnect, under **Account → Connected apps**.

Tools that delete something, roll back or start costing money are marked destructive, so Gemini CLI asks before running them. Every change is recorded in your project's activity with its reason, and most can be undone. Credit and payments stay in the CLI dashboard.

## Antigravity CLI

Antigravity CLI imports Gemini CLI extensions (`agy plugin import gemini`). To add CLI by hand, put this in your `mcp_config.json`:

```json
{ "mcpServers": { "clicloud": { "serverUrl": "https://api.clicloud.app/mcp/gemini" } } }
```

## Links

- Docs: https://clicloud.app/docs/gemini
- Privacy: https://clicloud.app/privacy
- Terms: https://clicloud.app/terms
- Support: support@clicloud.app

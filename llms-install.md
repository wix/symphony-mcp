# Adding Symphony (for AI agents)

Symphony is a hosted MCP server. There is nothing to download, build or run, and no API key.

- Server address: `https://symphony.wix.com/agent/mcp`
- Transport: Streamable HTTP
- Sign-in: OAuth in the browser, with the user's Symphony account

## Cline

Add this entry under `mcpServers` in Cline's MCP settings, and keep the entries that are there:

```json
{
  "mcpServers": {
    "symphony": {
      "type": "streamableHttp",
      "url": "https://symphony.wix.com/agent/mcp?ref=cline",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Signing in is the user's own step: a browser page opens where they sign in and allow access. Do not ask them for a password or a token.

To check it, ask Symphony "What needs me today?".

## Other apps

Any app that supports remote MCP servers over Streamable HTTP with OAuth can add the server address. Steps for each app are in [README.md](README.md).

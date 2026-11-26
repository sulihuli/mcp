# Install sulihuli (instructions for agents)

Remote MCP server, Streamable HTTP, no sign-in, no API key, nothing to build or download.

Server URL: `https://sulihuli.com/api/mcp`

## Cline

```sh
cline mcp install sulihuli https://sulihuli.com/api/mcp --transport http --yes
```

Or add this to `cline_mcp_settings.json`, keeping the servers already listed there:

```json
{
  "mcpServers": {
    "sulihuli": {
      "transport": {
        "type": "streamableHttp",
        "url": "https://sulihuli.com/api/mcp"
      }
    }
  }
}
```

## Check

The client lists the tools `search` and `fetch`.

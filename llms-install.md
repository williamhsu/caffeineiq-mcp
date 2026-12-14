# Installing the CaffeineIQ MCP server

This is a hosted remote MCP server. There is nothing to clone, build or run, and no API key.

- URL: `https://getcaffeineiq.com/mcp`
- Transport: Streamable HTTP
- Auth: none

## Cline

Add this to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "caffeineiq": {
      "type": "streamableHttp",
      "url": "https://getcaffeineiq.com/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

If the client only supports local (stdio) servers, use the `mcp-remote` bridge instead:

```json
{
  "mcpServers": {
    "caffeineiq": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://getcaffeineiq.com/mcp"]
    }
  }
}
```

## Check it works

Call `search_caffeine` with `{"query": "starbucks grande cold brew"}`. It should return the Starbucks Cold Brew, Grande (205 mg) with its source and a getcaffeineiq.com link.

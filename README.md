<img src="logo.png" width="80" alt="CaffeineIQ" align="right">

# CaffeineIQ MCP Server (free, no key)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-williamhsu-caffeineiq-mcp-13c4dffa/badge.svg)](https://www.tensorblock.co/mcp/servers/github-williamhsu-caffeineiq-mcp-13c4dffa)

A free, public [Model Context Protocol](https://modelcontextprotocol.io) server for caffeine, from [CaffeineIQ](https://getcaffeineiq.com) (getcaffeineiq.com).

It answers two questions: **how much caffeine is in this?** and **how late can I have it and still sleep?** The index covers about 10,000 coffees, coffee-shop drinks, energy drinks, sodas, teas, foods, supplements and medicines, with every figure taken from the brand's own published number, USDA FoodData Central, DailyMed or the NIH Dietary Supplement Label Database. The bedtime maths is the same model the CaffeineIQ iPhone app uses.

No sign-up, no API key, no OAuth. Point any MCP client at the URL and ask.

| | |
|---|---|
| **MCP endpoint** | `https://getcaffeineiq.com/mcp` |
| **Transport** | Streamable HTTP (plain JSON responses, stateless) |
| **Auth** | None |
| **Rate limit** | 30 requests a minute per IP |
| **Tools** | 6, all read-only |
| **Coverage** | About 10,000 drinks, foods and supplements |
| **Docs** | https://getcaffeineiq.com/mcp/ |
| **Official MCP registry** | `com.getcaffeineiq/caffeine` |

## Tools

| Tool | What it returns | Example questions |
|---|---|---|
| `search_caffeine` | Caffeine per serving for matching items, best match first, with serving size, mg per fl oz, source and a link. Filters: brand, category, min/max mg, sort by most or least caffeine. | "How much caffeine is in a Grande Starbucks Cold Brew?" "Which energy drinks have under 100 mg?" |
| `get_drink` | One item in full: caffeine and range, source, other sizes, share of the 400 mg daily guidance, and the latest time to have it before a 10 pm, 11 pm or midnight bedtime. | "How much caffeine is in a Monster, and when should I stop?" |
| `compare_drinks` | 2 to 5 drinks side by side, with the latest time to have each before a given bedtime. | "Red Bull vs Celsius vs Monster?" |
| `caffeine_cutoff` | The latest time to start a drink so caffeine stays under the sleep line from bedtime through 8 hours of sleep. Takes sensitivity, a personal half-life (or smoking, hormonal birth control, pregnancy) and what was already had today. | "I go to bed at 10:30. What's the latest I can have a latte?" |
| `caffeine_at_bedtime` | Caffeine still in the body at bedtime from a day of drinks, the peak, when it drops under the line, and the day's total against the 400 mg guidance. | "Latte at 8 am, Diet Coke at 3 pm: how much is in me at 11 pm?" |
| `list_brands` | Brands in the index with item counts, by category or name. | "Which energy drink brands do you cover?" |

Every item carries a link to its page on getcaffeineiq.com and to its source.

## Setup

### Claude (claude.ai and Claude Desktop)

Settings > Connectors > Add custom connector. Name: `CaffeineIQ`, URL: `https://getcaffeineiq.com/mcp`. Leave the OAuth fields empty.

### Claude Code

```bash
claude mcp add --transport http caffeineiq https://getcaffeineiq.com/mcp
```

### ChatGPT

Settings > Apps & Connectors > Advanced > turn on Developer mode, then Create. MCP server URL: `https://getcaffeineiq.com/mcp`, Authentication: No authentication.

### Cursor

`~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "caffeineiq": {
      "url": "https://getcaffeineiq.com/mcp"
    }
  }
}
```

### VS Code

`.vscode/mcp.json`:

```json
{
  "servers": {
    "caffeineiq": {
      "type": "http",
      "url": "https://getcaffeineiq.com/mcp"
    }
  }
}
```

### Cline

See [llms-install.md](llms-install.md).

### Clients that only run local (stdio) servers

Use the `mcp-remote` bridge:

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

## Try it with curl

```bash
curl -s https://getcaffeineiq.com/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"caffeine_cutoff","arguments":{"drink":"starbucks grande cold brew","bedtime":"11pm"}}}'
```

## About the numbers

- Caffeine figures are the source's published values per serving; recipes and brewing vary.
- Bedtime estimates use a one-compartment model with first-order absorption, an average adult half-life of 5 hours (adjustable) and a sleep line of 50 mg (25 mg sensitive, 100 mg tolerant). They are general information, not medical advice. Method: https://getcaffeineiq.com/how-it-works/
- Spot a wrong figure? https://getcaffeineiq.com/contact/

## Files

- `server.json`: the entry published to the [official MCP registry](https://registry.modelcontextprotocol.io).
- `llms-install.md`: install notes for AI coding agents (Cline and others).

This repository documents the hosted server; the server itself runs at getcaffeineiq.com. Questions: support@getcaffeineiq.com.

Operated by C6 Labs LLC. MIT licensed documentation.

# StatOrigin MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-sudoai-app-statorigin-mcp-e9adca33/badge.svg)](https://www.tensorblock.co/mcp/servers/github-sudoai-app-statorigin-mcp-e9adca33)

A public, read-only [Model Context Protocol](https://modelcontextprotocol.io) server for [StatOrigin](https://statorigin.org), a free, open archive of industry statistics. Every figure carries its publisher, its report and the sentence it was taken from.

This repository holds documentation and registry metadata only. The server is hosted at **https://statorigin.org/mcp**. Full docs: https://statorigin.org/docs/mcp

## Connect

- URL: `https://statorigin.org/mcp`
- Transport: Streamable HTTP (stateless JSON mode; `GET` returns 405)
- Authentication: none (no API key, no OAuth, no session)
- Protocol versions: 2025-11-25, 2025-06-18, 2025-03-26

### Claude Desktop

Claude Desktop: Settings → Connectors → Add custom connector, URL `https://statorigin.org/mcp`, no authentication. Or via `claude_desktop_config.json` with [`mcp-remote`](https://www.npmjs.com/package/mcp-remote):

```json
{
  "mcpServers": {
    "statorigin": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://statorigin.org/mcp"]
    }
  }
}
```

### Cursor (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "statorigin": { "url": "https://statorigin.org/mcp" }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "statorigin": { "type": "http", "url": "https://statorigin.org/mcp" }
  }
}
```

### ChatGPT

Add a remote MCP server with the URL above and no authentication.

### curl

```sh
curl -s https://statorigin.org/mcp \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Tools

All tools are read-only. A call returns at most 20 rows.

| Tool | Argument | Returns |
|---|---|---|
| `search` | `query` (string, 2–120 chars; a year in the query filters the period) | `results`, each with `id`, `title`, `url` |
| `fetch` | `id` (a `stat_` id from `search`) | `id`, `title`, `text`, `url`, `metadata` (value, unit, scale, period, region, publisher, source sentence, source document URL, StatOrigin URL) |
| `get_ranking` | `slug` (e.g. `crude-steel-production-by-country`) | comparable period and up to 20 ranked rows, each linked to its record |

## Limits

- 10,000 MCP requests per network address per day (separate from the REST API quota). Over the limit: HTTP 429 with `Retry-After`.
- No account. See the [privacy policy](https://statorigin.org/privacy) and [terms](https://statorigin.org/terms).

## License

- Data: the StatOrigin compilation is [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Cite the original publisher and the StatOrigin record.
- This repository's documentation: MIT.

## Cursor plugin

This repo is also a Cursor plugin (`.cursor-plugin/plugin.json`). It only points Cursor at the hosted, read-only MCP server `https://statorigin.org/mcp` (streamable HTTP, no auth). Tools: `search`, `fetch`, `get_ranking`.

- Docs: https://statorigin.org/docs/mcp
- Privacy: https://statorigin.org/privacy
- Terms: https://statorigin.org/terms

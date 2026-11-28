# Installing the Wattlas MCP Server

Wattlas provides a hosted remote Streamable HTTP Model Context Protocol (MCP) server for US data center intelligence. No local binary, Docker container, or npm package is required.

- **Endpoint:** `https://app.wattlas.io/mcp`
- **Transport:** `streamable-http` (`http`)
- **Authentication:** Optional OAuth 2.1 (PKCE S256, CIMD + DCR supported). Four public tools and three sample campus dossiers work without sign-in; full access across 10,600+ campuses and cleared government filings uses a Wattlas Pro account or `Authorization: Bearer wlt_...` Pro API key.

## Claude Code
```sh
claude mcp add --transport http wattlas https://app.wattlas.io/mcp
```

## Cursor (`.cursor/mcp.json` or `~/.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "wattlas": {
      "url": "https://app.wattlas.io/mcp"
    }
  }
}
```

## VS Code (`.vscode/mcp.json`)
```json
{
  "servers": {
    "wattlas": {
      "type": "http",
      "url": "https://app.wattlas.io/mcp"
    }
  }
}
```

## Headless / Scripted Agents (Wattlas Pro API Key)
Generate an API key in `https://app.wattlas.io/account` and pass it as a Bearer header:
```json
{
  "mcpServers": {
    "wattlas": {
      "type": "http",
      "url": "https://app.wattlas.io/mcp",
      "headers": {
        "Authorization": "Bearer wlt_YOUR_PRO_API_KEY"
      }
    }
  }
}
```

## Verify Installation
Ask your assistant:
> "Use Wattlas to check active data center moratoriums in Virginia and summarize the US data center pipeline."

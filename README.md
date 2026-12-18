<p align="center">
  <a href="https://wattlas.io/mcp/">
    <img src="./assets/icon.png" alt="Wattlas" width="72" height="72" />
  </a>
</p>

<h1 align="center">Wattlas MCP</h1>

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-wattlasio-wattlas-mcp-6386bd49/badge.svg)](https://www.tensorblock.co/mcp/servers/github-wattlasio-wattlas-mcp-6386bd49)

<p align="center">
  <strong>US Data Center Intelligence for Claude, ChatGPT, Cursor &amp; AI Agents</strong><br />
  Query 10,500+ US data center campuses, 1,100+ local moratoriums, 34 metro power markets, open jobs, and cited <code>.gov</code> filings directly from your AI assistant.
</p>

<p align="center">
  <a href="https://wattlas.io/mcp/"><strong>Docs</strong></a> ·
  <a href="https://wattlas.io/sample/"><strong>3 Sample Dossiers</strong></a> ·
  <a href="https://wattlas.io/pricing/"><strong>Pricing</strong></a> ·
  <a href="https://wattlas.io/privacy/"><strong>Privacy</strong></a> ·
  <a href="https://wattlas.io/terms/"><strong>Terms</strong></a>
</p>

---

- **Remote Endpoint:** `https://app.wattlas.io/mcp`
- **Transport:** Streamable HTTP (`streamable-http`) — no local binary, Docker container, or npm install required
- **Authentication:** Optional OAuth 2.1 (PKCE S256, CIMD + Dynamic Client Registration). **5 public tools + 3 full sample dossiers work without signing in.**
- **Registry ID:** `io.wattlas/wattlas`

> This repository contains the public MCP manifest and setup documentation. The hosted read-only MCP server runs at `https://app.wattlas.io/mcp`.

---

## Quick Setup

### Claude.ai &amp; Claude Desktop
1. Open **Settings → Connectors → Add custom connector** (or install **Wattlas** from the Claude Connectors Directory).
2. Paste `https://app.wattlas.io/mcp`.
3. Public tools work immediately; sign in with Google or email when prompted for full campus dossiers and filings.

### ChatGPT
1. Add **Wattlas** from the ChatGPT Apps Directory (or enable **Developer Mode** and add `https://app.wattlas.io/mcp`).
2. Public tools work without sign-in; connect your Wattlas account for full dossiers and filing search.

### Claude Code
```sh
claude mcp add --transport http wattlas https://app.wattlas.io/mcp
```

### Cursor (`.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "wattlas": {
      "url": "https://app.wattlas.io/mcp"
    }
  }
}
```

### VS Code &amp; GitHub Copilot (`.vscode/mcp.json`)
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

### Headless &amp; Scripted Agents (Wattlas Pro API Key)
Create an API key at [`app.wattlas.io/account`](https://app.wattlas.io/account) and pass it as a Bearer header:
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

---

## Tools (11 Read-Only Tools)

### Public — No Sign-In Required
| Tool | What it returns |
|---|---|
| `get_pipeline_summary` | US Pipeline, Operating, and Unconfirmed counts + disclosed vs. estimated MW by state or permit stage |
| `check_moratoriums` | Active, pending, extended, and expired county, city, and township data center moratoriums with citations |
| `get_metro_market` | 34 US metro power-market profiles: pipeline MW, ISO region, industrial power rates, land clearing, moratorium counts |
| `search_jobs` | Open US data center construction, engineering, and operations roles by state, city, or employer |
| `search_campuses` | Up to 5 public campus records per search without an account, or 10 with a free account. |
| `get_campus_dossier` *(samples)* | 3 full unlocked sample dossiers without sign-in: `c_1c0224764f`, `c_5cda962849`, `c_2b4dda183c` |

### [Wattlas Pro](https://wattlas.io/pricing/) (`$299/mo` or `$2,400/yr`)

Wattlas Pro is the paid plan for the US data center tracker at [wattlas.io](https://wattlas.io/). Try the [Stafford Technology Campus sample](https://wattlas.io/sample/#va) without signing in. The county filing names West Substation. The nearby 230 kV line is at Cranes Corner. The filing leaves the campus service voltage open.

| Tool | What it returns |
|---|---|
| `search_campuses` | Apply Pro filters and retrieve exact coordinates where available. |
| `get_campus_dossier` | Full modular campus dossiers: `core`, `grid`, `water_energy`, `diesel_epa`, `parcel_site`, `satellite`, `opposition`, `filings`, `jobs` |
| `list_filings` | Cleared primary-source `.gov` and civic filings with direct official URLs |
| `search_owners` | Owners, developers, operators, and tenants across their US campus portfolio |
| `get_campus_opposition` | Local moratoriums, petitions, contested lawsuits, and community signals |
| `get_site_rankings` | Rank campuses by backup diesel MW, disclosed water use, water stress, earthwork ahead of permit stage, pipeline MW, or grid rates |
| `screen_county` | Screen US counties for data center siting: ISO region, utilities, power rates, queue MW, hazard scores, employment, and pipeline count |

---

## Example Prompts

- *"Summarize Virginia's data center pipeline and separate disclosed from estimated megawatts."*
- *"Which active or pending data center moratoriums does Wattlas track in Georgia?"*
- *"Compare Northern Virginia and Dallas–Fort Worth by pipeline size and industrial power price."*
- *"Open the full Wattlas sample dossier for Stafford Technology Campus (`c_5cda962849`)."*
- *"List recent cleared Ohio data center government filings with direct official links."*

---

## Data Policy &amp; Support

- **Read-only:** Wattlas MCP tools only query cleared public-record data and never mutate external systems.
- **No prompt logging:** Aggregate tool-call metrics only; prompt text is never logged.
- **No personal data:** Organizations and public filings only.
- **Support:** [hello@wattlas.io](mailto:hello@wattlas.io) · [wattlas.io/removal/](https://wattlas.io/removal/)

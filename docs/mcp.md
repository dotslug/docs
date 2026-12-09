# Dotslug Remote MCP Server

Interactive client config generator: <https://dotslug.com/mcp-server> · Endpoint: `https://dotslug.com/mcp` · Transport: **Streamable HTTP** (`2025-03-26`)

Dotslug hosts a zero-install Streamable HTTP MCP server so AI coding agents can verify domain availability across 30 curated TLDs (plus any ICANN TLD), 30 developer/creator/social handles, and neutral 7-registrar annual renewal, Year-1, and 3-year total pricing during naming sessions.

## Authentication Modes

- **Anonymous trial (no header)**: 15 Core units / 24h per IP, up to 3 names per `check_batch`.
- **API key (`dsl_live_...`)**: Sign in at <https://dotslug.com/account> for 100 free non-expiring signup units (batch ≤5, 20 req/min, unlocks Extended 30-TLD and 30-handle presets). Prepaid credit packs from $5 unlock Deep Social (`instagram`, `linkedin`, `reddit`, `producthunt`) and up to 50 names per `check_batch`.

Send your key via `Authorization: Bearer dsl_live_...` or `X-API-Key: dsl_live_...`.

## Client Setup

### Claude Code

```bash
claude mcp add --transport http dotslug https://dotslug.com/mcp \
  --header "Authorization: Bearer dsl_live_your_key_here"
```

For anonymous trial mode, omit `--header`.

### Cursor (`.cursor/mcp.json` or `~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "dotslug": {
      "url": "https://dotslug.com/mcp",
      "headers": {
        "Authorization": "Bearer dsl_live_your_key_here"
      }
    }
  }
}
```

### OpenAI Codex CLI

```bash
export DOTSLUG_API_KEY="dsl_live_your_key_here"
codex mcp add dotslug \
  --url https://dotslug.com/mcp \
  --bearer-token-env-var DOTSLUG_API_KEY
```

### Windsurf (`~/.codeium/windsurf/mcp_config.json`)

```json
{
  "mcpServers": {
    "dotslug": {
      "serverUrl": "https://dotslug.com/mcp",
      "headers": {
        "Authorization": "Bearer dsl_live_your_key_here"
      }
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "dotslug": {
      "type": "http",
      "url": "https://dotslug.com/mcp",
      "headers": {
        "Authorization": "Bearer dsl_live_your_key_here"
      }
    }
  }
}
```

## Available Tools

All four tools are read-only, idempotent, and return typed JSON with honest 3-state verdicts (`available`, `taken`, `uncertain`) and clean direct registrar links (zero affiliate tags):

| Tool | Metering | Parameters | Purpose |
|---|---|---|---|
| `check_name` | 1–4 units | `name`, `tldPreset?`, `tlds?`, `handlePreset?`, `handles?`, `deepSocial?`, `forceRefresh?` | All-in-one check: 10 Core TLDs by default (or up to 30 curated / any ICANN TLD), 7-registrar renewal/Year-1/3-year quotes, and 4 default handles (`github`, `x`, `npm`, `pypi`) or up to 30 platforms. |
| `check_domains` | 1–2 units | `name`, `tldPreset?`, `tlds?`, `forceRefresh?` | Domain availability and neutral 7-registrar quotes (`cheapestRenewal`, `cheapestFirstYear`, `bestThreeYear`, `atCost` flag, direct `buyUrl`). |
| `check_handles` | 1–4 units | `name`, `handlePreset?`, `handles?`, `deepSocial?`, `forceRefresh?` | Username and handle availability across up to 30 developer, creator, social, and Deep Social platforms. |
| `check_batch` | 1–4 units / name | `names[]`, `tldPreset?`, `handlePreset?`, `deepSocial?`, `includeDomains?`, `includeHandles?` | Parallel screening of candidate names (Anon ≤3, Free Key ≤5, Paid packs ≤50; max 10 names when `deepSocial: true`). |

## Honest Metering & Result Interpretation

- Every target returns `available`, `taken`, or `uncertain` (with `reason` when inconclusive). Treat `uncertain` explicitly as unverified.
- When every checked target returns `uncertain` (or every requested Deep Social target returns `uncertain`), **0 units** are charged.
- For `available` domains, MCP responses surface `cheapestRenewal`, `cheapestFirstYear`, `bestThreeYear` (3-year total USD), and the top-level clean direct `buyUrl`.
- For `taken` domains, `vaneformUrl` links to an interactive traffic lookup on Vaneform.

## Machine-Readable Discovery Links

- `llms.txt`: <https://dotslug.com/llms.txt>
- Agent Skill Guide: <https://dotslug.com/skill.md>
- Authentication & Quotas: <https://dotslug.com/auth.md>
- MCP Server Card: <https://dotslug.com/.well-known/mcp/server-card.json>
- OpenAPI 3.1 Spec: <https://dotslug.com/openapi.json>
- MIT CLI, Skill & Templates Repo: <https://github.com/dotslug/dotslug>
- Official MCP Registry (`io.github.dotslug/dotslug`): <https://registry.modelcontextprotocol.io/v0/servers?search=dotslug>

# Remote Domain & Username MCP Server for Coding Agents

Originally published at <https://dotslug.com/mcp-server> on 2026-12-09 by Kai

## Summary

AI coding assistants frequently suggest project, CLI, or brand names without confirming whether matching domains or package names are free, forcing developers to break flow and check registrars and registries by hand. Dotslug solves this by hosting a zero-install Streamable HTTP MCP server at `https://dotslug.com/mcp` that plugs directly into Claude Code, Cursor, OpenAI Codex CLI, Windsurf, and VS Code with zero local Node or Python binaries to build or maintain.

Once connected, an agent gains four read-only, idempotent tools: `check_name` for combined domain and handle checks, `check_domains` for multi-TLD availability and registrar pricing, `check_handles` for developer and social usernames, and `check_batch` for parallel candidate screening. Each call can inspect 30 curated TLDs (plus any valid ICANN TLD via RDAP/WHOIS), 30 developer, creator, and social handles—including residential-proxied Deep Social platforms such as Instagram, LinkedIn, Reddit, and Product Hunt—and neutral 7-registrar renewal, Year-1, and 3-year total USD quotes with clean direct buy links.

To prevent false positives when upstream endpoints throttle or fail, every probe returns an honest `available`, `taken`, or `uncertain` verdict, and Dotslug bills 0 units whenever every target in a check returns `uncertain`. Teams can start immediately with an unauthenticated trial of 15 Core units per 24 hours per IP, add a free API key for 100 non-expiring signup units, or scale with one-time prepaid packs starting at $5 for 2,500 units and up to 50 names per batch.

## Key points and data

- Endpoint: `https://dotslug.com/mcp` (hosted Streamable HTTP MCP, protocol `2025-03-26`, zero local setup).
- Supported clients with copy-ready configs: Claude Code, Cursor, OpenAI Codex CLI, Windsurf, and VS Code.
- Four MCP tools: `check_name` (1–4 units), `check_domains` (1–2 units), `check_handles` (1–4 units), and `check_batch` (1–4 units/name, up to 3 anon, 5 free key, 50 paid packs; max 10 with `deepSocial`).
- Coverage: 30 curated TLDs (+ any valid ICANN TLD), 30 username/handle platforms, and 7 zero-affiliate registrars (`cheapestRenewal`, `cheapestFirstYear`, `bestThreeYear`, direct `buyUrl`).
- Access ladder: 15 Core units/24h anonymous trial, 100 non-expiring signup units on Free API Key, and Launch Pack at $5 for 2,500 non-expiring units (Builder $19 receives 13,800 units with +15% first top-up bonus).

## Read the full article

[Remote Domain & Username MCP Server for Coding Agents on Dotslug →](https://dotslug.com/mcp-server)

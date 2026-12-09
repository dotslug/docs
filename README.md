> **This is the official Dotslug docs and public resources repository.** The Dotslug product source is closed; this repository hosts public documentation, methodology, API/MCP setup guides, and article summaries only.

# Dotslug: domain availability checker, username checker, REST API and remote MCP

[Dotslug](https://dotslug.com) is an instant **domain availability checker** and **username & developer handle checker** built for founders, developers, and AI coding agents. In one pass across the web app, **JSON REST API** ([OpenAPI 3.1](https://dotslug.com/openapi.json)), or hosted **Streamable HTTP MCP** server (`https://dotslug.com/mcp`), Dotslug checks **30 curated TLDs** (plus any valid ICANN TLD via RDAP/WHOIS), **30 developer, creator, and social handles** with honest 3-state verdicts (`available`, `taken`, `uncertain`), and **zero-affiliate 7-registrar renewal and 3-year pricing**.

## Features

- **Multi-TLD domain availability checker**: live RDAP/WHOIS probes across 30 curated TLDs in 4 presets (`core`, `brand`, `tech`, `creator`) plus any valid ICANN TLD ([dotslug.com](https://dotslug.com)).
- **30-platform username & developer handle checker**: simultaneous availability checks across GitHub, npm, PyPI, GitLab, Hugging Face, Docker Hub, Crates.io, RubyGems, Homebrew, X, YouTube, Bluesky, and residential-proxied Deep Social platforms (Instagram/Threads, LinkedIn, Reddit, Product Hunt) ([/check/developer-handles](https://dotslug.com/check/developer-handles)).
- **Zero-affiliate 7-registrar pricing**: neutral annual renewal (default sort), Year-1 registration, and 3-year total ownership pricing across Cloudflare (at-cost), Porkbun, Spaceship, Dynadot, Namecheap, Name.com, and GoDaddy with clean direct registrar links ([/compare/cloudflare-vs-porkbun-vs-spaceship](https://dotslug.com/compare/cloudflare-vs-porkbun-vs-spaceship)).
- **Honest 3-state verdicts & fair metering**: inconclusive probes return `uncertain` with a reason; requests where every checked target returns `uncertain` charge 0 units ([docs/methodology.md](docs/methodology.md)).
- **Bulk screening & exports**: screen up to 50 candidate names per batch via Web Bulk with CSV/Markdown export ([/?mode=bulk](https://dotslug.com/?mode=bulk)) or `POST /api/v1/check` ([/bulk-domain-api](https://dotslug.com/bulk-domain-api)).
- **JSON REST API & OpenAPI 3.1**: self-serve `GET/POST /api/v1/check` with anonymous trial (15 units/24h), free API keys (100 non-expiring signup units), and zero IP allowlisting ([docs/api.md](docs/api.md)).
- **Hosted Streamable HTTP MCP**: zero-install remote MCP endpoint (`https://dotslug.com/mcp`) for Claude Code, Cursor, Codex, Windsurf, and VS Code ([docs/mcp.md](docs/mcp.md)).

## Key pages

| Page | URL |
|---|---|
| Live Checker & Web Bulk | <https://dotslug.com> · <https://dotslug.com/?mode=bulk> |
| API & MCP Reference | <https://dotslug.com/docs> · [API examples](docs/api.md) |
| OpenAPI 3.1 Specification | <https://dotslug.com/openapi.json> |
| Remote MCP Server Setup | <https://dotslug.com/mcp-server> · [MCP setup](docs/mcp.md) |
| Neutral Registrar Comparison | <https://dotslug.com/compare/cloudflare-vs-porkbun-vs-spaceship> |
| 30-Platform Handle Checker | <https://dotslug.com/check/developer-handles> |
| Namecheap API Alternative | <https://dotslug.com/alternatives/namecheap-api> |
| Bulk Domain Checker & API | <https://dotslug.com/bulk-domain-api> |
| Prepaid Credit Packs | <https://dotslug.com/pricing> |
| Brand & Press Kit | <https://dotslug.com/brand> |
| Agent Discovery Docs | <https://dotslug.com/llms.txt> · <https://dotslug.com/skill.md> · <https://dotslug.com/auth.md> |
| MIT CLI & MCP Kit | [dotslug/dotslug](https://github.com/dotslug/dotslug) · [Official MCP Registry (`io.github.dotslug/dotslug`)](https://registry.modelcontextprotocol.io/v0/servers?search=dotslug) |
| Open Pricing Dataset (CC BY 4.0) | [dotslug/registrar-pricing](https://github.com/dotslug/registrar-pricing) (30 TLDs × 7 registrars, weekly JSON/CSV snapshots) |
| Changelog | [CHANGELOG.md](CHANGELOG.md) |

## Docs in this repo

- [REST API guide](docs/api.md): `GET/POST /api/v1/check` curl examples, parameters, metering tiers, headers, and OpenAPI 3.1
- [Remote MCP setup](docs/mcp.md): Streamable HTTP configs for Claude Code, Cursor, Codex, Windsurf, and VS Code plus the 4 MCP tools
- [Methodology](docs/methodology.md): neutral 7-registrar renewal & 3-year pricing baseline and honest 3-state verdict model

## Articles

Concise summaries of Dotslug reference guides and comparisons, each linking back to the canonical page on dotslug.com. By Kai.

<!-- articles:start -->
- [Remote Domain & Username MCP Server for Coding Agents](articles/mcp-server.md) · 2026-12-09 · [original](https://dotslug.com/mcp-server)
- [Namecheap API Alternative (JSON REST, Zero IP Whitelist)](articles/namecheap-api-alternative.md) · 2026-12-09 · [original](https://dotslug.com/alternatives/namecheap-api)
- [Username & Developer Handle Checker Across 30 Platforms](articles/developer-handles.md) · 2026-12-09 · [original](https://dotslug.com/check/developer-handles)
- [Bulk Domain & Username Checker and API (Up to 50 Names/Batch)](articles/bulk-domain-api.md) · 2026-12-09 · [original](https://dotslug.com/bulk-domain-api)
- [Cloudflare vs Porkbun vs Spaceship: Neutral Domain Renewal & 3-Year Pricing](articles/cloudflare-vs-porkbun-vs-spaceship.md) · 2026-12-09 · [original](https://dotslug.com/compare/cloudflare-vs-porkbun-vs-spaceship)
<!-- articles:end -->

## 中文

**Dotslug（[dotslug.com](https://dotslug.com)）是一款面向开发者、创业团队与 AI 编程助手的实时域名与用户名/句柄查重平台。** 单次调用即可并发核验 30 个精选 TLD（涵盖 `core`、`brand`、`tech`、`creator` 预设及任意合法 ICANN 后缀）与 30 个开发、创作者和社交平台句柄（涵盖 GitHub、npm、PyPI、X 及深度社交平台 Instagram、LinkedIn、Reddit、Product Hunt）。所有查询遵循诚实三态判定（`available` / `taken` / `uncertain`），全 `uncertain` 结果自动免扣额度；7 家注册商报价全程零联盟链接、默认按年续费成本中立排序并同步提供首年与 3 年总价。提供网页流式查询、批量模式、JSON REST API（OpenAPI 3.1）与托管 Streamable HTTP MCP。

## License

Documentation and summaries in this repository are licensed under [CC BY 4.0](LICENSE); please attribute Dotslug and link back to the canonical page on `dotslug.com`. The Dotslug product and its closed source code are separate from this license.

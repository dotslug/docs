# Dotslug changelog

User-facing releases for [dotslug.com](https://dotslug.com). Dates use UTC+8. Infrastructure and internal maintenance changes are omitted.

<!-- changelog:start -->
## 2026-12-09
- **Initial public launch of Dotslug**: real-time streaming domain and username/handle availability checker at [dotslug.com](https://dotslug.com) with Web Bulk mode ([/?mode=bulk](https://dotslug.com/?mode=bulk)) and CSV/Markdown export.
- **30 curated TLDs + arbitrary ICANN TLD support**: `core` (10), `brand` (8), `tech` (6), `creator` (6), and `all` (30) presets plus explicit suffix checks via RDAP/WHOIS.
- **30 developer, creator, and social handles**: 11 developer/package registries, 8 social/community channels, 7 creator platforms, and 4 residential-proxied Deep Social platforms (Instagram/Threads, LinkedIn, Reddit, Product Hunt) with honest 3-state verdicts (`available`, `taken`, `uncertain`) and an automatic 0-unit waiver when all checked targets return `uncertain`.
- **Neutral 7-registrar renewal & 3-year pricing**: zero-affiliate direct registration links and annual renewal, Year-1, and 3-year total USD quotes across Cloudflare (at-cost), Porkbun, Spaceship, Dynadot, Namecheap, Name.com, and GoDaddy ([/compare/cloudflare-vs-porkbun-vs-spaceship](https://dotslug.com/compare/cloudflare-vs-porkbun-vs-spaceship)).
- **JSON REST API & OpenAPI 3.1**: self-serve `GET/POST /api/v1/check` (up to 50 names/batch on prepaid packs, zero IP allowlist) with machine-readable OpenAPI 3.1 spec at [/openapi.json](https://dotslug.com/openapi.json).
- **Hosted Streamable HTTP MCP**: zero-install remote MCP endpoint (`https://dotslug.com/mcp`) exposing `check_name`, `check_domains`, `check_handles`, and `check_batch` for Claude Code, Cursor, Codex, Windsurf, and VS Code, plus `/llms.txt`, `/skill.md`, `/auth.md`, and `/.well-known/mcp/server-card.json`.
- **Non-expiring prepaid credit packs**: anonymous Core trial (15 units/24h), free API keys (100 non-expiring signup units), and one-time packs (Launch $5 / 2,500 units, Builder $19 / 12,000 units, Scale $49 / 40,000 units) via Stripe (Card, Alipay, WeChat Pay) and NOWPayments Crypto.
- **High-intent reference pages & brand kit**: published `/mcp-server`, `/alternatives/namecheap-api`, `/check/developer-handles`, `/bulk-domain-api` (with interactive unit calculator), `/compare/cloudflare-vs-porkbun-vs-spaceship`, and `/brand`.
<!-- changelog:end -->

<!-- synced-through: #0 -->

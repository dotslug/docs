# Bulk Domain & Username Checker and API (Up to 50 Names/Batch)

Originally published at <https://dotslug.com/bulk-domain-api> on 2026-12-09 by Kai

## Summary

Naming sprints, domain-generator SaaS apps, and AI agent workflows rarely test one candidate at a time: they screen dozens or thousands of shortlists across multiple TLDs and developer handles before picking finalists. Traditional WHOIS APIs charge per individual domain lookup or lock users into recurring monthly subscriptions while omitting username checks and neutral registrar renewal pricing, forcing teams to stitch together separate domain and scraper pipelines.

Dotslug combines a zero-code Web Bulk workbench (`/?mode=bulk`) with a parallel `POST /api/v1/check` batch API and `check_batch` MCP tool that screen up to 50 candidate names per request on any prepaid pack (3 anonymous, 5 on a Free API Key, and 10 per batch when `deepSocial: true` is enabled). Each batch checks up to 30 curated TLDs, 30 developer and social handles, and 7 zero-affiliate registrars from one shared balance, and Web Bulk exports results straight to CSV or Markdown.

Metering is transparent per candidate name: 1 unit for Core (≤10 TLDs and ≤8 standard handles), 2 units for Extended (all 30 TLDs, all standard handles, or `forceRefresh`), 3 units for Deep Social, and 4 units for Extended plus Deep Social, with 0 units charged for any candidate whose targets all return `uncertain`. One-time non-expiring credit packs—Launch ($5 for 2,500 units), Builder ($19 for 12,000 units), and Scale ($49 for 40,000 units, $1.23 per 1,000 units)—eliminate monthly waste, and the page includes an interactive calculator to size packs and request counts in advance.

## Key points and data

- Batch capacity: up to 50 candidate names per `POST /api/v1/check` or `check_batch` call across all prepaid packs (3 anonymous, 5 Free API Key, 10 with `deepSocial: true`).
- Rate limits: 20 req/min on Free API Key; 60 req/min on Launch ($5), 100 req/min on Builder ($19), and 150 req/min on Scale ($49).
- Unit metering: 1 Core / 2 Extended / 3 Deep Social / 4 Extended + Deep Social per name; 0 units when every checked target returns `uncertain`.
- Non-expiring prepaid packs: Launch $5 (2,500 units, $2.00/1k), Builder $19 (12,000 units, $1.58/1k, +15% first top-up bonus = 13,800), Scale $49 (40,000 units, $1.23/1k, +15% first top-up bonus = 46,000 + PDF invoice).
- Zero-code Web Bulk workbench at `https://dotslug.com/?mode=bulk` exports parallel screening tables to CSV and Markdown using the same credit balance.

## Read the full article

[Bulk Domain & Username Checker + API on Dotslug →](https://dotslug.com/bulk-domain-api)

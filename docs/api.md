# Dotslug REST API

Full documentation: <https://dotslug.com/docs> · OpenAPI 3.1 spec: <https://dotslug.com/openapi.json> · Auth & quota guide: <https://dotslug.com/auth.md>

Base URL: `https://dotslug.com/api/v1`

Dotslug provides a standard JSON REST API for checking domain availability across 30 curated TLDs (plus any valid ICANN TLD), 30 developer/creator/social handles, and neutral 7-registrar renewal and Year-1 pricing with zero affiliate links and zero IP allowlisting.

## Authentication

Anonymous callers receive **15 Core units / 24h per IP** (batch limit 3 names). For higher limits, Extended presets (`tldPreset=all`, `handlePreset=all`, `forceRefresh=true`), or Deep Social, create a `dsl_live_...` API key at <https://dotslug.com/account> (includes **100 free non-expiring signup units**).

Send your key in either HTTP header:

```http
Authorization: Bearer dsl_live_your_key_here
```

```http
X-API-Key: dsl_live_your_key_here
```

## Endpoints

### 1. Single Check (`GET /api/v1/check`)

#### Anonymous Core trial (10 Core TLDs + 4 default handles: `github`, `x`, `npm`, `pypi`)

```bash
curl -sS "https://dotslug.com/api/v1/check?name=launchgrid"
```

#### Authenticated Extended + Deep Social check

```bash
curl -sS "https://dotslug.com/api/v1/check?name=launchgrid&tldPreset=all&handlePreset=social&deepSocial=true" \
  -H "Authorization: Bearer $DOTSLUG_API_KEY"
```

#### Arbitrary ICANN TLD via explicit suffix or `tlds`

```bash
curl -sS "https://dotslug.com/api/v1/check?name=launchgrid.store&handles=github,npm" \
  -H "Authorization: Bearer $DOTSLUG_API_KEY"
```

### 2. Single or Batch Check (`POST /api/v1/check`)

Check up to **50 candidate names** in one request on any prepaid pack (Anonymous ≤3, Free Key ≤5, Deep Social ≤10):

```bash
curl -sS -X POST "https://dotslug.com/api/v1/check" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $DOTSLUG_API_KEY" \
  -d '{
    "names": ["launchgrid", "voxly", "shipframe"],
    "tldPreset": "core",
    "handlePreset": "dev"
  }'
```

## Request Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `name` (or `q`) | `string` | — | Candidate name or domain with any valid ICANN TLD (`GET` or single-item `POST`). |
| `names` | `string[]` | — | Array of candidate names for batch `POST` (Anon ≤3, Free ≤5, Prepaid ≤50; ≤10 with `deepSocial`). |
| `tldPreset` | `enum` | `core` | `core` (10), `brand` (8), `tech` (6), `creator` (6), or `all` (30 curated TLDs; Extended 2u, API key required). |
| `tlds` | `string` / `string[]` | — | Explicit TLDs (comma-separated in `GET`, array in `POST`). Supports any valid ICANN TLD. More than 10 TLDs meters at Extended (2u). |
| `handlePreset` | `enum` | — | `core` (8), `dev` (8), `creator` (8), `social` (6), or `all` (30; Extended 2u, API key required). |
| `handles` | `string` / `string[]` | `github,x,npm,pypi` | Explicit subset of the 30 supported platforms. Pass `handles=` or `handles=none` on `GET` to skip handles. |
| `deepSocial` | `boolean` | `false` | Enables residential-proxied Deep Social checks (`instagram`, `linkedin`, `reddit`, `producthunt`). Requires prepaid credits. |
| `includeDomains` | `boolean` | `true` | Set `false` to check handles only. |
| `includeHandles` | `boolean` | `true` | Set `false` to check domains only. |
| `forceRefresh` | `boolean` | `false` | Bypass cache for live probes (Extended 2u, API key required). |

## Response Structure

Each checked name returns:
- `domains[]`: `domain`, `tld`, `status` (`available` | `taken` | `uncertain`), `method` (`rdap` | `whois` | `dns` | `upstream` | `cache`), `cached`, `checkedAt`, `latencyMs`, `registrars[]`, `cheapestRenewal`, `cheapestFirstYear`, `vaneformUrl`, and optional `reason`.
  - Each registrar entry provides `registrar`, `registrarName`, `firstYearUsd`, `renewalUsd`, `currency` (`USD`), `atCost`, and a clean direct `buyUrl` (zero affiliate parameters). Compute 3-year total USD as `firstYearUsd + renewalUsd * 2`.
- `handles[]`: `platform`, `platformLabel`, `category`, `tier`, `handle`, `status` (`available` | `taken` | `uncertain`), `profileUrl`, `method`, `cached`, `checkedAt`, `latencyMs`, and optional `reason`.
- `summary`: counts of `available`, `taken`, and `uncertain` domains and handles.
- `meta`: `tldPreset`, `handlePreset`, `deepSocialIncluded`, and `unitsCharged`.

## Tiered Unit Metering

| Tier | Scope per candidate name | Units / name | Access |
|---|---|---|---|
| **Core** | ≤10 TLDs and ≤8 non-deep handles, cached, `deepSocial=false` | **1** | Anonymous, Free Key, Prepaid |
| **Extended** | >10 TLDs (e.g. `tldPreset=all`), >8 non-deep handles (e.g. `handlePreset=all`), or `forceRefresh=true` | **2** | Free Key, Prepaid |
| **Deep Social** | `deepSocial=true` or any Deep Social platform (`instagram`, `linkedin`, `reddit`, `producthunt`) | **3** | Prepaid only (max 10 names/batch) |
| **Extended + Deep Social** | Extended scope combined with Deep Social | **4** | Prepaid only (max 10 names/batch) |
| **All-Uncertain Waiver** | Every checked target returns `uncertain`, all requested Deep Social targets return `uncertain`, or any `4xx`/`5xx` response | **0** | All tiers |

## Quotas & Prepaid Packs

| Tier | Price | Units | Max Batch | Rate Limit | Payment |
|---|---|---|---|---|---|
| Anonymous | $0 | 15 / 24h per IP (Core only) | 3 names | 24h cap | — |
| Free API Key | $0 | 100 signup units (never expire) | 5 names | 20 req/min | — |
| Launch (`starter_pack`) | $5 one-time | 2,500 non-expiring ($2.00/1k) | 50 names | 60 req/min | Stripe + NOWPayments Crypto |
| Builder (`builder_pack`) | $19 one-time | 12,000 non-expiring ($1.58/1k; +15% first top-up bonus = +1,800) | 50 names | 100 req/min | Stripe + NOWPayments Crypto |
| Scale (`scale_pack`) | $49 one-time | 40,000 non-expiring ($1.23/1k; +15% first top-up bonus = +6,000) | 50 names | 150 req/min | Stripe + NOWPayments Crypto |

One unified balance covers Web Bulk, REST API, and Remote MCP. Accounts with prepaid credits draw from prepaid balance first; when prepaid balance is 0, Free Key calls draw from the remaining 100-unit signup grant. First-time Builder & Scale buyers receive +15% bonus units (capped at 10,000 units).

## Response Headers & Errors

- `X-Dotslug-Remaining`: Remaining units in the active tier.
- `X-Dotslug-Plan`: `anonymous`, `free`, or `prepaid`.
- `X-Dotslug-Units-Charged`: Units deducted for the request (`0` on errors or all-uncertain checks).
- `X-Dotslug-Warning`: Emitted when remaining balance drops below 20% or to ≤100 units.
- `Retry-After`: Wait duration in seconds on `429 rate_limit_exceeded`.

Quota and auth failures (`401`, `402`, `429`) return a structured JSON envelope with `error.code`, `error.message`, `error.remaining`, `error.requestedUnits`, `error.upgradeUrl`, `error.accountUrl`, `error.recommendedPack`, and `error.agentHint`.

Full machine-readable schema: <https://dotslug.com/openapi.json>

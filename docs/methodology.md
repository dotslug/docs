# Dotslug Methodology

Neutral pricing comparison: <https://dotslug.com/compare/cloudflare-vs-porkbun-vs-spaceship> · Handle coverage: <https://dotslug.com/check/developer-handles> · Docs: <https://dotslug.com/docs>

This document explains how Dotslug verifies domain and username availability, how it classifies ambiguous probes, and how it maintains neutral registrar pricing across 7 registrars.

## 1. Neutral 7-Registrar Pricing Methodology

### Zero-Affiliate Policy

Dotslug carries **zero affiliate links, zero referral query parameters, and zero sponsored registrar placements**. Every outbound `buyUrl` points directly to the official registrar search or registration page. Ranking order is determined strictly by USD price.

### Covered Registrars & TLD Support (30 Curated TLDs)

Dotslug tracks a verified USD reference pricing baseline across **7 registrars** and **30 curated TLDs** (`core`: 10, `brand`: 8, `tech`: 6, `creator`: 6), with Porkbun fallback reference pricing for arbitrary valid ICANN TLDs:

| Registrar | Curated TLDs Supported | Key Characteristics |
|---|---|---|
| **Cloudflare Registrar** | 22 / 30 | Wholesale registry cost + ICANN fee (identical Year-1 and annual renewal, zero markup); requires Cloudflare DNS; omits 8 curated TLDs (`.sh`, `.gg`, `.so`, `.to`, `.vc`, `.now`, `.build`, `.bot`). |
| **Porkbun** | 29 / 30 | Broad TLD coverage (omits `.so`), custom nameservers supported, transparent renewal rates near wholesale. |
| **Spaceship** | 29 / 30 | Broad TLD coverage (omits `.so`), custom nameservers supported, competitive Year-1 and renewal pricing. |
| **Dynadot** | 30 / 30 | Full 30-TLD curated coverage including `.so` and niche developer/brand extensions. |
| **Namecheap** | 30 / 30 | Full 30-TLD curated coverage. |
| **Name.com** | 30 / 30 | Full 30-TLD curated coverage. |
| **GoDaddy** | 29 / 30 | Retail baseline anchor (omits `.now`). |

### Metrics & Default Ranking

- **Annual renewal rate (`renewalUsd`) — default sort**: Web Checker, Web Bulk, and the Compare table sort by annual renewal cost by default so multi-year recurring ownership cost is immediately visible.
- **Year-1 registration (`firstYearUsd`)**: Displayed alongside renewal to show introductory promotional discounts.
- **3-year total cost of ownership (`firstYearUsd + renewalUsd * 2`)**: Calculated consistently across all registrars (with 2-year minimum registration notes preserved on `.ai`).
- **Tie-breaking**: When two registrars share the exact same lowest price, an at-cost wholesale entry (`atCost: true`) takes precedence.

### Reference Baseline Verification

- **Snapshot verification date**: `2026-07-28` (USD standard standalone registration and renewal reference baseline).
- Across the 30 curated TLDs in the verified snapshot:
  - **Cloudflare Registrar** ranks #1 on annual renewal for **19 of its 22 supported TLDs**.
  - **Spaceship** ranks #1 on annual renewal for **8 TLDs** (including `.com` at $10.18/yr vs Cloudflare $10.44/yr, Porkbun $11.08/yr, and GoDaddy $22.99/yr) and ranks #1 on **3-year total for 22 of 30 TLDs**.
  - **Porkbun** ranks #1 on annual renewal for **2 TLDs**, and **Dynadot** ranks #1 on annual renewal for **1 TLD**.

## 2. Honest 3-State Availability Model

Domain registries and social platforms regularly rate-limit, challenge, or return ambiguous HTTP statuses. Collapsing failed probes into "available" produces false positives that waste founder and agent time. Dotslug uses an explicit **3-state verdict model** on every domain and handle check:

| Status | Meaning |
|---|---|
| `available` | Authoritative registry or platform response confirming the domain or handle is open at check time (e.g. RDAP 404 / WHOIS unregistered, or authoritative platform 404 / registry-not-found). |
| `taken` | Confirmed registered domain, active profile, or published package. Returned with a direct profile URL (for handles) or a `vaneformUrl` lookup link (for domains). |
| `uncertain` | Upstream endpoint timed out, rate-limited, or returned an inconclusive challenge. Returned with `method` and `reason` so callers can inspect or retry. |

### Domain Probe Layers

- **30 curated TLDs** in 4 presets:
  - `core` (10): `.com`, `.ai`, `.io`, `.dev`, `.app`, `.co`, `.net`, `.org`, `.sh`, `.xyz`
  - `brand` (8): `.gg`, `.so`, `.me`, `.to`, `.cc`, `.vc`, `.now`, `.pro`
  - `tech` (6): `.cloud`, `.tech`, `.run`, `.build`, `.tools`, `.bot`
  - `creator` (6): `.studio`, `.design`, `.page`, `.fm`, `.tv`, `.shop`
- **Arbitrary ICANN TLDs**: Any valid 2–24 letter ASCII ICANN TLD can be checked via explicit suffix (e.g. `name.store`) or the `tlds` parameter using RDAP with WHOIS fallback.

### Handle Probe Layers (30 Platforms)

1. **Developer & Package Registries (11)**: GitHub, npm, PyPI, GitLab, Hugging Face, Docker Hub, Crates.io, RubyGems, Homebrew, DEV.to, Hacker News — verified via direct authoritative API/registry endpoints.
2. **Social & Community (8)**: X, YouTube, Bluesky, Telegram, Discord, TikTok, Twitch, Pinterest — verified via live profile APIs and direct HTTP probes.
3. **Creator & Product (7)**: Substack, Medium, Figma, Dribbble, Gumroad, Linktree, Buy Me a Coffee — verified via direct HTTP profile probes.
4. **Deep Social (4)**: Instagram / Threads, LinkedIn, Reddit, Product Hunt — routed through residential proxies (`deepSocial=true`, prepaid packs) because datacenter IPs face strict anti-bot blocks.

### Fair Metering Waiver

Units are deducted only when Dotslug delivers actionable verdicts:
- **0 units charged** when every checked domain and handle returns `uncertain`.
- **0 units charged** when all requested Deep Social targets return `uncertain`.
- **0 units charged** on any `4xx` or `5xx` error response.

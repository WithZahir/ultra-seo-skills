---
name: ultra-google-data-hub
description: >
  Unified Google data connector skill that pulls live SEO intelligence from Google Search Console (GSC),
  Google Analytics 4 (GA4), and Google Keyword Planner — all through the existing API scripts
  in claude-seo-main/scripts/. Requires OAuth credentials configured via google_auth.py.
  Delivers clicks, impressions, CTR, position, organic traffic, top landing pages, keyword volumes,
  quick-win opportunities, traffic trends, and keyword ideas — all in one unified report.
  Use when user says "GSC data", "Search Console", "GA4 traffic", "Google Analytics",
  "keyword volume", "Keyword Planner", "organic traffic report", "click data",
  "impressions", "CTR", "search performance", or "connect Google".
user-invokable: true
argument-hint: "[domain] [days:28|90|180] [report:full|gsc|ga4|keywords]"
license: MIT
metadata:
  version: "1.0.0"
  category: seo
  sources: claude-seo-main scripts/google_auth.py + gsc_query.py + ga4_report.py + keyword_planner.py
---

# Ultra Google Data Hub (GSC + GA4 + Keyword Planner)

## Connection Architecture

```
Claude Code
    │
    ├── scripts/google_auth.py      ← Credential manager (OAuth / Service Account / API Key)
    │       │
    │       ├── Google Search Console API  (webmasters.readonly scope)
    │       ├── Google Analytics 4 API     (analytics.readonly scope)
    │       └── Google Ads API             (Keyword Planner, developer token required)
    │
    ├── scripts/gsc_query.py        ← GSC Search Analytics queries
    ├── scripts/ga4_report.py       ← GA4 organic traffic reports
    ├── scripts/gsc_inspect.py      ← URL indexation status
    ├── scripts/crux_history.py     ← 25-week CWV field data trends
    └── scripts/keyword_planner.py  ← Google Ads Keyword Planner
```

---

## Step 0: Authentication Setup

### Check Current Credential Status
```bash
python scripts/google_auth.py --check --json
```

Expected output per service:
| Service | Status | Auth Type |
|---------|--------|-----------|
| Google Search Console | ✅ Connected / ❌ Not configured | OAuth / Service Account |
| Google Analytics 4 | ✅ Connected / ❌ Not configured | OAuth / Service Account |
| PageSpeed Insights (CrUX) | ✅ Connected / ❌ Not configured | API Key |
| Google Keyword Planner | ✅ Connected / ❌ Not configured | Google Ads Developer Token |

### Credential Tiers

**Tier 1 — API Key Only (simplest)**
- Covers: PageSpeed Insights, CrUX field data
- Setup: Get API key from Google Cloud Console → Enable APIs
- Config: Add `psi_api_key` to `~/.config/claude-seo/google-api.json`

**Tier 2 — OAuth / Service Account (recommended)**
- Covers: GSC + GA4 + Indexing API
- Setup options:

**Option A — OAuth (for personal use):**
```bash
python scripts/google_auth.py --auth --creds /path/to/client_secret.json
```
Follow browser prompt → token saved to `~/.config/claude-seo/oauth-token.json`

**Option B — Service Account (for team/automation):**
1. Google Cloud Console → IAM → Create Service Account
2. Download JSON key
3. Add service account email to:
   - GSC → Settings → Users and permissions → Add user (Restricted)
   - GA4 → Admin → Property Access Management → Add user (Viewer)
4. Config: Add `service_account_path` to `~/.config/claude-seo/google-api.json`

**Tier 3 — Google Ads Developer Token (for Keyword Planner)**
- Covers: Exact keyword search volumes, keyword ideas, CPC data
- Setup:
  1. Sign in to Google Ads (free Manager account works)
  2. Tools & Settings → API Center → Apply for developer token
  3. Basic access = bucketed volumes (1K-10K); Standard = exact volumes
- Config:
```json
{
  "ads_developer_token": "YOUR_DEV_TOKEN",
  "ads_customer_id": "123-456-7890",
  "ads_login_customer_id": "123-456-7890"
}
```

### Config File Location
`~/.config/claude-seo/google-api.json`

```json
{
  "psi_api_key": "AIza...",
  "gsc_site_url": "sc-domain:example.com",
  "ga4_property_id": "123456789",
  "service_account_path": "~/.config/claude-seo/service-account.json",
  "oauth_client_path": "~/.config/claude-seo/client_secret.json",
  "ads_developer_token": "YOUR_TOKEN",
  "ads_customer_id": "123-456-7890"
}
```

---

## Data Module 1: Google Search Console

### Available Queries

**Full performance report (clicks, impressions, CTR, position):**
```bash
python scripts/gsc_query.py --property sc-domain:example.com --days 28 --dimensions query page --json
```

**Top queries by clicks:**
```bash
python scripts/gsc_query.py --property sc-domain:example.com --days 90 --dimensions query --json
```

**Top pages by impressions:**
```bash
python scripts/gsc_query.py --property sc-domain:example.com --days 28 --dimensions page --json
```

**URL indexation status:**
```bash
python scripts/gsc_inspect.py --url https://example.com/page --json
```

**Sitemap status:**
```bash
python scripts/gsc_query.py sitemaps --property sc-domain:example.com --json
```

### GSC Data Analysis Framework

**Quick Win Detection (auto-identified):**
A "quick win" is a keyword where:
- Position: 5–20 (close to top 5 but not there)
- Impressions: ≥ 100 (meaningful search volume)
- CTR: Below average for position (low — optimization opportunity)

Quick win logic:
```
if position >= 5 AND position <= 20
AND impressions >= 100
AND ctr < position_benchmark_ctr[round(position)]
→ Flag as QUICK WIN
```

CTR benchmarks by position:
| Position | Expected CTR |
|----------|-------------|
| 1 | 28–35% |
| 2 | 15–20% |
| 3 | 11–14% |
| 4–5 | 7–10% |
| 6–10 | 3–6% |
| 11–20 | 0.5–2% |

**CTR Anomaly Detection:**
- Page ranking in position 1 with CTR < 10% → title/meta description issue
- Page ranking in position 6–10 with CTR > 5% → optimize for position push
- Impressions high but clicks near zero → featured snippet steals clicks, consider AEO optimization

**Impression/Click Trend Analysis:**
Compare last 28 days vs prior 28 days:
- Impressions up + clicks flat = CTR declining (title/meta problem)
- Impressions flat + clicks up = CTR improving (good optimization signal)
- Both down = ranking loss (audit for technical issues or algorithm impact)
- Both up = positive organic growth

### GSC Output Format

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
GSC SEARCH PERFORMANCE: [domain]
Period: [start] to [end] | [X] days
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

TOTALS:
  Total Clicks:       [X,XXX]
  Total Impressions:  [X,XXX,XXX]
  Average CTR:        [X.X%]
  Average Position:   [XX.X]

VS PRIOR PERIOD:
  Clicks:       [+/-X%]  [▲/▼]
  Impressions:  [+/-X%]  [▲/▼]
  CTR:          [+/-X%]  [▲/▼]
  Position:     [+/-X]   [▲/▼]

TOP 10 QUERIES BY CLICKS:
  [keyword] | [clicks] | [impressions] | [CTR%] | [position]

TOP 10 PAGES BY CLICKS:
  [url] | [clicks] | [impressions] | [CTR%] | [position]

⚡ QUICK WINS (positions 5–20 with high impression count):
  [keyword] | Pos: [X] | Imp: [X,XXX] | CTR: [X%]
  Action: [specific optimization recommendation]

🔴 CTR ANOMALIES:
  [keyword or page] | Issue: [Low CTR for position]
  Action: [rewrite title / meta description]

DEVICE BREAKDOWN:
  Desktop: [X%] | Mobile: [X%] | Tablet: [X%]

COUNTRY BREAKDOWN (Top 5):
  [country]: [X%] of clicks
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Data Module 2: Google Analytics 4

### Available Reports

**Organic traffic overview (28 days):**
```bash
python scripts/ga4_report.py --property 123456789 --days 28 --report organic --json
```

**Top organic landing pages:**
```bash
python scripts/ga4_report.py --property 123456789 --days 28 --report top-pages --json
```

**Device breakdown:**
```bash
python scripts/ga4_report.py --property 123456789 --days 28 --report device --json
```

**Country breakdown:**
```bash
python scripts/ga4_report.py --property 123456789 --days 28 --report country --json
```

**CrUX 25-week CWV trend:**
```bash
python scripts/crux_history.py --url https://example.com --json
```

### GA4 Data Analysis Framework

**Organic Traffic Health Indicators:**

| Metric | Healthy | Warning | Critical |
|--------|---------|---------|----------|
| Organic session trend | Growing or stable | Flat >3 months | Declining >20% |
| Bounce rate | < 50% | 50–70% | > 70% |
| Avg session duration | > 2 min | 1–2 min | < 1 min |
| Engagement rate | > 55% | 40–55% | < 40% |
| Pages/session | > 2 | 1.5–2 | < 1.5 |

**Cross-Reference with GSC:**
Combine GSC clicks + GA4 sessions to detect discrepancies:
- GSC clicks >> GA4 sessions → possible tracking issue, bot traffic, or GA4 misconfiguration
- GA4 sessions >> GSC clicks → direct/referral traffic misattributed as organic

**Landing Page Quality Analysis:**
For each top organic landing page, identify:
- High sessions + high bounce rate → content/UX mismatch with search intent
- High sessions + low engagement rate → content not meeting expectations
- Low sessions + high engagement → underoptimized high-quality page (push with SEO)
- Zero organic sessions → page may not be indexed or targeting wrong keywords

### GA4 Output Format

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
GA4 ORGANIC TRAFFIC REPORT: [property ID]
Period: [start] to [end] | [X] days
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

ORGANIC TOTALS:
  Sessions:           [X,XXX]
  Users:              [X,XXX]
  Pageviews:          [X,XXX]
  Avg Daily Sessions: [XXX]
  Bounce Rate:        [X.X%]  [Good/Warning/Critical]
  Avg Session Dur:    [X:XX]
  Engagement Rate:    [X.X%]  [Good/Warning/Critical]

API QUOTA: [X tokens used] / [X remaining] (daily)

TOP 10 ORGANIC LANDING PAGES:
  [/url] | [sessions] | [bounce%] | [engagement%]

DEVICE SPLIT:
  Desktop: [X%] | Mobile: [X%] | Tablet: [X%]

TOP 5 COUNTRIES:
  [country]: [X sessions] ([X%])

TRAFFIC TREND (last 28 days):
  [Sparkline or week-over-week breakdown]

⚠️ PAGES NEEDING ATTENTION:
  [url] | High bounce ([X%]) → content/intent mismatch
  [url] | Low engagement ([X%]) → UX or content depth issue
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Data Module 3: Google Keyword Planner

### Available Queries

**Keyword ideas from seed:**
```bash
python scripts/keyword_planner.py ideas "seo tools" --limit 50 --json
```

**Exact volume for specific keywords:**
```bash
python scripts/keyword_planner.py volume "seo tools,seo audit,seo checker" --json
```

**Location-specific data (US default, change with --location):**
```bash
python scripts/keyword_planner.py ideas "local seo" --location 2840 --language 1000 --json
# Location IDs: 2840=US, 2826=UK, 2124=Canada, 2036=Australia
```

### Keyword Planner Data Fields

| Field | Description | SEO Use |
|-------|-------------|---------|
| `avg_monthly_searches` | Average monthly search volume | Target selection |
| `competition` | LOW / MEDIUM / HIGH | Difficulty proxy |
| `competition_index` | 0–100 (advertiser competition) | Difficulty proxy |
| `low_top_of_page_bid` | Lowest CPC bid | Commercial intent signal |
| `high_top_of_page_bid` | Highest CPC bid | Commercial intent signal |
| `monthly_volumes` | 12-month volume trend | Seasonality analysis |

> **Note on access tiers:**
> - Accounts with **no active ad spend**: bucketed volumes (1K–10K, 10K–100K)
> - Accounts with **active ad spend OR standard access**: exact monthly volumes
> - Exact volumes require Google Ads developer token with Standard Access

### Keyword Planner Analysis Framework

**CPC as Commercial Intent Signal:**
| CPC Range | Intent Level | SEO Implication |
|-----------|-------------|-----------------|
| > $10 | Very high commercial intent | High conversion potential, worth ranking effort |
| $3–$10 | High commercial intent | Strong bottom-funnel opportunity |
| $1–$3 | Medium commercial intent | Mid-funnel content opportunity |
| < $1 | Low/informational intent | Top-funnel traffic only |

**Seasonality Analysis (from monthly_volumes):**
- Identify months with peak/trough volume
- Schedule content creation 6–8 weeks before seasonal peak
- Adjust bid expectations for seasonal keywords

### Keyword Planner Output Format

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
KEYWORD PLANNER DATA: "[seed keyword]"
Location: [location] | Language: [language]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

TOP 20 KEYWORD IDEAS:
  [keyword] | Vol: [X,XXX] | Comp: [L/M/H] | CPC: $[X.XX]–$[X.XX]

SEASONALITY HIGHLIGHTS:
  Peak months: [month list]
  Trough months: [month list]

COMMERCIAL INTENT TIER:
  High CPC (>$5):    [list] ← prioritize for conversion content
  Medium CPC ($1–5): [list] ← mid-funnel content
  Low CPC (<$1):     [list] ← awareness/informational content

CROSS-REFERENCE WITH GSC:
  Already ranking for: [keywords currently in GSC data]
  Not yet targeting:   [high-value keywords with no GSC impressions]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Combined Full Report (All 3 Sources)

When `report=full`, run all three modules and synthesize:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ULTRA GOOGLE DATA HUB: [domain]
Period: [date range] | Generated: [date]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

DATA SOURCES CONNECTED:
  ✅ Google Search Console  [X,XXX rows fetched]
  ✅ Google Analytics 4     [property XXXXXXXXX]
  ✅ Keyword Planner        [X keyword ideas]
  [❌ Keyword Planner]      [No ads developer token — configure for volume data]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SECTION 1: ORGANIC VISIBILITY (GSC)
[... GSC output ...]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SECTION 2: ORGANIC TRAFFIC (GA4)
[... GA4 output ...]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SECTION 3: KEYWORD OPPORTUNITIES (Keyword Planner)
[... Keyword Planner output ...]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SECTION 4: CROSS-SOURCE INSIGHTS

GSC + GA4 CORRELATION:
  GSC Clicks (28d):    [X,XXX]
  GA4 Org Sessions:    [X,XXX]
  Match Rate:          [X%]  [Normal / Discrepancy detected]

TOP QUICK WINS (GSC positions 5–20 + Keyword Planner volume confirmation):
  [keyword] | Pos: [X] | Vol: [X,XXX] | CPC: $[X] | Action: [specific fix]

CONTENT GAPS (Keyword Planner ideas with ZERO GSC impressions):
  [keyword] | Vol: [X,XXX] | Intent: [type] | Action: Create new content

HIGH-VALUE PAGES LOSING TRAFFIC (GA4 decline + GSC position drop):
  [/page] | Sessions -[X%] | Position: [X] → [X] | Action: [fix]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TOP 10 ACTION ITEMS (by revenue impact):
  1. [action] — [data source evidence] — [expected impact]
  2. ...
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| `Permission denied (403) on GSC` | Service account not added to GSC | GSC → Settings → Users → Add service account email |
| `Permission denied (403) on GA4` | Service account not added to GA4 | GA4 → Admin → Property Access → Add service account email as Viewer |
| `Property not found (404) on GSC` | Wrong property URL format | Use `sc-domain:example.com` (no trailing slash) or `https://example.com/` (with trailing slash) |
| `Property not found on GA4` | Wrong property ID | Find numeric ID in GA4 Admin → Property Details |
| `Keyword Planner: no developer token` | Missing Google Ads token | Apply at ads.google.com → Tools → API Center |
| `Bucketed volumes (1K-10K)` | No active ad spend | Normal for new Ads accounts; exact volumes need Standard Access |
| `CrUX data unavailable` | Low-traffic site | Minimum traffic threshold needed; use Lighthouse lab data instead |
| `OAuth token expired` | Token >60 days old | Re-run `python scripts/google_auth.py --auth --creds /path/to/client_secret.json` |

## Integration with Other Ultra Skills

After pulling Google data, feed directly into:
- `ultra-seo-full-audit` — enriches Technical and Content sections with real field data
- `ultra-performance-cwv` — CrUX field data replaces lab estimates
- `ultra-keyword-strategy` — Keyword Planner volumes + GSC impression data for realistic scoring
- `ultra-content-eeat` — GA4 engagement rates identify low-quality content pages
- `ultra-competitive-intel` — GSC position data as baseline for competitor gap analysis
- `ultra-onpage-meta` — GSC CTR anomalies identify pages needing title/meta rewrites

---
name: ultra-ahrefs-intel
description: >
  Unified Ahrefs API intelligence skill combining the pre-configured Ahrefs MCP server
  + Moz API fallback + Common Crawl fallback. Pulls keyword rankings, backlink profiles,
  site audits, organic traffic estimates, DR/UR scores, SERP positions, content gaps,
  and competitor intelligence — all from Ahrefs' live data.
  Requires Ahrefs MCP configured in .mcp.json OR AHREFS_API_KEY environment variable.
  Use when user says "Ahrefs", "check DR", "domain rating", "Ahrefs backlinks",
  "keyword rankings", "organic keywords", "Ahrefs site audit", "Ahrefs traffic",
  "referring domains", "check Ahrefs data", or "keyword difficulty".
user-invokable: true
argument-hint: "[domain or url] [report:overview|keywords|backlinks|audit|competitors]"
license: MIT
metadata:
  version: "1.0.0"
  category: seo
  sources: seo-geo-claude-skills-main Ahrefs MCP + claude-seo-main backlinks_auth.py + moz_api.py
  env: AHREFS_API_KEY
---

# Ultra Ahrefs Intelligence Hub (2026)

## Connection Architecture

```
Claude Code
    │
    ├── .mcp.json (Ahrefs MCP Server — HTTP-based, pre-configured)
    │       │
    │       └── Ahrefs API v3
    │               ├── Site Explorer    (backlinks, organic keywords, traffic)
    │               ├── Keywords Explorer (volume, difficulty, SERP)
    │               ├── Site Audit       (technical issues)
    │               └── Content Explorer (top content, best by links)
    │
    ├── scripts/moz_api.py             ← Fallback: DA/PA/Spam Score
    └── scripts/commoncrawl_graph.py   ← Fallback: domain-level PageRank
```

---

## Step 0: Connection Setup

### Option A — Ahrefs MCP Server (Recommended)

The Ahrefs MCP server is **pre-configured** in `.mcp.json` of `seo-geo-claude-skills-main`.

**Check if MCP is active:**
```bash
# In Claude Code, check available MCP tools:
# The Ahrefs MCP exposes tools prefixed with: ahrefs_*
```

**If not yet configured, add to your project's `.mcp.json`:**
```json
{
  "mcpServers": {
    "ahrefs": {
      "type": "http",
      "url": "https://mcp.ahrefs.com",
      "headers": {
        "Authorization": "Bearer YOUR_AHREFS_API_TOKEN"
      }
    }
  }
}
```

Get your API token: Ahrefs → Account Settings → API → Generate Token

**Pricing note:** Ahrefs API calls consume "rows" from your Ahrefs plan. Each query costs a certain number of rows. Monitor usage at Ahrefs → Account → API Usage.

### Option B — Environment Variable

```bash
export AHREFS_API_KEY="your_ahrefs_api_token"
```

Or add to `~/.config/claude-seo/google-api.json`:
```json
{
  "ahrefs_api_key": "your_ahrefs_api_token"
}
```

### Option C — Fallback Chain (when Ahrefs unavailable)

| Priority | Source | Coverage | Confidence |
|----------|--------|----------|------------|
| 1 | Ahrefs MCP | Full: DR, UR, keywords, backlinks, traffic | 1.0 |
| 2 | Moz API (free signup) | DA, PA, Spam Score, linking domains | 0.85 |
| 3 | Common Crawl | Domain in-degree, PageRank | 0.50 |

Check fallback availability:
```bash
python scripts/backlinks_auth.py --check --json
```

---

## Data Module 1: Site Overview

### Pull Domain Overview
```
MCP Tool: ahrefs_site_explorer_overview
Input: { "target": "example.com", "mode": "domain" }
```

**Metrics pulled:**

| Metric | Description | SEO Interpretation |
|--------|-------------|-------------------|
| `domain_rating` | DR 0–100 | Overall authority (backlink strength) |
| `url_rating` | UR 0–100 | Page-level authority |
| `organic_keywords` | # keywords in top 100 | Organic footprint size |
| `organic_traffic` | Estimated monthly organic visits | Traffic value proxy |
| `organic_traffic_value` | USD value of organic traffic | Business value of SEO |
| `referring_domains` | # unique domains linking | Link diversity |
| `backlinks` | Total backlink count | Link quantity |
| `linked_domains` | # domains this site links to | Outbound link profile |

### DR Score Interpretation

| DR Range | Authority Level | Typical Profile |
|----------|----------------|-----------------|
| 0–20 | Very low | New sites, thin link profiles |
| 21–40 | Low | Small/niche sites, early-stage |
| 41–60 | Medium | Established niche sites |
| 61–75 | High | Well-known industry sites |
| 76–90 | Very high | Major industry authorities |
| 91–100 | Exceptional | Wikipedia, BBC, NYT level |

### Site Overview Output
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
AHREFS SITE OVERVIEW: [domain]
Data Source: Ahrefs MCP | Date: [date]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

AUTHORITY:
  Domain Rating (DR):      [XX]/100  [████████░░]
  URL Rating (UR):         [XX]/100

ORGANIC SEARCH:
  Organic Keywords:        [X,XXX]  (keywords in top 100)
  Estimated Monthly Traffic: [X,XXX]
  Traffic Value:           $[X,XXX]/mo  (equivalent paid traffic cost)

BACKLINK PROFILE:
  Referring Domains:       [X,XXX]
  Total Backlinks:         [XX,XXX]
  Follow / Nofollow:       [X%] / [X%]
  New Links (30d):         [+XXX]
  Lost Links (30d):        [-XXX]

HEALTH INDICATORS:
  DR vs Industry avg:      [Above/Below/At] average for [niche]
  Traffic trend (90d):     [Growing/Stable/Declining]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Data Module 2: Organic Keywords & Rankings

### Pull Organic Keywords
```
MCP Tool: ahrefs_site_explorer_organic_keywords
Input: {
  "target": "example.com",
  "mode": "domain",
  "limit": 100,
  "order_by": "traffic:desc"
}
```

### Pull SERP History for a Keyword
```
MCP Tool: ahrefs_keywords_explorer_serp_history
Input: { "keyword": "seo tools", "country": "us" }
```

### Keyword Analysis Framework

**Ranking Distribution Analysis:**
| Position Range | Status | Action |
|---------------|--------|--------|
| 1–3 | Top positions — protect | Monitor for drops, optimize CTR |
| 4–10 | First page — grow | Internal links, content depth, backlinks |
| 11–20 | Page 2 — quick wins | Title optimization, content update, links |
| 21–50 | Climbing | Content gap analysis, E-E-A-T improvement |
| 51–100 | Indexing confirmed | Long-term strategy needed |

**Traffic Value Leaders:**
Keywords where Ahrefs' `traffic_value` (CPC × monthly traffic estimate) is highest = most commercially valuable pages.

**Featured Snippet Opportunities:**
Keywords where site ranks 2–5 AND a featured snippet exists = target for AEO optimization.

### Keyword Rankings Output
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
AHREFS ORGANIC KEYWORDS: [domain]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

RANKING DISTRIBUTION:
  Positions 1–3:   [XXX] keywords  ([X%] of total)
  Positions 4–10:  [XXX] keywords  ([X%])
  Positions 11–20: [XXX] keywords  ([X%] — QUICK WINS)
  Positions 21–50: [XXX] keywords  ([X%])
  Positions 51–100:[XXX] keywords  ([X%])

TOP 20 KEYWORDS BY TRAFFIC:
  [keyword] | Pos: [X] | Vol: [X,XXX] | Traffic: [XXX] | KD: [XX]

⚡ QUICK WINS (positions 11–20, volume >500):
  [keyword] | Pos: [XX] | Vol: [X,XXX] | KD: [XX]
  Action: [content update / build X links / fix title]

🏆 TOP TRAFFIC PAGES:
  [/url] | Keywords: [XXX] | Est. Traffic: [X,XXX]/mo

📈 KEYWORDS WITH FEATURED SNIPPETS:
  [keyword] | Your Pos: [X] | Snippet exists → AEO opportunity
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Data Module 3: Backlink Profile (Ahrefs-powered)

### Pull Backlink Data
```
MCP Tool: ahrefs_site_explorer_backlinks
Input: {
  "target": "example.com",
  "mode": "domain",
  "limit": 100,
  "order_by": "domain_rating:desc"
}
```

### Pull Referring Domains
```
MCP Tool: ahrefs_site_explorer_referring_domains
Input: {
  "target": "example.com",
  "mode": "domain",
  "limit": 100
}
```

### Pull Anchors
```
MCP Tool: ahrefs_site_explorer_anchors
Input: { "target": "example.com", "mode": "domain" }
```

### Pull New/Lost Backlinks
```
MCP Tool: ahrefs_site_explorer_new_lost_backlinks
Input: {
  "target": "example.com",
  "mode": "domain",
  "select": "new",
  "history_type": "monthly",
  "limit": 50
}
```

### Backlink Quality Scoring with Ahrefs Data

Ahrefs provides exact DR scores per referring domain — use these thresholds:

| Ahrefs DR | Quality Tier | Weight in Score |
|-----------|-------------|-----------------|
| 70–100 | Tier 1 — Premium | High weight |
| 50–69 | Tier 2 — Strong | Good weight |
| 30–49 | Tier 3 — Average | Moderate weight |
| 10–29 | Tier 4 — Weak | Low weight |
| 0–9 | Tier 5 — Very weak / spam | Negative if >30% of profile |

**Spam/toxic detection with Ahrefs:**
- Link spam score > 45 (Ahrefs spam score) → review for disavow
- 0% traffic on linking domain → PBN/link farm signal
- Anchor text >30% exact match → over-optimization risk

### Backlink Output
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
AHREFS BACKLINK PROFILE: [domain]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

PROFILE HEALTH SCORE: XX/100

OVERVIEW:
  Referring Domains:   [X,XXX]
  Total Backlinks:     [XX,XXX]
  Follow Ratio:        [X%]
  New (30d):           [+XXX]
  Lost (30d):          [-XXX]
  Net Velocity:        [+/-XXX/month]

DR DISTRIBUTION:
  DR 70+:  [XXX] domains  ([X%])  ← Premium authority
  DR 50–69:[XXX] domains  ([X%])
  DR 30–49:[XXX] domains  ([X%])
  DR 10–29:[XXX] domains  ([X%])
  DR 0–9:  [XXX] domains  ([X%])  ← Review for spam

TOP 10 HIGHEST-DR REFERRING DOMAINS:
  [domain] | DR: [XX] | Links: [X] | Anchor: [text]

ANCHOR TEXT DISTRIBUTION:
  Branded:     [X%]  [Good/Warning]
  Exact-match: [X%]  [Good/Warning — >15% = risk]
  URL/naked:   [X%]
  Generic:     [X%]
  Other:       [X%]

⚠️ TOXIC LINKS (spam score >45):
  [domain] | Spam: [XX] | Action: Review for disavow

LINK VELOCITY TREND (12 months):
  [Monthly new/lost chart or table]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Data Module 4: Keyword Research (Ahrefs Keywords Explorer)

### Pull Keyword Data
```
MCP Tool: ahrefs_keywords_explorer_volume
Input: {
  "keywords": ["seo tools", "seo audit", "technical seo"],
  "country": "us"
}
```

### Pull Keyword Ideas
```
MCP Tool: ahrefs_keywords_explorer_matching_terms
Input: {
  "keyword": "seo",
  "country": "us",
  "limit": 100
}
```

### Pull Keyword Difficulty
```
MCP Tool: ahrefs_keywords_explorer_keyword_difficulty
Input: { "keyword": "seo tools", "country": "us" }
```

### Ahrefs vs Google Keyword Planner — Combined Intelligence

| Data Point | Ahrefs | Google KWP | Use |
|-----------|--------|-----------|-----|
| Search volume | Clickstream-based | Google Ads data | Both for triangulation |
| Keyword Difficulty (KD) | Ahrefs proprietary 0–100 | Competition (L/M/H) | KD more granular |
| CPC | Estimated | Exact (from Ads) | KWP more accurate for CPC |
| Clicks | Ahrefs provides actual CTR-adjusted click estimates | Not available | Ahrefs unique |
| Return Rate | Ahrefs shows repeat search behavior | Not available | Ahrefs unique |
| Parent Topic | Groups variations | Not available | Ahrefs unique |
| SERP Features | Shows featured snippets, PAA, etc. | Not available | Ahrefs unique |

**Best practice:** Cross-reference both sources:
- Ahrefs KD for difficulty assessment
- Google KWP for CPC and commercial intent
- Ahrefs clicks estimate for realistic traffic projections

### Keyword Research Output
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
AHREFS KEYWORD INTELLIGENCE: [seed keyword]
Country: [country] | Date: [date]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

TARGET KEYWORD ANALYSIS:
  [keyword] | Vol: [X,XXX] | KD: [XX] | CPC: $[X.XX]
  Clicks: [X,XXX] | Return Rate: [X.X] | Parent Topic: [topic]
  SERP Features: [Featured Snippet/PAA/Images/Videos]
  Top-ranking pages: [avg DR of top 10 = difficulty signal]

TOP KEYWORD IDEAS BY TRAFFIC POTENTIAL:
  [keyword] | Vol: [X,XXX] | KD: [XX] | Clicks: [X,XXX]

KEYWORD DIFFICULTY GUIDE (Ahrefs KD):
  KD 0–10:  Can rank with a new page + few links
  KD 11–30: Need decent content + some backlinks
  KD 31–50: Competitive — need strong content + link building
  KD 51–70: Hard — high DR site or major link effort needed
  KD 71+:   Very hard — likely dominated by major brands

PARENT TOPIC CLUSTERS:
  [parent topic] → [child keywords that can be targeted by same page]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Data Module 5: Competitor Gap Analysis

### Pull Content Gap (keywords competitors rank for, you don't)
```
MCP Tool: ahrefs_site_explorer_content_gap
Input: {
  "target": "your-domain.com",
  "targets": ["competitor1.com", "competitor2.com"],
  "mode": "domain"
}
```

### Pull Competing Domains
```
MCP Tool: ahrefs_site_explorer_competing_domains
Input: { "target": "example.com", "mode": "domain" }
```

### Competitor Overview Comparison
Pull `ahrefs_site_explorer_overview` for each competitor, then compare:
- DR vs your DR
- Organic keywords vs yours
- Estimated traffic vs yours
- Referring domains vs yours

### Competitor Gap Output
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
AHREFS COMPETITOR ANALYSIS: [your domain]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

COMPETITIVE LANDSCAPE:
| Domain | DR | Organic Keywords | Est. Traffic | Ref. Domains |
|--------|----|-----------------|-----------  |-------------|
| [yours] | XX | X,XXX | X,XXX | X,XXX |
| [comp1] | XX | X,XXX | X,XXX | X,XXX |
| [comp2] | XX | X,XXX | X,XXX | X,XXX |

YOUR POSITION: [#X of Y analyzed]
BIGGEST GAP: [metric where you fall behind most]

CONTENT GAPS (keywords ALL competitors rank for, you don't):
  [keyword] | Vol: [X,XXX] | KD: [XX] | Competitors ranking: [list]
  Action: Create [content type] targeting this keyword

BACKLINK GAPS (domains linking to competitors but not you):
  [domain] | DR: [XX] | Links to: [competitor] | Outreach angle: [specific approach]

TRAFFIC OPPORTUNITY:
  If you captured [X%] of competitor traffic for gap keywords:
  Estimated additional monthly visits: [X,XXX]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Data Module 6: Ahrefs Site Audit (Technical)

### Pull Site Audit Data
```
MCP Tool: ahrefs_site_audit_overview
Input: { "target": "example.com" }
```

### Site Audit Issue Categories
| Category | What Ahrefs Checks |
|----------|-------------------|
| Indexability | Noindex, blocked by robots, canonical issues |
| Content | Duplicate content, thin content, missing meta |
| Links | Broken links (3xx, 4xx), redirect chains |
| Performance | Slow pages, large images |
| Mobile | Mobile usability issues |
| External Links | Broken outbound links |

---

## Full Ahrefs Intelligence Report

When `report=full`, run all modules:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ULTRA AHREFS INTELLIGENCE: [domain]
Generated: [date] | Data: Live from Ahrefs API
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

AHREFS CONNECTION: ✅ MCP Active / ❌ Fallback (Moz/CC)

[SECTION 1: SITE OVERVIEW]
[SECTION 2: ORGANIC KEYWORDS & RANKINGS]
[SECTION 3: BACKLINK PROFILE]
[SECTION 4: COMPETITOR ANALYSIS]
[SECTION 5: SITE AUDIT ISSUES]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMBINED INTELLIGENCE (Ahrefs + GSC + GA4):
[When ultra-google-data-hub data is also available]

AHREFS vs GSC TRAFFIC COMPARISON:
  Ahrefs estimate: [X,XXX]/mo
  GSC clicks:      [X,XXX]/mo (actual measured)
  Ratio: [X.X]  [Normal (0.8–1.5) / High discrepancy]

RANKING OPPORTUNITIES FROM BOTH SOURCES:
  GSC quick wins (pos 5–20) + Ahrefs KD confirmed:
  [keyword] | GSC Pos: [X] | Ahrefs KD: [XX] | Vol: [X,XXX]
  Recommendation: [specific action]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

TOP 10 PRIORITY ACTIONS:
  1. [action] — [Ahrefs evidence] — [expected impact]
  2. ...
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## API Usage Management

Ahrefs API consumes "rows" from your plan. Monitor usage:
- Check current usage: Ahrefs → Account → API
- Optimize by using `limit` parameters
- Cache results where possible (don't re-pull unchanged data)
- Use `mode: "domain"` vs `mode: "prefix"` vs `mode: "url"` appropriately

**Estimated row costs per query:**
| Query | Approx. Rows |
|-------|-------------|
| Site overview | 1 |
| Organic keywords (100 limit) | 100 |
| Backlinks (100 limit) | 100 |
| Referring domains (100 limit) | 100 |
| Content gap analysis | 300–500 |
| Keyword ideas (100 limit) | 100 |

---

## Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| MCP not available | Ahrefs MCP not configured | Add to `.mcp.json` with valid Bearer token |
| 401 Unauthorized | Invalid or expired API token | Generate new token at Ahrefs → Account → API |
| 429 Rate limit | Too many requests | Add delay between calls; reduce batch size |
| 403 Insufficient plan | Feature not on your plan | Upgrade Ahrefs plan or use fallback (Moz) |
| 0 organic keywords | New domain or indexing issue | Check GSC for indexation; site may be too new |
| DR = 0 | Very new domain | Normal for domains < 3 months old |

## Integration with Other Ultra Skills

Feed Ahrefs data directly into:
- `ultra-backlinks-authority` — Ahrefs DR replaces Moz DA (higher confidence: 1.0)
- `ultra-keyword-strategy` — Ahrefs KD + volume for realistic difficulty scoring
- `ultra-competitive-intel` — Content gap + competing domains from Ahrefs
- `ultra-seo-full-audit` — Enriches backlink and keyword sections with live Ahrefs data
- `ultra-google-data-hub` — Cross-reference Ahrefs estimates with GSC actual data
- `ultra-content-eeat` — Identify top-performing content pages by Ahrefs traffic estimate

---
name: ultra-backlinks-authority
description: >
  The ultimate backlink profile + domain authority skill combining seo-backlinks + audit-domain (CITE 40-item).
  Analyzes referring domains, anchor text distribution, toxic links, competitor gap, link velocity,
  and CITE domain authority score (Citation, Identity, Trust, Eminence) with veto checks.
  Works with free APIs (Moz, Bing Webmaster, Common Crawl) and DataForSEO premium.
  Use when user says "backlinks", "link profile", "domain authority", "referring domains",
  "anchor text", "toxic links", "link gap", "disavow", or "domain rating".
user-invokable: true
argument-hint: "[url] [competitors]"
license: MIT
metadata:
  version: "1.0.0"
  category: seo
  sources: claude-seo-main seo-backlinks v1.9.0 + seo-geo-claude-skills audit-domain + CITE framework
---

# Ultra Backlinks + Domain Authority Audit (2026)

## Data Source Detection

Before analysis, detect available sources:
1. **DataForSEO MCP** (premium): Check if `dataforseo_backlinks_summary` is available
2. **Moz API** (free signup): `python scripts/backlinks_auth.py --check moz --json`
3. **Bing Webmaster** (free signup): `python scripts/backlinks_auth.py --check bing --json`
4. **Common Crawl** (always available): Domain-level PageRank and in-degree
5. **Verification Crawler** (always available): Checks if known backlinks still exist

**Data sufficiency gate:**
- 4+ of 7 factors have data → produce numeric 0–100 score
- Fewer than 4 factors → report `INSUFFICIENT DATA (X/7 factors scored)`, show available individual scores
- Common Crawl only → cap maximum score at 70/100

---

## Part 1: Backlink Profile Analysis

### Section 1: Profile Overview (20%)

**Metrics to assess:**

| Metric | Good | Warning | Critical |
|--------|------|---------|----------|
| Referring domains | >100 | 20–100 | <20 |
| Follow ratio | >60% | 40–60% | <40% |
| Domain diversity | No single domain >5% | 1 domain >10% | 1 domain >25% |
| Trend | Growing or stable | Slow decline | Rapid decline (>20%/quarter) |

**Data sources (preference order):**
- DataForSEO: `dataforseo_backlinks_summary` → total backlinks, referring domains, domain rank, follow ratio, trend
- Moz API: `python scripts/moz_api.py metrics <url> --json` → DA, PA, Spam Score, linking root domains
- Common Crawl: `python scripts/commoncrawl_graph.py <domain> --json` → in-degree, PageRank, harmonic centrality

### Section 2: Anchor Text Distribution (15%)

**Healthy distribution benchmarks:**

| Anchor Type | Target Range | Over-Optimization Risk |
|-------------|-------------|------------------------|
| Branded (company/domain name) | 30–50% | <15% |
| URL/naked link | 15–25% | N/A |
| Generic ("click here", "learn more") | 10–20% | N/A |
| Exact-match keyword | 3–10% | **>15% = Google Penguin risk** |
| Partial-match keyword | 5–15% | >25% = risk |
| Long-tail / natural phrase | 5–15% | N/A |

Flag: Exact-match anchors exceeding 15% = Google Penguin over-optimization signal.

### Section 3: Referring Domain Quality (20%)

**Quality signals:**
- TLD distribution: `.edu`, `.gov`, `.org` = high authority. Excessive `.xyz`, `.info` = low quality
- Country distribution: 80%+ from irrelevant countries = potential PBN signal
- Domain rank distribution: healthy profiles have links from all authority tiers (not just low-DA)
- Follow/nofollow ratio per domain: sites that only nofollow = limited SEO value

### Section 4: Toxic Link Detection (20%)

**High-risk indicators (flag immediately):**
- Links from known PBN (Private Blog Network) domains
- 100% exact-match anchor text from a single domain
- Links from penalized or deindexed domains
- Mass directory submissions (50+ directory links from same type)
- Link farms (sites with 10,000+ outbound links per page)
- Paid link patterns (footer/sidebar links across all pages of a domain)

**Medium-risk indicators (review manually):**
- Links from completely unrelated niches
- Reciprocal link patterns (A links to B, B links to A)
- Links from thin content pages (<100 words)
- Excessive links from one domain (>50 backlinks from same domain)

**Moz Spam Score thresholds:** >11% = high risk, >30% = disavow candidate

### Section 5: Top Pages by Backlinks (informational)

Identify:
- Pages that attract the most links (link magnets — replicate the formula)
- Pages with high-authority links
- Pages with zero backlinks (internal linking opportunities)
- 404 pages that have backlinks (redirect to reclaim link equity)

### Section 6: Competitor Gap Analysis (bonus)

**DataForSEO (preferred):** Compare referring domains between your domain and competitors.
**Bing Webmaster (free):** Built-in competitor comparison via `python scripts/bing_webmaster.py compare <url1> <url2>`

Output:
- Domains linking to competitor but NOT to you = top link building opportunities
- Domains linking to both = relationships to maintain
- Domains linking only to you = competitive advantage

### Section 7: Link Velocity (10%)

**Healthy patterns:**
- Consistent, gradual link acquisition over time
- Spikes tied to PR, content campaigns, or product launches (explainable)
- No sudden drops (site penalty or content removal signal)

**Red flags:**
- Unnatural spike in new links without a campaign = potential negative SEO attack
- Sustained decline >3 months = content not attracting new links
- Zero new links over 60+ days = link building gap

---

## Part 2: CITE Domain Authority Score (40 items)

CITE = Citation, Identity, Trust, Eminence — a 40-item domain authority scoring framework.

### Step 1: Identify Domain Type

Determine domain type for accurate dimension weighting:

| Domain Type | C Weight | I Weight | T Weight | E Weight |
|-------------|----------|----------|----------|----------|
| Default | 35% | 20% | 25% | 20% |
| Content Publisher | 40% | 15% | 20% | 25% |
| Product & Service | 25% | 30% | 25% | 20% |
| E-commerce | 20% | 20% | 35% | 25% |
| Community & UGC | 35% | 10% | 25% | 30% |
| Tool & Utility | 25% | 30% | 25% | 20% |
| Authority & Institutional | 45% | 20% | 20% | 15% |

### Step 2: Veto Check (Any failure caps score at 39/100)

- **T03**: Site has no HTTPS / security indicators
- **T05**: No privacy policy or terms of service
- **T09**: Clear deceptive or manipulative content patterns detected

### Step 3: CITE Dimension Scoring

**C — Citation (40 items contributing to C score):**
- Backlink quality and diversity
- Domain references from authoritative sources
- Brand mentions across web (not just links)
- Academic or governmental citations
- Press/media coverage
- Social media mentions and shares

**I — Identity (40 items contributing to I score):**
- Clear organizational identity (About page, team, credentials)
- Author profiles with verifiable credentials
- Physical address and contact information
- Legal entity documentation
- Social media profile completeness and consistency
- Wikipedia/Wikidata entity presence

**T — Trust (40 items contributing to T score):**
- HTTPS and security headers
- Privacy policy and terms
- Transparent ownership and editorial standards
- Verifiable contact information
- Customer reviews and testimonials
- Third-party verification and accreditations
- No deceptive design patterns
- Consistent NAP across web

**E — Eminence (40 items contributing to E score):**
- Domain age and history
- Brand search volume trends
- Social media following and engagement
- Industry awards and recognition
- Speaker/conference appearances
- Product launches and newsworthy events
- Community participation (Reddit, forums, professional groups)
- "Best of" list inclusions

---

## Output Format

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ULTRA BACKLINKS + DOMAIN AUTHORITY: [domain]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

BACKLINK HEALTH SCORE: XX/100  [████████░░]
  (or: INSUFFICIENT DATA — X/7 factors scored)

CITE DOMAIN AUTHORITY: XX/100
  VETO STATUS: Pass / MANIPULATION ALERT

PROFILE OVERVIEW:
  Referring Domains:  [count] ([source])
  Total Backlinks:    [count] ([source])
  Follow Ratio:       [X%]
  Domain Authority:   [score] (Moz DA / DataForSEO DR)
  Spam Score:         [X%] ([Low/Medium/High risk])
  Trend:              [Growing / Stable / Declining]

BACKLINK SECTION SCORES:
  Profile Overview:          [██████░░░░] XX/100 [source]
  Anchor Distribution:       [██████░░░░] XX/100 [source]
  Referring Domain Quality:  [██████░░░░] XX/100 [source]
  Toxic Links:               [██████░░░░] XX/100 [source]
  Link Velocity:             [██████░░░░] XX/100 [DataForSEO only]

CITE DIMENSION SCORES:
  C — Citation:   [████████░░] XX/100  (weight: X%)
  I — Identity:   [████████░░] XX/100  (weight: X%)
  T — Trust:      [████████░░] XX/100  (weight: X%)
  E — Eminence:   [████████░░] XX/100  (weight: X%)

ANCHOR TEXT DISTRIBUTION:
  Branded:      X%  [Good/Warning]
  URL/Naked:    X%  [Good/Warning]
  Exact-match:  X%  [Good/Warning — >15% = Penguin risk]
  Generic:      X%  [Good/Warning]
  Other:        X%

COMPETITOR COMPARISON (if provided):
  [Side-by-side CITE scores and backlink metrics]

TOP 10 LINK BUILDING OPPORTUNITIES:
  [Domain | DA/DR | Gap Type | Priority]

CRITICAL ISSUES (disavow candidates):
HIGH PRIORITY (fix within 1 month):
MEDIUM PRIORITY (ongoing improvement):

TOP 5 CITE IMPROVEMENTS (by weighted impact):
  1. [ID] [Item] — [action] (potential: +X weighted pts)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Pre-Delivery Verification Checklist (MANDATORY)
- [ ] Schema claims: verify `@type` was actually parsed (check for `@graph` wrappers)
- [ ] "Link removed" findings: confirm page is not JS-rendered (mark as `unverifiable_js` if so)
- [ ] Reciprocal links: check if site A links to B and B links back to A
- [ ] Health score: 4+ factors scored? If not, report INSUFFICIENT DATA
- [ ] Every metric has a source label with confidence rating
- [ ] "Not found" distinguishes: "not crawled" vs "below threshold" vs "error"

## Error Handling

| Error | Resolution |
|-------|-----------|
| No sources configured | Run `python scripts/backlinks_auth.py --check` + suggest free Moz/Bing API setup |
| Moz rate limit | Wait 10 seconds (built into script), retry |
| Bing site not verified | Verify at bing.com/webmasters |
| CC download timeout | Use `--timeout 180` flag |
| No backlink data returned | Note: domain may be too new or very small (<10 backlinks) |
| Competitor not found | Verify domain spelling, try with and without www |

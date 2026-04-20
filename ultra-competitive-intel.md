---
name: ultra-competitive-intel
description: >
  The ultimate competitor analysis + gap identification skill combining seo-competitor-pages
  + seo-drift + competitor-analysis from seo-geo-claude-skills. Analyzes competitor content,
  keywords, backlinks, schema, GEO signals, and performance. Identifies content gaps,
  keyword opportunities, backlink targets, and AI visibility gaps vs competitors.
  Tracks drift from baseline when historical data exists.
  Use when user says "competitor analysis", "competitive research", "what are competitors doing",
  "keyword gap", "content gap", "competitor SEO", "how do I beat [competitor]", or "competitive audit".
user-invokable: true
argument-hint: "[your-domain] vs [competitor1] [competitor2]"
license: MIT
metadata:
  version: "1.0.0"
  category: seo
  sources: claude-seo-main seo-competitor-pages v1.9.0 + seo-drift v1.9.0 + seo-geo-claude-skills competitor-analysis
---

# Ultra Competitive Intelligence + Gap Analysis (2026)

## Step 1: Competitor Discovery (if not provided)

If the user provides their domain but not competitors, identify top competitors:
1. Search for primary target keywords on Google
2. Identify top 3–5 consistently ranking domains (exclude aggregators like Wikipedia, Reddit unless they are direct competitors)
3. Check similarity in business type, audience, and offer
4. Present to user for confirmation before proceeding

---

## Step 2: Competitive Data Collection

For each competitor, fetch and analyze:

### Content Analysis
- Homepage HTML (title, meta, H1, content structure, word count)
- Service/product pages (what they offer, how they position it)
- Blog/content hub (topics covered, posting frequency, content depth)
- About page (credibility signals, team, E-E-A-T)
- Schema markup (types used, richness, implementation quality)

### Technical Signals
- Page speed (PageSpeed Insights score if available)
- Mobile optimization
- HTTPS and security headers
- robots.txt (what they're blocking/allowing, AI crawler rules)
- Sitemap structure (content architecture visible)

### GEO/AI Signals
- AI crawler access (GPTBot, PerplexityBot, ClaudeBot in robots.txt)
- llms.txt presence
- Wikipedia/entity presence
- Brand mention signals

---

## Step 3: Side-by-Side Comparison Matrix

### SEO Metrics Comparison

| Metric | Your Site | Competitor 1 | Competitor 2 | Competitor 3 |
|--------|-----------|-------------|-------------|-------------|
| Overall SEO Score | XX/100 | XX/100 | XX/100 | XX/100 |
| Technical Score | XX/100 | XX/100 | XX/100 | XX/100 |
| Content Score | XX/100 | XX/100 | XX/100 | XX/100 |
| Schema Quality | XX/100 | XX/100 | XX/100 | XX/100 |
| GEO Readiness | XX/100 | XX/100 | XX/100 | XX/100 |
| CITE Authority | XX/100 | XX/100 | XX/100 | XX/100 |
| CWV Status | Pass/Fail | Pass/Fail | Pass/Fail | Pass/Fail |

### Content Depth Comparison

| Content Area | Your Site | Competitor 1 | Competitor 2 | Gap? |
|-------------|-----------|-------------|-------------|------|
| Word count (avg page) | | | | |
| Blog post frequency | | | | |
| Case studies/proof | | | | |
| FAQ content | | | | |
| Video content | | | | |
| Original data/research | | | | |

---

## Step 4: Keyword Gap Analysis

### Categories of Keyword Gaps

**Category 1 — Easy Wins (Highest Priority)**
Criteria: Competitor ranks positions 6–20, you don't rank top 50
Action: Create or optimize a page targeting this keyword

**Category 2 — Content Gaps (High Priority)**
Criteria: Competitor has a dedicated page/article you don't have
Action: Create new content targeting this topic

**Category 3 — Keyword Gaps (Medium Priority)**
Criteria: Competitor ranks for keywords in your topic area that you haven't targeted
Action: Add to keyword strategy and content calendar

**Category 4 — Authority Gaps (Long-term)**
Criteria: Competitor ranks top 5 with significantly higher domain authority
Action: Long-term link building + content quality improvement

### Keyword Gap Table
| Keyword | Volume | Difficulty | Competitor Position | Your Position | Gap Type | Priority |
|---------|--------|-----------|--------------------|-----------|---------  |---------|
| [keyword] | [vol] | [diff] | [pos] | [not ranking] | Content Gap | High |

---

## Step 5: Content Gap Analysis

### What to Look For

**Missing page types:**
- Service/product pages your competitors have that you don't
- Location pages for cities competitors target
- Resource pages (calculators, tools, templates)
- Comparison pages ("[Competitor] vs [Your Brand]")
- Use case / industry-specific pages
- FAQ pages or help centers

**Missing content angles:**
- Topics competitors rank for that you haven't covered
- Subtopics within your covered topics that are shallow vs competitor's depth
- Content formats competitors use (video, infographic, interactive) that you lack
- Original research or data reports competitors publish

**Missing E-E-A-T signals:**
- Case studies / client results (if competitors have them, you must match)
- Author bios with credentials
- Industry certifications displayed
- Press/media mentions

### Content Gap Opportunity Table
| Missing Content | Competitor With It | Traffic Potential | Effort | Priority |
|----------------|-------------------|------------------|--------|---------|
| [content type/topic] | [competitor] | [high/medium/low] | [h/m/l] | [rank] |

---

## Step 6: Backlink Gap Analysis

### Domains Linking to Competitors But Not You
These are your highest-value link building targets:

| Domain | DA/DR | Competitor It Links To | Link Type | Outreach Strategy |
|--------|-------|----------------------|-----------|------------------|
| [domain] | [score] | [competitor] | [editorial/resource/etc] | [strategy] |

### Link Building Tactics Competitors Use
- Guest posting patterns (identify from anchor text diversity)
- Resource page placements
- "Best of" list inclusions (critical for AI visibility)
- PR/press mention strategy
- Industry association links
- Community contributions (Reddit, forums)

---

## Step 7: GEO/AI Visibility Gap Analysis

### AI Search Presence Comparison

| Platform | Your Status | Competitor 1 | Gap |
|----------|------------|-------------|-----|
| Google AI Overviews citations | | | |
| ChatGPT citations | | | |
| Perplexity citations | | | |
| Wikipedia entity presence | | | |
| Reddit brand mentions | | | |
| YouTube brand mentions | | | |
| Bing Places optimization | | | |
| llms.txt | | | |

### AI Visibility Gaps to Close
Identify specific actions based on where competitors outrank you in AI search.

---

## Step 8: Schema & Technical Gaps

### Schema Comparison
| Schema Type | Your Site | Competitor 1 | Competitor 2 | Gap |
|-------------|-----------|-------------|-------------|-----|
| Organization | ✅/❌ | ✅/❌ | ✅/❌ | |
| LocalBusiness | ✅/❌ | ✅/❌ | ✅/❌ | |
| Product/Service | ✅/❌ | ✅/❌ | ✅/❌ | |
| Article/BlogPosting | ✅/❌ | ✅/❌ | ✅/❌ | |
| BreadcrumbList | ✅/❌ | ✅/❌ | ✅/❌ | |
| AggregateRating | ✅/❌ | ✅/❌ | ✅/❌ | |
| FAQPage (if eligible) | ✅/❌ | ✅/❌ | ✅/❌ | |

### Technical Gaps
| Technical Factor | Your Site | Best Competitor | Gap |
|-----------------|-----------|----------------|-----|
| CWV (all 3 pass) | | | |
| HTTPS + security headers | | | |
| Mobile optimization | | | |
| Page speed (mobile) | | | |
| IndexNow | | | |
| AI crawler access | | | |

---

## Step 9: Drift Analysis (when baseline exists)

If `python scripts/drift_history.py <url>` returns a stored baseline for your domain:

Compare current state vs baseline across:
- Rankings for tracked keywords (positions gained/lost)
- Page count (new pages added, pages removed/404d)
- Schema changes (new types added, types removed)
- Technical health score changes
- Backlink velocity changes
- Content score changes

### Drift Report
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DRIFT ANALYSIS: [domain] vs Baseline [date]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Technical Score: [baseline] → [current] ([+/- change])
Content Score:   [baseline] → [current] ([+/- change])
Schema Coverage: [baseline] → [current]
Keyword Rankings: [X improved] | [X declined] | [X new]
Backlinks:        [+X new] | [-X lost]

⚠️ REGRESSION ALERTS:
[Any metric that declined significantly]

✅ IMPROVEMENTS:
[Any metric that improved significantly]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Final Output Format

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ULTRA COMPETITIVE INTELLIGENCE: [your-domain]
vs [competitor1] [competitor2] [competitor3]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

COMPETITIVE POSITION SUMMARY:
  Your Rank Among Competitors: [#X of Y analyzed]
  Biggest Competitive Advantage: [your strength]
  Most Critical Gap: [what to fix first]

[SIDE-BY-SIDE COMPARISON MATRIX]

KEYWORD GAPS: [X total — X easy wins, X content gaps, X keyword gaps]
CONTENT GAPS: [X missing page types / angles]
BACKLINK GAPS: [X link-building opportunities identified]
GEO/AI GAPS: [X platforms where competitors outrank you]
SCHEMA GAPS: [X schema types to implement]

PRIORITIZED ACTION PLAN:
┌─────────────────────────────────────────────┐
│ IMMEDIATE (this week)                        │
├─────────────────────────────────────────────┤
│ 1. [action] — closes [gap] vs [competitor]  │
│ 2. [action] — closes [gap] vs [competitor]  │
├─────────────────────────────────────────────┤
│ SHORT-TERM (this month)                     │
├─────────────────────────────────────────────┤
│ 1. [action] — targets [keyword/content gap] │
│ 2. [action] — link building [X domains]     │
├─────────────────────────────────────────────┤
│ LONG-TERM (next quarter)                    │
├─────────────────────────────────────────────┤
│ 1. [action] — authority building            │
│ 2. [action] — GEO/AI visibility             │
└─────────────────────────────────────────────┘
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## DataForSEO Integration (Optional)
- `dataforseo_backlinks_referring_domains` — referring domains for gap analysis
- `dataforseo_labs_competitors_domain` — automated competitor discovery
- `dataforseo_labs_keyword_gap` — keyword gap at scale
- `domain_analytics_technologies` — competitor tech stack analysis

## Error Handling

| Scenario | Action |
|----------|--------|
| Competitor URL unreachable | Note it, skip to accessible competitors |
| No competitors provided | Identify from SERP for primary keywords, confirm with user |
| Very new site vs established | Adjust expectations, focus on low-competition gaps |
| Competitors in different geographies | Note geographic targeting differences |
| Niche industry | Expand search to find best available comparisons |

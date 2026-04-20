---
name: ultra-seo-full-audit
description: >
  The ultimate full-website SEO audit combining all three skill sets (claude-seo, seo-geo-claude-skills, SEO-GEO-AEO).
  Crawls up to 500 pages, detects business type, runs 12 specialist sub-audits, scores 200+ signals across SEO/GEO/AEO,
  generates a CITE domain authority score, CORE-EEAT content score, and delivers an enterprise PDF report.
  Use when user says "audit my site", "full SEO check", "analyze my website", "website health", or provides any URL.
user-invokable: true
argument-hint: "[url] [quick|full]"
license: MIT
metadata:
  version: "1.0.0"
  category: seo
  sources: claude-seo-main v1.9.0 + seo-geo-claude-skills-main + SEO-GEO-AEO-Skill
---

# Ultra Full-Website SEO / GEO / AEO Audit

## Step 0: Confirm Scope

Before fetching anything, confirm with the user:
> "Would you like a **Quick Audit** (top priority issues + scores, ~2 min) or a **Full Audit** (comprehensive 200+ signal analysis across all dimensions, ~10 min)?"

Skip this step only if the user's message already contains an explicit choice.

---

## Step 1: Site Discovery & Crawl

1. **Fetch homepage HTML** — extract navigation, footer, all internal links
2. **Fetch in parallel**: `{domain}/robots.txt`, `{domain}/sitemap.xml`, `{domain}/llms.txt`
3. **Detect business type** from signals:
   - Brick-and-mortar (physical address visible, Maps embed)
   - Service Area Business / SAB (no address, "serving [city]")
   - Hybrid (both address + service area)
   - E-commerce (cart, product pages, pricing)
   - Local service (home services, restaurant, healthcare, legal, automotive)
   - SaaS / Software
   - Content publisher / Blog
4. **Crawl key pages** (Full Audit: up to 500 pages; Quick Audit: homepage + 6 high-signal pages):
   - About / Team / Credentials
   - Services / Products / Solutions
   - Case Studies / Portfolio / Results
   - Blog / Resources (index + recent posts)
   - Contact / Location
   - FAQ / Help
   - Individual service, product, and location pages

### Crawl Configuration
```
Max pages:            500 (Full) / 7 (Quick)
Respect robots.txt:   Yes
Follow redirects:     Yes (max 3 hops)
Timeout per page:     30 seconds
Concurrent requests:  5
Delay per request:    1 second
Skip:                 Privacy Policy, ToS, login pages, thank-you pages, paginated archives >p2
```

---

## Step 2: Run All Sub-Audits in Parallel

Delegate to specialist skills (run inline if subagents unavailable):

### Always Run (8 Core Specialists)
| Specialist | Source Skill | Coverage |
|------------|-------------|----------|
| `ultra-technical-seo` | seo-technical + check-technical | Crawlability, indexability, HTTPS, CWV, JS rendering, IndexNow (9 categories) |
| `ultra-content-eeat` | seo-content + audit-page + CORE-EEAT | E-E-A-T, readability, thin content, AI content signals, 80-item CORE score |
| `ultra-schema` | seo-schema + generate-schema | Schema detection, validation, generation for all active types |
| `ultra-geo-aeo` | seo-geo + AEO skill + GEO-AEO-SEO skill | AI citation, llms.txt, AIO, ChatGPT, Perplexity, featured snippets, voice search |
| `ultra-onpage-meta` | seo-page + optimize-meta | Title tags, meta descriptions, H1-H6, OG tags, internal linking, image alt |
| `ultra-performance-cwv` | seo-performance + seo-visual | LCP, INP, CLS, TTFB, mobile screenshots, above-fold analysis |
| `ultra-backlinks-authority` | seo-backlinks + audit-domain | Backlink profile + CITE 40-item domain authority score |
| `ultra-competitive-intel` | seo-competitor-pages + seo-drift | Competitor gap analysis, drift from baseline |

### Conditional Specialists (spawn when triggered)
| Specialist | Trigger |
|------------|---------|
| `ultra-local-seo` | Local/brick-and-mortar/SAB/hybrid detected |
| `ultra-keyword-strategy` | Blog, pillar pages, or topic cluster signals detected |
| `ultra-content-writer` | Thin/missing content identified (generate replacement drafts) |
| `seo-maps` | Local business + DataForSEO MCP available |
| `seo-google` | Google API credentials configured |
| `seo-ecommerce` | E-commerce site detected |
| `seo-hreflang` | Multi-language/region signals detected |
| `seo-programmatic` | Large-scale programmatic page patterns detected |

---

## Step 3: Scoring System (200+ Signals)

### Overall SEO Health Score (0–100)

| Category | Weight | Source |
|----------|--------|--------|
| Technical SEO | 18% | ultra-technical-seo |
| Content Quality + E-E-A-T | 20% | ultra-content-eeat |
| On-Page SEO | 15% | ultra-onpage-meta |
| Schema / Structured Data | 8% | ultra-schema |
| Performance (CWV) | 10% | ultra-performance-cwv |
| AI Search / GEO | 12% | ultra-geo-aeo |
| Backlinks / Authority | 10% | ultra-backlinks-authority |
| Images | 4% | ultra-onpage-meta |
| Local SEO (if applicable) | +13% redistributed | ultra-local-seo |

### Supplementary Scores
- **CITE Domain Authority Score**: 0–100 (40-item framework: Citation, Identity, Trust, Eminence)
- **CORE-EEAT Content Score**: 0–100 (80-item: Contextual Clarity, Organization, Referenceability, Exclusivity + E-E-A-T)
- **GEO Readiness Score**: 0–100 (AI citation, llms.txt, crawlers, brand mentions)
- **AEO Score**: 0–100 (featured snippets, FAQ schema, voice search, question headings)

### Score Thresholds
| Range | Label | Action |
|-------|-------|--------|
| 85–100 | Excellent | Maintain + monitor |
| 70–84 | Good | Optimize specific areas |
| 55–69 | Fair | Systematic improvements needed |
| 40–54 | Poor | Major overhaul required |
| 0–39 | Critical | Immediate action — rankings at risk |

---

## Step 4: Report Structure

### In-Chat Summary (Brief)
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ULTRA SEO AUDIT: [domain] | [Quick/Full]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SEO Health Score:   XX/100   [████████░░]
CITE Authority:     XX/100
CORE-EEAT:          XX/100
GEO Readiness:      XX/100
AEO Score:          XX/100

Business Type:      [type]
Pages Crawled:      [count]

TOP 5 CRITICAL ISSUES:
1. [Issue] — [Impact]
2. ...

TOP 5 QUICK WINS:
1. [Win] — [Effort: Low]
2. ...
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Full Report Files
- `ULTRA-AUDIT-REPORT.md` — comprehensive findings (all sections)
- `ACTION-PLAN.md` — prioritized recommendations (Critical → High → Medium → Low → Quick Wins)
- `screenshots/` — desktop + mobile captures (if Playwright available)
- `ULTRA-AUDIT-[domain]-[date].pdf` — enterprise PDF report (white-cover, TOC, charts, metric cards)

### Report Sections
1. **Executive Summary** — health score, business type, top 5 issues, top 5 wins
2. **Technical SEO** — crawlability, indexability, security, URL structure, mobile, CWV, JS rendering, IndexNow
3. **Content Quality + E-E-A-T** — experience, expertise, authority, trust, readability, thin content, AI content markers
4. **On-Page SEO** — titles, meta descriptions, headings, internal links, image alt, OG/Twitter tags
5. **Schema & Structured Data** — detection, validation, generation recommendations, deprecated type alerts
6. **Performance (Core Web Vitals)** — LCP, INP, CLS, TTFB, resource optimization, third-party script impact
7. **AI Search / GEO** — AI Overview citability, ChatGPT/Perplexity readiness, llms.txt, brand mentions, AI crawlers
8. **AEO / Answer Engine** — featured snippet eligibility, FAQ schema, voice search, question headings
9. **Backlinks & Domain Authority** — CITE score (40 items), referring domains, anchor text, toxic links
10. **Local SEO** (if applicable) — GBP, NAP, citations, reviews, local schema, location pages
11. **Keyword & Content Strategy** (if blog/pillar detected) — topic clusters, gaps, opportunities
12. **Priority Recommendations Matrix** — Critical / High / Medium / Low / Quick Wins with effort + impact
13. **What's Working Well** — genuine strengths with specific evidence
14. **Competitor Comparison** (if competitors provided) — side-by-side score comparison
15. **Glossary** (Full Audit only) — SEO, GEO, AEO, CITE, CORE-EEAT explained

---

## Step 5: Priority Definitions

| Priority | Definition | Fix Timeline |
|----------|-----------|--------------|
| **Critical** | Blocks indexing, causes penalties, or directly suppresses rankings | Immediately |
| **High** | Significantly impacts rankings or AI visibility | Within 1 week |
| **Medium** | Clear optimization opportunity with measurable impact | Within 1 month |
| **Low** | Nice-to-have improvements | Backlog |
| **Quick Win** | Low effort, immediate positive impact | Same day |

---

## Step 6: Optional Integrations

### DataForSEO MCP (if available)
- Live SERP positions + rank tracking
- Backlink profile with spam scores
- Real Lighthouse on-page analysis
- Business listings audit
- AI visibility checks (ChatGPT scraper, LLM mentions)
- Keyword volume + difficulty data

### Google API (if credentials configured via `python scripts/google_auth.py --check`)
- CrUX Core Web Vitals (real field data, replaces lab estimates)
- GSC URL indexation status
- Search performance (clicks, impressions, CTR, position)
- GA4 organic traffic trends
- 25-week CWV historical trends

---

## Step 7: Error Handling

| Scenario | Action |
|----------|--------|
| URL unreachable | Report clearly, do not guess content, suggest verifying URL |
| robots.txt blocks crawl | Report blocked paths, analyze accessible pages, note limitation |
| Rate limiting (429) | Back off, reduce concurrency, report partial results |
| Timeout on large sites | Cap at timeout, report pages crawled, estimate total scope |
| Content behind paywall | Report inaccessibility, analyze visible portion only, note limitation |
| JS-rendered content only | Flag as unverifiable via static fetch, recommend Playwright or manual review |
| No schema found | Note absence, recommend types based on page content analysis |

---

## Step 8: Deliver & Invite Next Steps

After completing the audit, always offer:
> "Would you like me to:
> - Dive deeper into any specific area?
> - Run `ultra-content-writer` to create replacement content for thin pages?
> - Compare against a competitor URL?
> - Re-audit after you've made changes?
> - Generate the enterprise PDF report?"

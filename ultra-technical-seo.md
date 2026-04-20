---
name: ultra-technical-seo
description: >
  The ultimate technical SEO audit combining seo-technical (9 categories) + check-technical (6 areas) +
  technical signals from SEO-GEO-AEO skill. Covers crawlability, indexability, security, URL structure,
  mobile, Core Web Vitals, structured data, JavaScript rendering, IndexNow, AI crawler management,
  and December 2025 JS SEO guidance. Scores 0-100 with critical/high/medium/low findings.
  Use when user says "technical SEO", "crawl issues", "site speed", "Core Web Vitals", "robots.txt",
  "indexing problems", "HTTPS", "mobile SEO", or "technical audit".
user-invokable: true
argument-hint: "[url]"
license: MIT
metadata:
  version: "1.0.0"
  category: seo
  sources: claude-seo-main seo-technical v1.9.0 + seo-geo-claude-skills check-technical + SEO-GEO-AEO
---

# Ultra Technical SEO Audit (2026)

## Audit Categories (10 Total)

---

### 1. Crawlability (15%)

**Check:**
- `robots.txt` — exists at root, valid syntax, not blocking critical resources (CSS, JS, images)
- XML sitemap — exists, referenced in robots.txt, valid XML, all URLs return 200, no noindex pages included
- Noindex tags — intentional vs accidental noindex on key pages
- Crawl depth — important pages reachable within 3 clicks of homepage
- Crawl budget — efficiency for large sites (>10k pages): pagination, infinite scroll, faceted navigation
- JavaScript rendering — is critical content visible in raw HTML or requires JS execution?

**AI Crawler Management (2025–2026 Critical):**

Known AI crawlers and their robots.txt tokens:

| Crawler | Company | Token | Purpose |
|---------|---------|-------|---------|
| GPTBot | OpenAI | `GPTBot` | ChatGPT model training |
| OAI-SearchBot | OpenAI | `OAI-SearchBot` | OpenAI search features |
| ChatGPT-User | OpenAI | `ChatGPT-User` | Real-time browsing |
| ClaudeBot | Anthropic | `ClaudeBot` | Claude web features |
| PerplexityBot | Perplexity | `PerplexityBot` | Perplexity AI search |
| Google-Extended | Google | `Google-Extended` | Gemini training ONLY |
| Bytespider | ByteDance | `Bytespider` | TikTok/Douyin AI |
| CCBot | Common Crawl | `CCBot` | Open training dataset |
| cohere-ai | Cohere | `cohere-ai` | Cohere model training |

**Key distinctions:**
- Blocking `Google-Extended` stops Gemini training but does NOT affect Googlebot/AI Overviews
- Blocking `GPTBot` stops training but NOT `ChatGPT-User` browsing citations
- ~3-5% of websites now have AI-specific robots.txt rules (2026 baseline)

**Recommendation strategy:**
```
# Recommended: Allow AI search bots, optionally block training crawlers
User-agent: GPTBot
Disallow: /  # Optional: blocks training, NOT ChatGPT search citations

User-agent: Google-Extended
Disallow: /  # Optional: blocks Gemini training only

User-agent: PerplexityBot
Allow: /  # Keep: drives AI search visibility

User-agent: ClaudeBot
Allow: /  # Keep: Claude web features

# Never block:
User-agent: Googlebot
Allow: /
```

**Scoring:** Full (sitemap + robots.txt + accessible pages + smart AI rules) → Partial → Low

---

### 2. Indexability (12%)

**Check:**
- Canonical tags — self-referencing, no conflicts with noindex, consistent in raw HTML vs JS-injected
- Duplicate content — www vs non-www, HTTP vs HTTPS, trailing slash inconsistency, parameter URLs
- Thin content — pages below word count minimums per page type
- Pagination — rel=next/prev or load-more pattern correctly implemented
- Hreflang — correct implementation for multi-language/multi-region sites
- Index bloat — low-value pages consuming crawl budget (tag archives, search result pages, utility pages)
- Noindex directives — verify intentional vs accidental (especially after migrations)

**Scoring:** Full (no duplicates, clean canonicals, no bloat) → Partial → Low

---

### 3. Security & HTTPS (12%)

**Check:**
- HTTPS enforced — valid SSL certificate, no expired/self-signed certs
- HTTP → HTTPS redirect — permanent 301 redirect in place
- Mixed content — no HTTP assets on HTTPS pages (images, scripts, iframes)
- HSTS header — `Strict-Transport-Security` present with `max-age` ≥ 31536000
- Security headers:

| Header | Recommended Value | Priority |
|--------|------------------|----------|
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` | Critical |
| `Content-Security-Policy` | Site-specific CSP | High |
| `X-Frame-Options` | `SAMEORIGIN` | High |
| `X-Content-Type-Options` | `nosniff` | High |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Medium |
| `Permissions-Policy` | Restrict unneeded APIs | Low |

- HSTS preload list — check inclusion at hstspreload.org for high-security sites

**Scoring:** Full (HTTPS + HSTS + all security headers) → Partial → Low (no HTTPS = Critical)

---

### 4. URL Structure (8%)

**Check:**
- Clean URLs — descriptive, hyphenated, lowercase, no unnecessary parameters for content pages
- Logical hierarchy — folder structure reflects site architecture and topical relevance
- Redirect health — no chains (max 1 hop), 301 for permanent moves, no redirect loops
- URL length — flag URLs > 100 characters
- Trailing slash — consistent usage across site (pick one, enforce via 301)
- No dynamic parameters exposed — session IDs, tracking params causing duplicate content

**Scoring:** Full (clean, consistent, no chains, short) → Partial → Low

---

### 5. Mobile Optimization (10%)

**Check:**
- Responsive design — viewport `<meta name="viewport" content="width=device-width, initial-scale=1">` present
- Touch targets — minimum 48×48px with 8px spacing (Google's tap target requirement)
- Font size — minimum 16px base font (prevents zoom trigger on iOS)
- No horizontal scroll — content fits viewport width on all devices
- **Mobile-First Indexing (100% complete as of July 5, 2024)** — Google crawls ALL sites exclusively with mobile Googlebot. Mobile version is the indexed version.
- Mobile content parity — ensure same content, schema, and links on mobile vs desktop
- AMP — flag if present, verify correct implementation, note AMP is no longer required for Top Stories

**Scoring:** Full (responsive, touch targets, content parity, no horizontal scroll) → Partial → Low

---

### 6. Core Web Vitals (15%)

**Metrics (current as of 2026):**

| Metric | Good | Needs Improvement | Poor |
|--------|------|------------------|------|
| **LCP** (Largest Contentful Paint) | < 2.5s | 2.5–4.0s | > 4.0s |
| **INP** (Interaction to Next Paint) | < 200ms | 200–500ms | > 500ms |
| **CLS** (Cumulative Layout Shift) | < 0.1 | 0.1–0.25 | > 0.25 |
| **TTFB** (Time to First Byte) | < 800ms | 800ms–1.8s | > 1.8s |

> **IMPORTANT:** INP replaced FID on March 12, 2024. FID was fully removed from all Chrome tools (CrUX API, PageSpeed Insights, Lighthouse) on September 9, 2024. Never reference FID.

**Evaluation method:** 75th percentile of real user data (CrUX). Use PageSpeed Insights or CrUX API if available.

**Common LCP issues:**
- Large hero images not preloaded
- Render-blocking resources
- Slow server response (TTFB > 800ms)
- Client-side rendering delays

**Common INP issues:**
- Heavy JavaScript event handlers
- Long tasks blocking main thread
- Third-party script interference

**Common CLS issues:**
- Images without explicit width/height
- Late-loading ads or embeds
- Web fonts causing layout shifts (use `font-display: swap`)

**Scoring:** Good on all 3 metrics → 1-2 in "Needs Improvement" → Any "Poor"

---

### 7. JavaScript Rendering (10%)

**Check:**
- Critical content visible in raw HTML vs requires JS execution
- Framework detection (React, Vue, Angular, Next.js, Nuxt) — flag CSR vs SSR vs SSG
- Googlebot rendering lag — JS content may take days to weeks to be indexed vs HTML content (instant)

**December 2025 Google JS SEO Guidance (Critical Updates):**

1. **Canonical conflicts**: If raw HTML canonical ≠ JS-injected canonical → Google may use EITHER. Ensure they match.
2. **noindex via JavaScript**: If raw HTML has `noindex` but JS removes it → Google MAY still honor the raw HTML noindex.
3. **Non-200 status + JS**: Google does NOT render JavaScript on non-200 pages. JS meta tags on error pages = invisible.
4. **Structured data in JS**: Product/Offer schema injected via JS faces delayed processing. Serve in server-rendered HTML.

**Best practice rule:** All critical SEO elements (canonical, meta robots, structured data, title, meta description, OG tags) MUST be present in the initial server-rendered HTML response — not injected by JavaScript.

**Scoring:** Full SSR with all SEO elements in raw HTML → Mixed SSR/CSR → Full CSR (Critical)

---

### 8. IndexNow Protocol (5%)

**Check:**
- IndexNow supported — `/indexnow` endpoint or `indexnow.txt` key file exists
- Verification key present at `{domain}/{key}.txt`
- Supported by: Bing, Yandex, Naver (NOT Google — Google uses its own crawl system)
- Implementation — API calls on content publish/update to notify search engines instantly

**Recommendation:** Implement IndexNow for faster indexing on Bing/Copilot ecosystem (powers ChatGPT local + web results).

---

### 9. Infrastructure & Hosting (8%)

**Check:**
- Server response time (TTFB) — target < 800ms
- CDN usage — static assets served from CDN
- HTTP/2 or HTTP/3 — enabled for multiplexed requests
- Gzip / Brotli compression — text assets compressed
- Browser caching — appropriate cache headers for static assets
- Server-Side Rendering (SSR) vs Client-Side Rendering (CSR) — critical for indexability
- Uptime/reliability — no 5xx server errors on crawled pages

---

### 10. Accessibility & Core Standards (5%)

**Check:**
- Images have alt text (accessibility + SEO)
- Links have descriptive anchor text (not "click here")
- Language attribute — `<html lang="en">` set correctly
- Charset declaration — `<meta charset="UTF-8">`
- Favicon — present (trust signal)
- 404 page — custom 404 that returns actual 404 status (not soft 404)
- Structured error pages — 404 and 500 pages are user-friendly

---

## Output Format

### Technical SEO Score: XX/100

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ULTRA TECHNICAL SEO AUDIT: [domain]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

OVERALL TECHNICAL SCORE: XX/100  [████████░░]

CATEGORY BREAKDOWN:
Crawlability          [████████░░] XX/100 [pass/warn/fail]
Indexability          [████████░░] XX/100 [pass/warn/fail]
Security / HTTPS      [████████░░] XX/100 [pass/warn/fail]
URL Structure         [████████░░] XX/100 [pass/warn/fail]
Mobile Optimization   [████████░░] XX/100 [pass/warn/fail]
Core Web Vitals       [████████░░] XX/100 [pass/warn/fail]
JavaScript Rendering  [████████░░] XX/100 [pass/warn/fail]
IndexNow Protocol     [████████░░] XX/100 [pass/warn/fail]
Infrastructure        [████████░░] XX/100 [pass/warn/fail]
Accessibility/Core    [████████░░] XX/100 [pass/warn/fail]

CORE WEB VITALS:
  LCP:  X.Xs  [Good/Needs Improvement/Poor]
  INP:  XXXms [Good/Needs Improvement/Poor]
  CLS:  X.XX  [Good/Needs Improvement/Poor]
  TTFB: X.Xs  [Good/Needs Improvement/Poor]

AI CRAWLER STATUS:
  Googlebot:      [Allowed]
  GPTBot:         [Allowed/Blocked]
  PerplexityBot:  [Allowed/Blocked]
  ClaudeBot:      [Allowed/Blocked]
  Google-Extended:[Allowed/Blocked]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

CRITICAL ISSUES (fix immediately):
HIGH PRIORITY (fix within 1 week):
MEDIUM PRIORITY (fix within 1 month):
LOW PRIORITY (backlog):
QUICK WINS:
```

## Optional Integrations

**DataForSEO MCP (if available):**
- `on_page_instant_pages` — real page analysis (status codes, timing, broken links, on-page checks)
- `on_page_lighthouse` — Lighthouse audits (performance, accessibility, SEO scores)
- `domain_analytics_technologies` — technology stack detection

**Google API (if configured):**
- `python scripts/pagespeed_check.py <url> --json` — real PSI + CrUX field data
- `python scripts/crux_history.py <url> --json` — 25-week CWV trend data
- `python scripts/gsc_inspect.py <url> --json` — real indexation status per URL

## Error Handling

| Scenario | Action |
|----------|--------|
| URL unreachable | Report with status code, suggest DNS check and public accessibility verification |
| robots.txt not found | Note absence (recommend creating one), continue audit on remaining categories |
| HTTPS not configured | Flag as Critical, report if HTTP served without redirect or cert missing/expired |
| CWV data unavailable | Note CrUX data requires minimum traffic, suggest Lighthouse lab data as proxy |
| Non-200 responses | Report all non-200 pages with status codes and recommended actions |
| JS-only content | Flag as unverifiable via static fetch, note Googlebot rendering delay risk |

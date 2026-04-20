---
name: ultra-performance-cwv
description: >
  The ultimate Core Web Vitals + site performance skill combining seo-performance + seo-visual
  + performance signals from ultra-technical-seo. Measures LCP, INP, CLS, TTFB, analyzes
  resource optimization, third-party script impact, mobile performance, image optimization,
  and provides a prioritized fix list with effort estimates.
  Use when user says "Core Web Vitals", "site speed", "page speed", "LCP", "INP", "CLS",
  "performance audit", "slow website", "PageSpeed score", or "performance optimization".
user-invokable: true
argument-hint: "[url]"
license: MIT
metadata:
  version: "1.0.0"
  category: seo
  sources: claude-seo-main seo-performance v1.9.0 + seo-visual v1.9.0 + ultra-technical-seo CWV section
---

# Ultra Core Web Vitals + Performance Audit (2026)

## Current CWV Metrics (2026 Standards)

| Metric | Good | Needs Improvement | Poor | Measurement |
|--------|------|------------------|------|-------------|
| **LCP** (Largest Contentful Paint) | < 2.5s | 2.5–4.0s | > 4.0s | Loading |
| **INP** (Interaction to Next Paint) | < 200ms | 200–500ms | > 500ms | Interactivity |
| **CLS** (Cumulative Layout Shift) | < 0.1 | 0.1–0.25 | > 0.25 | Visual Stability |
| **TTFB** (Time to First Byte) | < 800ms | 800ms–1.8s | > 1.8s | Server Response |
| **FCP** (First Contentful Paint) | < 1.8s | 1.8–3.0s | > 3.0s | Secondary metric |
| **TBT** (Total Blocking Time) | < 200ms | 200–600ms | > 600ms | Lab proxy for INP |

> **CRITICAL:** INP replaced FID (First Input Delay) on March 12, 2024. FID was fully removed from all Chrome tools (CrUX API, PageSpeed Insights, Lighthouse) on September 9, 2024. Never reference FID in any context.

**Evaluation method:** 75th percentile of real user data (CrUX). Use PageSpeed Insights or CrUX API for field data. Use Lighthouse for lab estimates when field data is unavailable (low-traffic sites).

---

## Section 1: LCP Diagnosis (25%)

### What Counts as LCP Element
The LCP element is the largest visible image or text block in the viewport on initial page load.
Most common LCP elements:
- Hero images (most frequent cause of poor LCP)
- Large `<img>` elements
- CSS `background-image` via `url()`
- `<video>` poster images
- Large text blocks (H1 or hero text)

### LCP Root Cause Analysis

**Phase 1 — Time to First Byte (TTFB):**
- Fix server response time first. TTFB > 800ms = LCP will always be poor.
- Solutions: CDN, server-side caching, edge hosting, eliminate slow database queries

**Phase 2 — Resource Load Delay:**
- Hero image not preloaded: add `<link rel="preload" as="image" href="hero.webp">`
- LCP image discovered late (in CSS or JS): move to `<img>` in HTML
- Image blocked by render-blocking resources: eliminate or defer

**Phase 3 — Resource Load Time:**
- Image too large: compress to WebP/AVIF, resize to exact display dimensions
- No CDN: images served from origin instead of edge
- Large CLS before LCP: layout shifts delay LCP measurement

**Phase 4 — Element Render Delay:**
- JS blocking main thread before LCP paint
- CSS `@font-face` blocking rendering: add `font-display: swap`
- Third-party scripts blocking paint

### LCP Checklist
- [ ] LCP element identified (use PageSpeed Insights or Chrome DevTools)
- [ ] LCP image is in `<img>` tag (not CSS background)
- [ ] LCP image is preloaded: `<link rel="preload" as="image">`
- [ ] LCP image is in WebP or AVIF format
- [ ] LCP image has `loading="eager"` (NOT lazy-loaded!)
- [ ] LCP image `fetchpriority="high"` attribute set
- [ ] TTFB < 800ms
- [ ] No render-blocking resources above the fold

---

## Section 2: INP Diagnosis (25%)

### What INP Measures
INP measures the latency of ALL interactions on a page (clicks, taps, keyboard inputs) and reports the worst-case interaction. Target: < 200ms.

### INP Root Cause Analysis

**Long Tasks (>50ms on main thread):**
- JavaScript executing long synchronous tasks blocks user interactions
- Use Chrome DevTools Performance panel to identify long tasks
- Solutions: break up long tasks with `scheduler.yield()` or `setTimeout(0)`

**Third-Party Scripts:**
- Ad networks, chat widgets, analytics can add 50–200ms+ of blocking
- Audit with `third-party-summary` in Lighthouse
- Solutions: defer non-critical scripts, use Partytown for heavy third-parties

**Heavy Event Handlers:**
- Event listeners doing expensive work (DOM manipulation, calculations)
- Solutions: debounce, use web workers, move to CSS animations

**React/Framework Hydration:**
- SSR pages with large React bundles have high INP during hydration
- Solutions: streaming SSR, `React.lazy()`, code splitting, partial hydration

### INP Checklist
- [ ] No JavaScript long tasks > 50ms (check with Chrome DevTools)
- [ ] Third-party script impact < 100ms (Lighthouse third-party audit)
- [ ] Event handlers are debounced/throttled
- [ ] Main thread not blocked during user interaction
- [ ] `requestIdleCallback` or `scheduler.yield()` used for non-critical JS
- [ ] Bundle size < 170KB compressed (general guideline)

---

## Section 3: CLS Diagnosis (20%)

### Common CLS Causes

| Cause | Fix |
|-------|-----|
| Images without width/height | Add explicit `width` and `height` attributes to every `<img>` |
| Ads (Google AdSense, etc.) | Reserve space with `min-height` on ad containers |
| Web fonts (FOUT/FOIT) | Use `font-display: swap` + preload critical fonts |
| Dynamic content insertion | Use CSS `min-height` or skeleton loaders |
| Embeds (YouTube, Twitter) | Use aspect-ratio CSS wrapper |
| Animations | Use `transform` and `opacity` only (not `top`, `left`, `width`) |
| A/B testing scripts | Move tests server-side or use CSS-only variants |

### CLS Checklist
- [ ] All `<img>` tags have explicit `width` and `height` attributes
- [ ] Ad containers have reserved minimum height
- [ ] Web fonts use `font-display: swap`
- [ ] Critical fonts are preloaded
- [ ] No content inserted above existing content (push-down patterns)
- [ ] Embeds (video, social) use aspect-ratio CSS wrapper
- [ ] Animations only use `transform` and `opacity` properties

---

## Section 4: Resource Optimization (15%)

### Image Optimization
- [ ] All images served in WebP or AVIF format
- [ ] Images sized correctly for display dimensions (no oversized images)
- [ ] Responsive images: `srcset` and `sizes` attributes used
- [ ] Images lazy-loaded below the fold: `loading="lazy"`
- [ ] LCP image NOT lazy-loaded: `loading="eager"` + `fetchpriority="high"`
- [ ] Image compression: PageSpeed Insights score > 80

### JavaScript Optimization
- [ ] Total JS bundle < 300KB compressed
- [ ] Unused JavaScript removed (Lighthouse coverage report)
- [ ] Non-critical scripts deferred: `<script defer>` or `<script async>`
- [ ] Third-party scripts loaded only when needed
- [ ] No render-blocking `<script>` in `<head>` without defer/async

### CSS Optimization
- [ ] Critical CSS inlined in `<head>` for above-fold content
- [ ] Non-critical CSS deferred with `media="print"` trick or `rel="preload"`
- [ ] Unused CSS removed (Lighthouse coverage report)
- [ ] No render-blocking stylesheets above the fold

### Server/Infrastructure
- [ ] HTTP/2 or HTTP/3 enabled (multiplexed requests)
- [ ] Gzip or Brotli compression enabled for all text assets
- [ ] Browser caching headers set for static assets (Cache-Control)
- [ ] CDN serving static assets from edge locations
- [ ] TTFB < 800ms (measure from multiple geographic locations)
- [ ] Connection upgrade: `<link rel="preconnect">` for third-party origins

---

## Section 5: Third-Party Script Audit (10%)

**Identify all third-party scripts:**
- Analytics (Google Analytics 4, Matomo, Mixpanel)
- Tag managers (Google Tag Manager, Segment)
- Chat widgets (Intercom, Drift, Zendesk)
- Advertising (Google Ads, Facebook Pixel)
- A/B testing (Optimizely, VWO)
- Social embeds (Twitter widgets, Facebook SDK)
- Video embeds (YouTube, Vimeo)

**Impact thresholds:**
| Impact | Action |
|--------|--------|
| < 50ms per script | Acceptable |
| 50–150ms | Defer if possible |
| > 150ms | Audit necessity, use Partytown or eliminate |
| Blocking main thread | Critical — must defer or async |

**Checklist:**
- [ ] Lighthouse third-party summary reviewed
- [ ] GTM configured with pageview trigger (not load blocking)
- [ ] Chat widgets lazy-loaded after page interaction
- [ ] Facebook Pixel deferred to after page load
- [ ] YouTube embeds use lite-youtube-embed or facade pattern

---

## Section 6: Mobile Performance + Visual Audit (5%)

- [ ] Mobile LCP < 2.5s (mobile is often 20–40% slower than desktop)
- [ ] Touch targets ≥ 48×48px with 8px spacing
- [ ] No horizontal scroll on mobile
- [ ] Font size ≥ 16px (prevents iOS zoom trigger)
- [ ] Viewport configured correctly
- [ ] Above-fold content loads within 2.5s on 3G connection
- [ ] Critical above-fold images not lazy-loaded
- [ ] Screenshot captures (desktop + mobile) to verify visual loading

---

## Output Format

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ULTRA PERFORMANCE + CWV AUDIT: [domain]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

PERFORMANCE SCORE: XX/100  [████████░░]
DATA TYPE: [Field Data (CrUX) / Lab Data (Lighthouse) / Mixed]

CORE WEB VITALS:
  LCP:  [X.Xs]  [████████░░]  [Good/NI/Poor]  — LCP element: [type]
  INP:  [XXXms] [████████░░]  [Good/NI/Poor]  — Main cause: [cause]
  CLS:  [X.XX]  [████████░░]  [Good/NI/Poor]  — Main cause: [cause]
  TTFB: [X.Xs]  [████████░░]  [Good/NI/Poor]

ADDITIONAL METRICS:
  FCP:  [X.Xs]  [Good/NI/Poor]
  TBT:  [XXXms] [Good/NI/Poor]
  PS Score: [Desktop: XX | Mobile: XX]

RESOURCE BREAKDOWN:
  JS (total/unused):     [XX KB / XX KB unused]
  CSS (total/unused):    [XX KB / XX KB unused]
  Images (total):        [XX MB] — [X% in WebP/AVIF]
  Third-party impact:    [XX ms blocking]
  HTTP Protocol:         [HTTP/2 / HTTP/3 / HTTP/1.1]
  Compression:           [Brotli / Gzip / None]
  CDN:                   [Yes / No]

CRITICAL ISSUES (biggest CWV impact):
HIGH PRIORITY:
MEDIUM PRIORITY:
QUICK WINS (low effort, immediate gains):

ESTIMATED IMPACT:
  LCP fix potential:  -X.Xs (Good range achievable: Yes/No/With effort)
  INP fix potential:  -XXXms
  CLS fix potential:  -X.XX
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Data Source Integration

**Google API (best accuracy):**
- `python scripts/pagespeed_check.py <url> --json` — real PSI + CrUX field data
- `python scripts/crux_history.py <url> --json` — 25-week CWV historical trends
- PageSpeed Insights URL: pagespeed.web.dev

**DataForSEO MCP (if available):**
- `on_page_lighthouse` — full Lighthouse audit with all metrics

**Manual testing fallback:**
- Chrome DevTools → Performance tab → record page load
- Chrome DevTools → Lighthouse → run audit
- web.dev/measure (deprecated) → use PageSpeed Insights instead

## Error Handling

| Scenario | Action |
|----------|--------|
| CrUX data unavailable | Note that field data requires minimum traffic threshold; use Lighthouse lab data as proxy |
| URL unreachable | Report connection error, suggest verifying public accessibility |
| Score varies by test | Normal variance; use average of 3 runs, recommend field data for authoritative scores |
| JS site/SPA | Note that CWV can be significantly worse for CSR pages; recommend SSR |

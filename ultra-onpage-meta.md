---
name: ultra-onpage-meta
description: >
  The ultimate on-page SEO + meta tag optimization skill combining seo-page + optimize-meta command
  + on-page signals from SEO-GEO-AEO skill. Covers title tags, meta descriptions, H1-H6 hierarchy,
  Open Graph, Twitter Cards, canonical tags, image alt text, internal linking, URL optimization,
  and A/B test variants. Delivers copy-paste implementation code.
  Use when user says "on-page SEO", "title tag", "meta description", "optimize page", "heading structure",
  "internal links", "alt text", "Open Graph", "page optimization", or "meta tags".
user-invokable: true
argument-hint: "[url or page details] [target keyword]"
license: MIT
metadata:
  version: "1.0.0"
  category: seo
  sources: claude-seo-main seo-page v1.9.0 + seo-geo-claude-skills optimize-meta + SEO-GEO-AEO on-page
---

# Ultra On-Page SEO + Meta Tag Optimization (2026)

## Audit Scope (8 Categories)

---

### Category 1: Title Tag (20%)

**Optimal specs:**
- Length: 50–60 characters (Google truncates at ~580px width, ~60 chars)
- Primary keyword in first half of title (front-load)
- Compelling and click-worthy (not just keyword-stuffed)
- Unique across all site pages (no duplicates)
- Brand name at end: `[Keyword Focus] — [Brand Name]`
- Year for recurring topics: adds +3–8% CTR (for "best X" guides, annual content)

**Check for:**
- [ ] Title tag present and non-empty
- [ ] Length within 50–60 characters
- [ ] Primary keyword present, ideally in first 30 characters
- [ ] No keyword stuffing (max 2 keyword uses)
- [ ] Not duplicate of H1 (should be related but distinct)
- [ ] No all-caps, excessive punctuation, or click-bait patterns
- [ ] Brand name included for brand visibility (except homepages where brand IS the keyword)

**CTR-Boosting Patterns:**
| Pattern | Example | CTR Lift |
|---------|---------|----------|
| Number | "7 Ways to..." | +45% |
| Power word | "Complete Guide", "Ultimate", "Proven" | +15-25% |
| Year | "[Topic] Guide 2026" | +3-8% |
| Question | "How to [X] Without [Pain Point]?" | +12-18% |
| Brackets | "[Topic] [Template Included]" | +8-12% |

**Generate 3–5 title variants** (labeled Recommended, Test A, Test B...)

---

### Category 2: Meta Description (15%)

**Optimal specs:**
- Length: 145–165 characters (Google truncates at ~920px width)
- Include primary keyword naturally (bolded in SERP when it matches query)
- Include one clear call-to-action
- Unique value proposition — why click THIS result over others
- Conversational, benefit-focused language

**Check for:**
- [ ] Meta description present and non-empty
- [ ] Length 145–165 characters
- [ ] Primary keyword included naturally
- [ ] Clear CTA ("Learn how...", "Get your free...", "Discover...")
- [ ] Unique across all pages
- [ ] No truncation of key message at 160 chars

**Note:** Meta description is NOT a direct ranking factor but impacts CTR, which IS a ranking signal.

**Generate 2–3 meta description variants**

---

### Category 3: Heading Hierarchy (15%)

**Rules:**
- Exactly ONE H1 per page (the page's main topic declaration)
- H1 should contain primary keyword and be the first heading users see
- H1 should be distinct from (but related to) the title tag
- H2s = major sections (should include related keywords)
- H3s = subsections within H2 sections
- Never skip heading levels (H1 → H3 without H2 = error)
- Headings should be descriptive and scannable (not generic)
- Question-based headings boost featured snippet and PAA eligibility

**Check for:**
- [ ] Exactly one H1 present
- [ ] H1 contains primary keyword
- [ ] H1 is the first visible heading on page
- [ ] Logical H1 → H2 → H3 hierarchy (no skipped levels)
- [ ] H2s cover major subtopics (semantic keyword coverage)
- [ ] No keyword stuffing in headings
- [ ] At least one H2/H3 is question-formatted (AEO benefit)
- [ ] No headings used purely for styling (use CSS classes instead)

---

### Category 4: Content & Keyword Optimization (10%)

**Check for:**
- [ ] Primary keyword in first 100 words of content
- [ ] Natural keyword density: 1–3% (no stuffing)
- [ ] Semantic variations and LSI terms present
- [ ] No keyword cannibalization with other site pages
- [ ] Content answers the search intent completely
- [ ] Scannable structure: short paragraphs, bullets, numbered lists
- [ ] Key takeaway or summary (for long content)
- [ ] Target featured snippet format: direct 40–60 word answer below question heading

---

### Category 5: Image Optimization (10%)

**Check for:**
- [ ] All images have `alt` attributes (never empty for content images)
- [ ] Alt text is descriptive and includes relevant keywords naturally
- [ ] Alt text is not keyword-stuffed or identical across images
- [ ] Decorative images use `alt=""` (empty string, not missing)
- [ ] File names are descriptive: `seo-audit-checklist.jpg` not `IMG_001.jpg`
- [ ] Images are appropriately compressed (WebP format preferred)
- [ ] Images have explicit `width` and `height` attributes (prevents CLS)
- [ ] Hero/featured image is relevant to page topic
- [ ] Caption text used where it adds context

---

### Category 6: Internal Linking (10%)

**Check for:**
- [ ] 3–5 contextual internal links per 1,000 words
- [ ] Descriptive, keyword-relevant anchor text (not "click here" or "read more")
- [ ] Links to related content (supports topic cluster architecture)
- [ ] No orphan pages (this page linked from ≥2 other pages)
- [ ] No broken internal links (404 destinations)
- [ ] Key pages (service, product) linked from homepage and hub pages
- [ ] No excessive linking to same page repeatedly
- [ ] Internal links in body content (not just navigation)

---

### Category 7: Technical On-Page (10%)

**Check for:**
- [ ] Canonical tag present and self-referencing (or pointing to correct canonical)
- [ ] Canonical in raw HTML (not JS-injected) — December 2025 guidance
- [ ] No accidental `noindex` meta tag
- [ ] No conflicting robots directives (meta vs HTTP header)
- [ ] `robots` meta: `<meta name="robots" content="index, follow">` (or correct directive)
- [ ] Page language declared: `<html lang="en">`
- [ ] Charset declared: `<meta charset="UTF-8">`
- [ ] Viewport meta: `<meta name="viewport" content="width=device-width, initial-scale=1">`
- [ ] No duplicate title or meta description tags in `<head>`

---

### Category 8: Social / Open Graph Tags (10%)

**Required for rich social previews:**

```html
<!-- Open Graph (Facebook, LinkedIn, WhatsApp, Slack) -->
<meta property="og:title" content="[Title — can differ from title tag, max 95 chars]">
<meta property="og:description" content="[Description — max 300 chars]">
<meta property="og:image" content="[https://domain.com/og-image.jpg]">
  <!-- og:image must be 1200×630px, <8MB, JPG or PNG -->
<meta property="og:url" content="[Canonical URL]">
<meta property="og:type" content="website|article|product">
<meta property="og:site_name" content="[Brand Name]">

<!-- Twitter/X Cards -->
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="[Title — max 70 chars]">
<meta name="twitter:description" content="[Description — max 200 chars]">
<meta name="twitter:image" content="[https://domain.com/twitter-image.jpg]">
  <!-- twitter:image must be 1200×628px minimum -->
<meta name="twitter:site" content="@[handle]">
```

**Check for:**
- [ ] `og:title`, `og:description`, `og:image`, `og:url` all present
- [ ] `og:image` is 1200×630px and accessible (not behind login)
- [ ] `twitter:card` set to `summary_large_image` for visual impact
- [ ] `twitter:image` present and correctly sized
- [ ] OG/Twitter content is compelling (different from title tag is OK)

---

## Output Format

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ULTRA ON-PAGE + META OPTIMIZATION: [Page/URL]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

TARGET KEYWORD: [keyword]
OVERALL ON-PAGE SCORE: XX/100  [████████░░]

SECTION SCORES:
  Title Tag:             [████████░░] XX/20
  Meta Description:      [████████░░] XX/15
  Heading Hierarchy:     [████████░░] XX/15
  Content & Keywords:    [████████░░] XX/10
  Image Optimization:    [████████░░] XX/10
  Internal Linking:      [████████░░] XX/10
  Technical On-Page:     [████████░░] XX/10
  Social/OG Tags:        [████████░░] XX/10

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
CURRENT META TAGS:
  Title:       "[current title]" ([X] chars) — [Good/Too Short/Too Long]
  Description: "[current desc]" ([X] chars) — [Good/Too Short/Too Long]
  H1:          "[current H1]" — [Contains keyword: Yes/No]

OPTIMIZED TITLE TAG VARIANTS:
  ✅ RECOMMENDED: "[title]" ([X] chars) — [rationale]
  🔵 TEST A:      "[title]" ([X] chars) — [rationale]
  🔵 TEST B:      "[title]" ([X] chars) — [rationale]

OPTIMIZED META DESCRIPTION VARIANTS:
  ✅ RECOMMENDED: "[description]" ([X] chars)
  🔵 TEST A:      "[description]" ([X] chars)

HEADING STRUCTURE ISSUES:
  [List any H1/H2/H3 problems with specific fixes]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IMPLEMENTATION CODE (copy-paste ready):

<title>[Optimized Title]</title>
<meta name="description" content="[Optimized Description]">
<meta name="robots" content="index, follow">
<link rel="canonical" href="[URL]">

<meta property="og:title" content="[OG Title]">
<meta property="og:description" content="[OG Description]">
<meta property="og:image" content="[Image URL]">
<meta property="og:url" content="[URL]">
<meta property="og:type" content="[type]">
<meta property="og:site_name" content="[Brand]">

<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="[Twitter Title]">
<meta name="twitter:description" content="[Twitter Description]">
<meta name="twitter:image" content="[Image URL]">

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
CRITICAL ISSUES:
HIGH PRIORITY:
MEDIUM PRIORITY:
QUICK WINS:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## A/B Test Mode

If user specifies `mode="a/b-test"`:
- Generate 3–4 title tag variants testing different patterns (number, power word, question, brackets)
- Generate 2–3 meta description variants testing different CTAs
- Recommend test duration: minimum 4 weeks before declaring winner
- Suggest using Google Search Console CTR as primary metric

## Error Handling

| Scenario | Action |
|----------|--------|
| URL unreachable | Report error, offer to optimize provided page details instead |
| No title tag | Flag as Critical, generate optimized title from page content |
| No meta description | Flag as High, generate from page content |
| Multiple H1 tags | Flag all H1s, recommend which to keep, how to convert others to H2 |
| Missing OG image | Flag as Medium, provide image size specifications |
| JS-injected meta tags | Flag risk (December 2025 guidance), recommend server-rendering |

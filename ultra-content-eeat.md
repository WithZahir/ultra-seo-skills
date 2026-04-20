---
name: ultra-content-eeat
description: >
  The ultimate content quality + E-E-A-T audit combining seo-content + audit-page (CORE-EEAT 80-item)
  + AI content assessment from SEO-GEO-AEO skill. Scores Experience, Expertise, Authoritativeness,
  Trustworthiness, readability, thin content, AI citation readiness, and GEO content signals.
  Delivers CORE score (GEO) + E-E-A-T score (SEO) + actionable rewrites.
  Use when user says "content quality", "E-E-A-T", "thin content", "content audit", "readability",
  "helpful content", "AI content", or "content analysis".
user-invokable: true
argument-hint: "[url or paste content] [keyword]"
license: MIT
metadata:
  version: "1.0.0"
  category: seo
  sources: claude-seo-main seo-content v1.9.0 + seo-geo-claude-skills audit-page + CORE-EEAT + SEO-GEO-AEO
---

# Ultra Content Quality + E-E-A-T Audit (2026)

## Framework Overview

This audit runs three overlapping frameworks simultaneously:

1. **E-E-A-T** (Google's Quality Rater Guidelines, updated Sept 2025)
2. **CORE-EEAT 80-item** content benchmark (GEO Score + SEO Score)
3. **AI Content Assessment** (Helpful Content System merged into core algorithm, March 2024)

---

## Section 1: E-E-A-T Framework (40 points)

### Experience (10 points) — First-Hand Signals
- [ ] Original research, case studies, before/after results visible
- [ ] Personal anecdotes or process documentation
- [ ] Unique proprietary data or insights
- [ ] Photos/videos from direct experience
- [ ] Specific named experiences (projects, clients, dates)

### Expertise (10 points)
- [ ] Author credentials/certifications visible on or linked from page
- [ ] Professional background relevant to topic
- [ ] Technical depth appropriate for target audience
- [ ] Accurate, well-sourced claims (no factual errors detectable)
- [ ] Author bio with verifiable credentials

### Authoritativeness (10 points)
- [ ] External citations/backlinks from authoritative sources
- [ ] Brand mentions in recognized industry outlets
- [ ] Cited by other experts or linked from authority pages
- [ ] Industry recognition (awards, features, partnerships)
- [ ] Wikipedia/Wikidata presence for brand or key authors

### Trustworthiness (10 points)
- [ ] Contact information (phone, address, email) accessible
- [ ] Privacy policy and terms of service present
- [ ] Customer testimonials or verifiable reviews
- [ ] Publication and last-updated dates visible
- [ ] Transparent corrections policy
- [ ] Secure site (HTTPS enforced)
- [ ] No deceptive design patterns

**E-E-A-T Score: XX/40**

---

## Section 2: Content Metrics

### Word Count Analysis
Compare against page-type minimums (topical coverage floors, NOT ranking targets):

| Page Type | Minimum Words | Notes |
|-----------|--------------|-------|
| Homepage | 500 | Brand story, key value props |
| Service page | 800 | Detailed service description |
| Blog post | 1,500 | Comprehensive topic coverage |
| Pillar page | 3,000+ | Exhaustive topical authority |
| Product page | 300–400 | Complex products need more |
| Location page | 500–600 | Must be non-swappable unique content |
| FAQ page | 1,000 | Multiple Q&A with depth |

> **Note:** Word count is NOT a direct Google ranking factor (confirmed by Google). These are guidelines for adequate coverage depth. A 500-word page that fully answers the query outranks a 2,000-word page that doesn't. Optimize for topical completeness, not length.

### Readability Assessment
- Flesch Reading Ease target: 60–70 for general audience (NOT a direct ranking factor)
- Average sentence length: 15–20 words
- Paragraph length: 2–4 sentences
- Grade level: appropriate for target audience
- Subheadings every 200–300 words for scannability

### Keyword Optimization
- Primary keyword in: title tag, H1, first 100 words, at least one H2
- Natural density: 1–3% (keyword stuffing = algorithmic penalty risk)
- Semantic variations and related terms present throughout
- LSI (Latent Semantic Indexing) terms: topic-relevant entities and concepts
- No keyword cannibalization with other site pages

### Content Structure
- Logical H1 → H2 → H3 hierarchy (never skip levels)
- Scannable sections with descriptive, keyword-rich headings
- Bullet and numbered lists used where appropriate
- Table of contents for content >2,000 words
- Jump links to key sections

### Multimedia Assessment
- Relevant images with descriptive alt text (SEO + accessibility)
- Videos embedded where they enhance content
- Infographics for complex data visualization
- Charts/graphs with data source citations
- Custom visuals (not stock photos) preferred for E-E-A-T

### Internal Linking
- 3–5 contextual internal links per 1,000 words
- Descriptive, keyword-relevant anchor text
- Links to related content (topic cluster support)
- No orphan pages (every key page internally linked from ≥2 pages)
- Hub-and-spoke architecture for topical authority

---

## Section 3: CORE-EEAT 80-Item Score

### CORE Dimensions (GEO Score — AI Citation Readiness)

**C — Contextual Clarity (10 items)**
- Clear topic definition in first 60 words
- "X is..." or "X refers to..." definition patterns
- Context established without requiring prior knowledge
- Search intent matched in opening paragraph
- Self-contained answer blocks (134–167 words optimal for AI citation)

**O — Organization (10 items)**
- Logical flow from problem → context → solution → proof
- Question-based H2/H3 headings matching user queries
- Progressive disclosure of information
- Summary/TL;DR for long content
- Clear conclusion with actionable takeaway

**R — Referenceability (10 items)**
- Specific facts and statistics with source citations
- Data points attributable to named primary sources
- Quotable sentences (specific, verifiable, extractable by AI)
- Original data not found elsewhere (high AI citation value)
- Tables for comparative data (strong AI extraction signal)

**E — Exclusivity (10 items)**
- Unique angle or perspective not replicated elsewhere
- First-party data, surveys, or original research
- Proprietary insights from direct experience
- Non-obvious conclusions supported by evidence
- Content that cannot be easily replaced by AI generation

### EEAT Dimensions (SEO Score)

**Exp — Experience (10 items)** — see Section 1
**Ept — Expertise (10 items)** — see Section 1
**A — Authority (10 items)** — see Section 1
**T — Trust (10 items)** — see Section 1

### CORE-EEAT Veto Checks
Any one veto failure caps score at 39/100:
- V01: Factual errors present that are verifiably false
- V02: No human authorship signal whatsoever (pure AI generation, unedited)
- V03: Misleading or deceptive content
- V04: Dangerous advice without appropriate disclaimers (YMYL content)

**CORE Score (GEO): XX/40**
**EEAT Score (SEO): XX/40**
**Combined CORE-EEAT: XX/80**

---

## Section 4: AI Content Assessment (2025–2026)

### Google's Position (March 2024 Update)
The Helpful Content System was merged into Google's core ranking algorithm during the March 2024 core update. It no longer operates as a standalone classifier. Helpfulness signals are now weighted in every core update continuously.

### Acceptable AI-Assisted Content Markers
- Demonstrates genuine E-E-A-T throughout
- Provides unique value not available elsewhere
- Has evident human editorial oversight and judgment
- Contains original insights that could only come from experience
- Author attribution is clear and verifiable

### Low-Quality AI Content Markers (Flag these)
- Generic phrasing with lack of specificity ("It's important to...", "There are many ways to...")
- No original insight — content that could be generated from any source
- Repetitive sentence structure across paragraphs
- No author attribution or credentials
- Factual vagueness (stats without sources, "studies show" without citations)
- Hollow filler content expanding word count without adding value
- Identical content structure repeated across multiple pages

### AI Citation Readiness (GEO Signals)
Optimize for AI Overviews, ChatGPT web search, Perplexity, and Bing Copilot:

- [ ] Clear, quotable statements with specific statistics/facts
- [ ] Structured data supporting key data points
- [ ] Strong H1→H2→H3 hierarchy AI systems can parse
- [ ] Answer-first formatting (direct answer in first 40–60 words of section)
- [ ] Tables and lists for comparative/enumerable data
- [ ] Clear attribution and source citations within content
- [ ] Optimal passage length: 134–167 words for AI extraction
- [ ] Entity clarity: brand, authors, and key concepts clearly defined

---

## Section 5: Content Freshness

- [ ] Publication date visible on page (not just meta)
- [ ] Last-updated date shown for revised content
- [ ] Content < 12 months old for rapidly-changing topics (tech, finance, health, legal)
- [ ] Outdated statistics or references flagged for update
- [ ] Seasonal content strategy in place (if applicable)

---

## Output Format

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ULTRA CONTENT + E-E-A-T AUDIT: [page title / URL]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

TARGET KEYWORD: [keyword]
CONTENT TYPE:   [blog post / service page / etc.]

SCORES:
  E-E-A-T Score:       XX/40
  CORE Score (GEO):    XX/40
  Combined CORE-EEAT:  XX/80
  AI Citation Ready:   XX/100
  Content Quality:     XX/100

E-E-A-T BREAKDOWN:
  Experience:        [██████░░░░] XX/10
  Expertise:         [██████░░░░] XX/10
  Authoritativeness: [██████░░░░] XX/10
  Trustworthiness:   [██████░░░░] XX/10

CORE BREAKDOWN (GEO):
  Contextual Clarity:  [██████░░░░] XX/10
  Organization:        [██████░░░░] XX/10
  Referenceability:    [██████░░░░] XX/10
  Exclusivity:         [██████░░░░] XX/10

CONTENT METRICS:
  Word Count:    [count] ([above/below] minimum for [page type])
  Readability:   [Flesch score] — [grade level]
  Internal Links:[count] ([target: 3–5 per 1,000 words])
  Images:        [count] ([X] with alt text, [X] missing)
  Freshness:     [last updated / publication date]

AI CONTENT SIGNALS: [Clean / Low-quality markers detected]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

CRITICAL ISSUES:
HIGH PRIORITY:
MEDIUM PRIORITY:
QUICK WINS:

TOP 5 CONTENT IMPROVEMENTS (by weighted impact):
1. [Item] — [specific action] (+X pts)
2. ...
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## DataForSEO Integration (Optional)
- `kw_data_google_ads_search_volume` — real keyword volume for target keyword
- `dataforseo_labs_search_intent` — search intent classification
- `content_analysis_summary` — content quality analysis data

## Error Handling

| Scenario | Action |
|----------|--------|
| URL unreachable | Report error, do not guess content |
| Content behind paywall | Analyze visible portion only, note limitation |
| Thin content (<100 words retrievable) | Flag as JS-rendered or gated, ask user to provide full text |
| No author information | Flag as E-E-A-T gap, provide specific recommendations |
| YMYL content (health, finance, legal) | Apply higher E-E-A-T standards, flag missing credentials |

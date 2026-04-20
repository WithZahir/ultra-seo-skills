# Ultra SEO Skills for Claude Code

> **14 production-grade Claude Code skills** covering every dimension of modern SEO — technical, content, AI search, local, schema, performance, backlinks, and competitor intelligence — all updated for 2026.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Skills: 14](https://img.shields.io/badge/Skills-14-blue.svg)](#skill-reference)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Compatible-purple.svg)](https://claude.ai/code)
[![SEO Signals: 200+](https://img.shields.io/badge/SEO%20Signals-200%2B-green.svg)](#ultra-seo-full-audit)
[![Updated: 2026](https://img.shields.io/badge/Updated-2026-red.svg)](#changelog)

---

## What Is This?

This is a collection of **ultra-level Claude Code skills** that turn Claude into a full-stack SEO agency. Each skill file is a structured prompt that Claude loads as a `/slash-command`, giving you an expert SEO co-pilot directly inside your editor or terminal.

These skills combine and supersede three popular SEO skill sets:
- `claude-seo` v1.9.0
- `seo-geo-claude-skills`
- `SEO-GEO-AEO-Skill`

Into **one unified, best-in-class toolkit** — with 2026 AI search updates (Google AI Mode, ChatGPT web search, Perplexity, llms.txt, RSL 1.0).

---

## Quick Start

### 1. Install Skills

Copy the `.md` files into your Claude Code skills directory:

```bash
# macOS / Linux
cp ultra-*.md ~/.claude/skills/

# Windows
copy ultra-*.md %USERPROFILE%\.claude\skills\
```

### 2. Restart Claude Code

### 3. Run Your First Audit

```
/ultra-seo-full-audit https://yoursite.com full
```

That's it. Claude will crawl up to 500 pages, run 12 specialist sub-audits, score 200+ SEO signals, and deliver an enterprise-grade report.

---

## Skill Reference

| Skill | What It Does | When to Use |
|-------|-------------|-------------|
| [`ultra-seo-full-audit`](#ultra-seo-full-audit) | Complete 200+ signal website audit across all SEO/GEO/AEO dimensions | "Audit my site" / any URL |
| [`ultra-technical-seo`](#ultra-technical-seo) | Crawlability, indexability, HTTPS, CWV, JS rendering, AI crawlers, IndexNow | "Technical audit" / "crawl issues" |
| [`ultra-content-eeat`](#ultra-content-eeat) | E-E-A-T scoring, CORE-EEAT 80-item check, thin content, AI citation readiness | "Content quality" / "E-E-A-T" |
| [`ultra-schema`](#ultra-schema) | Schema.org detection, validation, ready-to-paste JSON-LD generation | "Schema" / "rich results" |
| [`ultra-geo-aeo`](#ultra-geo-aeo) | AI Overviews, AI Mode, ChatGPT/Perplexity visibility, llms.txt, voice search | "AI search" / "GEO" / "AEO" |
| [`ultra-onpage-meta`](#ultra-onpage-meta) | Title tags, meta descriptions, headings, OG tags, internal linking, image alt | "On-page SEO" / "optimize page" |
| [`ultra-performance-cwv`](#ultra-performance-cwv) | LCP, INP, CLS, TTFB, resource optimization, third-party script impact | "Core Web Vitals" / "page speed" |
| [`ultra-backlinks-authority`](#ultra-backlinks-authority) | Backlink profile, CITE 40-item domain authority, toxic links, link velocity | "Backlinks" / "domain authority" |
| [`ultra-competitive-intel`](#ultra-competitive-intel) | Competitor content/keyword/backlink/GEO gap analysis, drift tracking | "Competitor analysis" / "keyword gap" |
| [`ultra-local-seo`](#ultra-local-seo) | GBP, NAP, citations, reviews, local schema, 6 industry verticals | "Local SEO" / "Google Business Profile" |
| [`ultra-keyword-strategy`](#ultra-keyword-strategy) | Keyword research, intent classification, topic clusters, content calendar | "Keyword research" / "content strategy" |
| [`ultra-content-writer`](#ultra-content-writer) | SEO + GEO optimized content with E-E-A-T signals and featured snippet formatting | "Write article" / "create content" |
| [`ultra-google-data-hub`](#ultra-google-data-hub) | GSC + GA4 + Keyword Planner unified report via Google API scripts | "Google data" / "search console" |
| [`ultra-ahrefs-intel`](#ultra-ahrefs-intel) | Ahrefs MCP live data: rankings, backlinks, DR/UR, SERP, content gaps | "Ahrefs" / "keyword rankings" |

---

## Skill Details

### ultra-seo-full-audit

The flagship skill. Runs all 14 specialist sub-audits in parallel and delivers:

- **SEO Health Score** (0–100) across 8 weighted categories
- **CITE Domain Authority Score** — 40-item Citation/Identity/Trust/Eminence framework
- **CORE-EEAT Content Score** — 80-item content quality framework
- **GEO Readiness Score** — AI citation and answer engine visibility
- **AEO Score** — featured snippets, FAQ schema, voice search readiness
- Prioritized action plan: Critical → High → Medium → Low → Quick Wins
- Enterprise PDF report with white-cover, TOC, and metric cards

```
/ultra-seo-full-audit https://example.com quick   # Top issues in ~2 min
/ultra-seo-full-audit https://example.com full    # 200+ signal deep-dive
```

---

### ultra-technical-seo

10-category technical audit scoring crawlability, indexability, security, URL structure, mobile, Core Web Vitals, JavaScript rendering, IndexNow, infrastructure, and accessibility.

**2026 highlights:**
- AI crawler management table (GPTBot, ClaudeBot, PerplexityBot, Google-Extended — with correct opt-in/opt-out strategies)
- December 2025 Google JS SEO guidance (canonical conflicts, noindex via JS, schema in JS)
- INP replaces FID (March 2024) — never references FID
- Mobile-First Indexing final rollout (July 2024)

---

### ultra-content-eeat

Scores your content against Google's E-E-A-T framework + the 80-item CORE-EEAT checklist:

- **E** — Experience signals (first-person, original data, author credentials)
- **E** — Expertise signals (depth, accuracy, citations, authorship)
- **A** — Authoritativeness signals (brand mentions, backlinks, external references)
- **T** — Trustworthiness signals (HTTPS, privacy, contact info, reviews)

Detects AI-generated content signals and provides actionable rewrites.

---

### ultra-schema

Detects, validates, and generates Schema.org JSON-LD for all active types (Feb 2026 schema.org registry). Flags deprecated types, validates required/recommended properties, and outputs copy-paste implementation code.

AI-specific schema types included: `SpeakableSpecification`, `QAPage`, `FAQPage`, `HowTo`, `Dataset`.

---

### ultra-geo-aeo

The most forward-looking skill in the collection. Optimizes for AI-powered search engines:

| Platform | Coverage |
|----------|---------|
| Google AI Overviews | Citation strategy, passage-level scoring |
| Google AI Mode | Zero-link results optimization (launched May 2025) |
| ChatGPT Web Search | Brand mention strategy, OAI-SearchBot management |
| Perplexity AI | Source citation optimization |
| Bing Copilot | IndexNow integration, Bing Webmaster Tools |
| Voice Search | Featured snippet formatting, conversational queries |

Audits `llms.txt` and `llms-full.txt` against RSL 1.0 specification.

**Key stat:** AI-referred sessions grew **527%** between January–May 2025 (SparkToro). This skill future-proofs your site for AI-first search.

---

### ultra-onpage-meta

Generates copy-paste optimized versions of every on-page element:
- Title tags (with character count, keyword placement, CTR optimization)
- Meta descriptions (with CTA, character limits, emotional triggers)
- H1–H6 hierarchy audit
- Open Graph + Twitter Card tags
- Canonical tag validation
- Image alt text audit + rewrites
- Internal link opportunity analysis
- A/B test variants for high-priority pages

---

### ultra-performance-cwv

Current Core Web Vitals thresholds (2026):

| Metric | Good | Needs Improvement | Poor |
|--------|------|------------------|------|
| LCP | < 2.5s | 2.5–4.0s | > 4.0s |
| INP | < 200ms | 200–500ms | > 500ms |
| CLS | < 0.1 | 0.1–0.25 | > 0.25 |
| TTFB | < 800ms | 800ms–1.8s | > 1.8s |

Provides prioritized fix list with effort estimates and specific code-level recommendations.

---

### ultra-backlinks-authority

**CITE Domain Authority Framework** (40 items, 0–100):

| Pillar | Weight | What It Measures |
|--------|--------|-----------------|
| **C**itation | 25% | Referring domains, link velocity, anchor diversity |
| **I**dentity | 25% | Brand consistency, NAP, author profiles |
| **T**rust | 25% | Toxic link ratio, spam score, link neighborhood |
| **E**minence | 25% | Editorial mentions, industry authority, co-citations |

Works with free APIs (Moz, Bing Webmaster, Common Crawl) and DataForSEO premium.

---

### ultra-competitive-intel

Analyzes up to 5 competitors across:
- Content gaps (topics they rank for, you don't)
- Keyword gaps (with volume + difficulty estimates)
- Backlink gaps (referring domains they have, you don't)
- Schema gaps (structured data types competitors use)
- GEO/AEO gaps (AI visibility competitors have, you lack)
- Performance gaps (CWV comparison)

Includes drift tracking — compares current state against a saved baseline.

---

### ultra-local-seo

Industry-specific playbooks for 6 verticals:
**Restaurant** · **Healthcare** · **Legal** · **Home Services** · **Real Estate** · **Automotive**

Covers: Google Business Profile optimization, NAP consistency audit, citation health, review velocity strategy, local schema (LocalBusiness, Service, OpeningHoursSpecification), multi-location page architecture.

**2026 stat:** AI Overviews appear on up to 68% of local searches (Whitespark Q2 2025).

---

### ultra-keyword-strategy

End-to-end keyword and content strategy:
1. Seed keyword discovery
2. Intent classification (informational / navigational / commercial / transactional)
3. Difficulty scoring (free: Common Crawl + Moz; premium: DataForSEO)
4. Topic cluster architecture (pillar → cluster → supporting pages)
5. GEO keyword opportunities (questions AI engines answer)
6. Competitor keyword gap analysis
7. Content calendar output (title, target keyword, intent, priority)

---

### ultra-content-writer

Writes fully optimized, ready-to-publish content with:
- SEO structure (H1/H2/H3 hierarchy, keyword density, internal link targets)
- E-E-A-T signals embedded naturally (credentials, data, citations)
- CORE-EEAT self-check score before delivery
- GEO optimization (question headings, direct answers, citability)
- AEO formatting (featured snippet paragraphs, list answers, table answers)
- Metadata: title tag, meta description, OG tags, schema recommendations
- Word count and readability targets by content type

---

### ultra-google-data-hub

Connects to Google's live data APIs (requires OAuth setup via `scripts/google_auth.py`):

| Data Source | Metrics Available |
|-------------|------------------|
| Google Search Console | Clicks, impressions, CTR, position, indexation status |
| Google Analytics 4 | Organic sessions, landing pages, traffic trends, conversions |
| Google Keyword Planner | Search volume, competition, CPC, keyword ideas |
| CrUX API | 25-week Core Web Vitals field data history |
| PageSpeed Insights | Lab + field performance data |

---

### ultra-ahrefs-intel

Uses the Ahrefs MCP server (or `AHREFS_API_KEY` env var) with Moz + Common Crawl fallbacks:
- Keyword rankings + position history
- Backlink profile with DR/UR scores
- Organic traffic estimates
- SERP position data
- Content gap analysis vs competitors
- Site audit findings from Ahrefs crawler

---

## Optional Integrations

### DataForSEO MCP
Add to `.mcp.json` for live SERP data, real backlink profiles, Lighthouse audits, and AI visibility checks.

```json
{
  "mcpServers": {
    "dataforseo": {
      "command": "npx",
      "args": ["-y", "@dataforseo/mcp-server"],
      "env": {
        "DATAFORSEO_LOGIN": "your-login",
        "DATAFORSEO_PASSWORD": "your-password"
      }
    }
  }
}
```

### Ahrefs MCP
```json
{
  "mcpServers": {
    "ahrefs": {
      "command": "npx",
      "args": ["-y", "@ahrefs/mcp-server"],
      "env": {
        "AHREFS_API_KEY": "your-key"
      }
    }
  }
}
```

### Google APIs
```bash
cd scripts/
python google_auth.py --setup   # One-time OAuth flow
python google_auth.py --check   # Verify credentials
```

---

## Scoring Frameworks

### SEO Health Score (0–100)
| Range | Label | Action |
|-------|-------|--------|
| 85–100 | Excellent | Maintain + monitor |
| 70–84 | Good | Optimize specific areas |
| 55–69 | Fair | Systematic improvements needed |
| 40–54 | Poor | Major overhaul required |
| 0–39 | Critical | Immediate action — rankings at risk |

### Priority Levels
| Level | Definition | Timeline |
|-------|-----------|----------|
| Critical | Blocks indexing or causes penalties | Immediately |
| High | Significantly impacts rankings or AI visibility | Within 1 week |
| Medium | Clear optimization opportunity | Within 1 month |
| Low | Nice-to-have | Backlog |
| Quick Win | Low effort, immediate impact | Same day |

---

## Requirements

- [Claude Code](https://claude.ai/code) — any plan
- Optional: DataForSEO API credentials (for live SERP/backlink data)
- Optional: Ahrefs API key (for `ultra-ahrefs-intel`)
- Optional: Google OAuth credentials (for `ultra-google-data-hub`)

---

## License

MIT — free to use, fork, and adapt. Attribution appreciated but not required.

---

## Contributing

Issues and pull requests welcome. If you build on these skills or discover a new SEO signal worth adding, open a PR.

---

*Built for Claude Code. Tested against 2026 SEO standards including Google AI Mode, INP Core Web Vitals, Mobile-First Indexing, and AI search citation frameworks.*

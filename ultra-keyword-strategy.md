---
name: ultra-keyword-strategy
description: >
  The ultimate keyword research + topic clustering + content gap strategy skill combining
  seo-cluster + keyword-research command + content gap analysis from seo-geo-claude-skills.
  Discovers high-value keywords, classifies intent, scores difficulty, builds topic clusters,
  identifies GEO opportunities, runs competitor keyword gap, and delivers a full content calendar.
  Use when user says "keyword research", "topic clusters", "content strategy", "keyword gap",
  "what to write about", "content calendar", "content gaps", or "keyword analysis".
user-invokable: true
argument-hint: "[seed keyword or topic] [audience] [goal] [authority:low|medium|high] [competitors]"
license: MIT
metadata:
  version: "1.0.0"
  category: seo
  sources: claude-seo-main seo-cluster + seo-geo-claude-skills keyword-research + content-gap-analysis
---

# Ultra Keyword Strategy + Topic Clustering (2026)

## Workflow

1. **Seed Expansion** — Generate 50–100 keyword ideas from seed topic
2. **Intent Classification** — Label each keyword by search intent
3. **Opportunity Scoring** — Score each keyword by priority
4. **GEO Opportunities** — Identify AI search citation opportunities
5. **Topic Cluster Mapping** — Build pillar + cluster architecture
6. **Competitor Gap Analysis** — Find keywords competitors rank for that you don't
7. **Content Calendar** — Prioritized publishing roadmap

---

## Step 1: Keyword Generation

### Seed Keyword Expansion Methods
From a single seed keyword, generate:

**Informational variations:**
- "What is [topic]", "How to [topic]", "Why [topic]", "Best [topic] for [audience]"
- "[Topic] guide", "[Topic] tutorial", "[Topic] examples", "[Topic] tips"
- "How does [topic] work", "[Topic] explained", "[Topic] vs [alternative]"

**Commercial variations:**
- "Best [topic]", "Top [topic] [year]", "[Topic] reviews", "[Topic] comparison"
- "Cheap [topic]", "Affordable [topic]", "Premium [topic]", "[Topic] price"

**Transactional variations:**
- "Buy [topic]", "[Topic] for sale", "[Topic] near me", "Hire [topic]"
- "[Topic] service", "[topic] agency", "[topic] company", "[topic] provider"

**Navigational variations:**
- "[Brand] [topic]", "[Competitor] alternative", "[Topic] software/tool"

**Long-tail / Question variations:**
- "[topic] for [specific audience]", "[topic] when [condition]", "[topic] without [constraint]"

---

## Step 2: Intent Classification

Classify every keyword into one of four intent categories:

| Intent | Definition | Content Type | Funnel Stage |
|--------|-----------|--------------|--------------|
| **Informational** | Learning, research, "how to" | Blog posts, guides, tutorials | Top of funnel |
| **Navigational** | Finding specific site/brand | Homepage, brand page | Brand awareness |
| **Commercial** | Comparing options before purchase | Comparison, reviews, "best X" | Mid funnel |
| **Transactional** | Ready to buy or take action | Product/service pages, CTAs | Bottom of funnel |

---

## Step 3: Opportunity Scoring

Score each keyword 1–100 using:

### Opportunity Score Formula
```
Opportunity Score = (Search Volume × 0.35) + (Business Relevance × 0.30) 
                  + (Ranking Probability × 0.20) + (GEO Potential × 0.15)
```

### Ranking Probability by Site Authority
Adjust difficulty thresholds based on site authority level:

| Keyword Difficulty | Low Authority Site | Medium Authority | High Authority |
|-------------------|-------------------|-----------------|----------------|
| 0–25 | Easily rankable | Easily rankable | Quick win |
| 26–50 | Attainable | Good target | Good target |
| 51–70 | Very hard | Attainable | Good target |
| 71–100 | Skip | Very hard | Long-term target |

### Business Relevance Scoring (0–10)
- 10 — Core service/product keyword
- 7–9 — Adjacent high-intent keyword
- 4–6 — Broad industry keyword
- 1–3 — Tangentially related keyword

### GEO Potential Scoring (0–10)
- 10 — Definition query ("what is X"), step-by-step how-to
- 7–9 — Statistical/data query, comparison query
- 4–6 — Opinion/best practices query
- 1–3 — Transactional/navigational query (low AI citation potential)

---

## Step 4: GEO Keyword Opportunities

Identify keywords where AI citation is the primary visibility opportunity:

| Query Pattern | AI Platform | Content Format |
|--------------|-------------|----------------|
| "What is [X]?" | Google AIO, ChatGPT | Definition + context block |
| "How to [do X]" | Google AIO, Perplexity | Numbered steps |
| "Best [X] for [Y]" | ChatGPT, Perplexity | Comparison table |
| "[X] vs [Y]" | Google AIO | Side-by-side comparison |
| "Why [X] happens" | Google AIO, ChatGPT | Explanation paragraph |
| "[X] statistics/data" | Perplexity, ChatGPT | Data tables, charts |
| "[X] examples" | Google AIO | Enumerated list |
| "Is [X] worth it?" | ChatGPT, Perplexity | Verdict + reasoning |

**Key insight**: Google AI Mode (launched May 2025, 180+ countries) shows ZERO organic blue links — AI citation is the only visibility mechanism for AI Mode queries.

---

## Step 5: Topic Cluster Architecture

Build pillar + cluster structure for topical authority:

### Pillar Page (Hub)
- **Target**: High-volume, broad keyword (1,500–4,000+ words)
- **Purpose**: Comprehensive overview of the entire topic
- **Links to**: All cluster pages
- **Receives links from**: All cluster pages

### Cluster Pages (Spokes)
- **Target**: Specific long-tail keywords (800–2,000 words)
- **Purpose**: Deep dive into one specific subtopic
- **Links to**: Pillar page + related cluster pages
- **Receives links from**: Pillar page

### Cluster Mapping Template
```
PILLAR: "[Broad Topic]" — [search volume]
│
├── Cluster 1: "[Subtopic 1]" — [intent: informational] — [volume]
├── Cluster 2: "[Subtopic 2]" — [intent: commercial] — [volume]
├── Cluster 3: "[Subtopic 3]" — [intent: informational] — [volume]
├── Cluster 4: "[Subtopic 4]" — [intent: transactional] — [volume]
├── Cluster 5: "[FAQ/question]" — [intent: informational] — [volume]
├── [3–10 more cluster pages...]
└── Supporting: "[Related subtopic]" — [intent] — [volume]
```

### Topical Authority Signals
- All cluster pages internally link to pillar page
- Pillar page links to all cluster pages with descriptive anchor text
- No topic cannibalization (each keyword has exactly one target page)
- Semantic coverage: clusters cover all major subtopics (leaves no gaps AI systems can find)

---

## Step 6: Competitor Keyword Gap Analysis

### Gap Analysis Process
1. Identify competitor's top-ranking pages (via DataForSEO or Bing Webmaster)
2. Extract keywords each competitor ranks for (positions 1–20)
3. Compare against your current keyword rankings
4. Identify gaps: keywords competitors rank for that you don't
5. Prioritize gaps by: search volume × your ranking probability

### Gap Categories
| Type | Definition | Priority |
|------|-----------|----------|
| **Easy wins** | Competitor ranks 6–20, you're not ranking | High |
| **Content gaps** | Competitor has content you don't | High |
| **Keyword gaps** | Topic exists but you haven't targeted it | Medium |
| **Authority gaps** | Competitor ranks 1–5 with higher DA | Long-term |

---

## Step 7: Content Calendar

### Prioritization Framework

**Priority 1 — Quick Wins (publish first):**
- Low difficulty + your site authority ≥ required
- High business relevance
- Transactional or commercial intent

**Priority 2 — Growth Keywords (publish next):**
- Medium difficulty
- High search volume
- Informational intent that feeds commercial pages

**Priority 3 — GEO-First Content (parallel track):**
- Strong AI citation potential
- Definition and how-to formats
- Unique data/research angles

**Priority 4 — Long-term Authority (ongoing):**
- High difficulty
- High volume pillar pages
- Brand-building content

---

## Output Format

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ULTRA KEYWORD STRATEGY: [Topic]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SEED: [keyword] | AUDIENCE: [audience] | GOAL: [goal] | AUTHORITY: [level]

EXECUTIVE SUMMARY:
  Total keywords analyzed: [count]
  High-priority opportunities: [count]
  Estimated traffic potential: [range]

QUICK WINS (Low difficulty + High value):
| Keyword | Volume | Difficulty | Intent | Score |

GROWTH KEYWORDS (Medium difficulty + High volume):
| Keyword | Volume | Difficulty | Intent | Score |

GEO OPPORTUNITIES (AI citation potential):
| Keyword | Query Type | AI Platform | Recommended Format | Score |

TOPIC CLUSTER MAP:
PILLAR: [keyword] — [volume]
  ├── Cluster: [keyword] — [intent] — [volume]
  ├── Cluster: [keyword] — [intent] — [volume]
  └── [more clusters...]

COMPETITOR KEYWORD GAPS:
| Keyword | Competitor | Their Position | Gap Type | Your Opportunity |

CONTENT CALENDAR (Next 90 days):
| Priority | Week | Content Title | Target Keyword | Type | Est. Traffic |

NEXT STEPS:
1. [Most impactful action]
2. [Second action]
3. [Third action]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## DataForSEO Integration (Optional)
- `kw_data_google_ads_search_volume` — real search volume data
- `dataforseo_labs_bulk_keyword_difficulty` — difficulty scores at scale
- `dataforseo_labs_search_intent` — intent classification
- `dataforseo_labs_related_keywords` — semantic keyword expansion
- `dataforseo_labs_keyword_gap` — competitor keyword gap analysis

## Tips
- Always specify site authority level — filters out unreachable keywords
- Providing 2–3 competitor domains unlocks the most actionable gap insights
- Run quarterly — keyword dynamics shift as markets evolve
- Pair with `ultra-content-writer` to immediately create content for top opportunities
- After publishing, run `ultra-onpage-meta` to verify on-page optimization

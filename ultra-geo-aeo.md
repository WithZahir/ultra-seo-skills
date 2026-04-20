---
name: ultra-geo-aeo
description: >
  The ultimate AI search + answer engine optimization skill combining seo-geo (GEO) + SEO-GEO-AEO skill (AEO)
  + AIO/ChatGPT/Perplexity visibility analysis. Covers AI Overviews, AI Mode, ChatGPT web search,
  Perplexity, Bing Copilot, featured snippets, voice search, llms.txt, RSL 1.0, brand mentions,
  AI crawler management, and passage-level citability scoring.
  Use when user says "AI Overviews", "GEO", "AEO", "AI search", "featured snippets", "voice search",
  "ChatGPT visibility", "Perplexity", "llms.txt", "AI citations", or "answer engine".
user-invokable: true
argument-hint: "[url]"
license: MIT
metadata:
  version: "1.0.0"
  category: seo
  sources: claude-seo-main seo-geo v1.9.0 + SEO-GEO-AEO skill + seo-geo-claude-skills AEO components
---

# Ultra GEO + AEO Optimization (2026)

## Key Statistics (2026)

| Metric | Value | Source |
|--------|-------|--------|
| AI Overviews reach | 1.5B users/month, 200+ countries | Google |
| AI Overviews query coverage | 50%+ of all queries | Industry data |
| Google AI Mode | Launched May 2025, 180+ countries, ZERO organic blue links | Google |
| AI-referred sessions growth | 527% (Jan–May 2025) | SparkToro |
| ChatGPT weekly active users | 900 million | OpenAI |
| Perplexity monthly queries | 500+ million | Perplexity |
| AI Overviews on local searches | Up to 68% | Whitespark Q2 2025 |
| AI-powered local packs | 1–2 businesses shown (32% fewer) | Sterling Sky |

---

## Part 1: GEO — Generative Engine Optimization

### GEO Score (0–100)

**Critical Insight: Brand Mentions > Backlinks for AI Visibility**

| Signal | Correlation with AI Citations |
|--------|------------------------------|
| YouTube mentions | ~0.737 (strongest) |
| Reddit mentions | High |
| Wikipedia presence | High |
| LinkedIn presence | Moderate |
| Domain Rating (backlinks) | ~0.266 (weak) |

Source: Ahrefs December 2025 study of 75,000 brands.

Only **11% of domains** are cited by both ChatGPT and Google AI Overviews for the same query — platform-specific optimization is essential.

---

### GEO Dimension 1: Citability Score (25%)

**Optimal passage length for AI citation: 134–167 words**

**Strong signals:**
- Clear, quotable sentences with specific facts/statistics
- Self-contained answer blocks (extractable without surrounding context)
- Direct answer in first 40–60 words of each section
- Claims attributed to specific named sources
- "X is..." or "X refers to..." definition patterns
- Unique data points not found on other pages
- Step-by-step numbered lists (strong AI extraction signal)

**Weak signals (flag):**
- Vague, general statements ("It's important to consider...")
- Opinions without evidence
- Buried conclusions after paragraphs of context
- No specific data points or statistics

### GEO Dimension 2: Structural Readability (20%)

**92% of AI Overview citations come from top-10 ranking pages** — traditional SEO still matters.
**47% come from pages ranking below position 5** — AI selection logic differs from organic ranking.

**Check for:**
- Clean H1 → H2 → H3 heading hierarchy
- Question-based headings (matches query patterns AI systems are trained on)
- Short paragraphs (2–4 sentences)
- Tables for comparative data (high AI extraction rate)
- Ordered/unordered lists for step-by-step or enumerable content
- FAQ sections with clear Q&A format

### GEO Dimension 3: Multi-Modal Content (15%)

Content with multi-modal elements sees **156% higher AI selection rates**.

**Check for:**
- Text + relevant images (labeled with descriptive alt text)
- Embedded video content
- Infographics and data charts
- Interactive tools or calculators
- Structured data supporting media objects

### GEO Dimension 4: Authority & Brand Signals (20%)

**Check for:**
- Named author byline with credentials
- Publication and last-updated dates
- Citations to primary sources (studies, official documentation, government data)
- Organization credentials and industry affiliations
- Expert quotes with full attribution
- Entity presence on Wikipedia and Wikidata
- Active Reddit, YouTube, LinkedIn presence
- "Best of" list placements (top AI visibility citation factor)

### GEO Dimension 5: Technical Accessibility (20%)

**AI crawlers do NOT execute JavaScript.** Server-side rendering is critical for AI visibility.

**Check for:**
- Server-side rendering (SSR) vs client-only content
- AI crawler access in robots.txt (GPTBot, PerplexityBot, ClaudeBot)
- `llms.txt` file presence and quality
- RSL 1.0 licensing terms
- HTTPS secure site (trust signal)

---

### llms.txt Standard

The `llms.txt` standard provides AI crawlers with structured content guidance.

**Location:** `{domain}/llms.txt`

**Recommended format:**
```
# [Site Name]
> [Brief 1-2 sentence description of site purpose and expertise]

## Key Pages
- [Page Title](url): [What an AI should know about this page]
- [Page Title](url): [Key facts, expertise, or data this page contains]

## Core Expertise
- [Topic 1]: [Brief description]
- [Topic 2]: [Brief description]

## Contact & Authority
- [Contact page URL]
- [About page URL]
- [Author credentials page URL]
```

**Assessment checklist:**
- [ ] `llms.txt` exists at root domain
- [ ] Key pages listed with accurate descriptions
- [ ] Site expertise and authority clearly stated
- [ ] Contact/authority information included
- [ ] Updated within last 6 months

### RSL 1.0 (Really Simple Licensing)

Machine-readable AI licensing terms. Backed by Reddit, Yahoo, Medium, Quora, Cloudflare, Akamai, Creative Commons (December 2025).

**Check for RSL implementation** — advise on appropriate licensing based on site goals (allow citation, restrict training, etc.)

---

### Platform-Specific Optimization

| Platform | Primary Citation Sources | Optimization Focus |
|----------|--------------------------|-------------------|
| **Google AI Overviews** | Top-10 ranking pages (92%) | Traditional SEO + passage optimization |
| **Google AI Mode** | Similar to AIO but conversational | Zero organic links — AI citation is the ONLY visibility |
| **ChatGPT** | Wikipedia (47.9%), Reddit (11.3%), Bing index | Entity presence, Bing optimization, community validation |
| **Perplexity** | Reddit (46.7%), Wikipedia | Community discussion presence |
| **Bing Copilot** | Bing index, authoritative sites | Bing SEO, IndexNow, Bing Places |

---

## Part 2: AEO — Answer Engine Optimization

### AEO Score (0–100)

AEO optimizes for featured snippets, People Also Ask (PAA) boxes, and voice search — where search engines extract a direct, concise answer.

---

### AEO Dimension 1: Featured Snippet Eligibility (30%)

**Types of featured snippets:**

| Type | Content Format | Optimal Length |
|------|---------------|----------------|
| Paragraph | Definition, explanation | 40–60 words |
| List (ordered) | Steps, processes | 4–8 items |
| List (unordered) | Options, examples | 4–8 items |
| Table | Comparisons, data | 3–5 columns |
| Video | How-to demonstrations | — |

**Check for:**
- [ ] Direct answer paragraph (40–60 words) immediately below a question-phrased heading
- [ ] "X is..." or "X means..." definition in first sentence of relevant sections
- [ ] Numbered step-by-step lists for process content
- [ ] Comparison tables with headers matching common query patterns
- [ ] Target question appears verbatim as H2 or H3 heading
- [ ] Answer appears before elaboration (answer-first structure)

### AEO Dimension 2: Structured Answer Formats (30%)

**Check for:**
- [ ] **FAQ schema** — implemented ONLY for government and healthcare authority sites (restricted Aug 2023 for commercial sites)
- [ ] **Question-phrased H2/H3** — "How does X work?", "What is Y?", "Why does Z happen?"
- [ ] **Numbered steps** for how-to and process content
- [ ] **Definition boxes** or callouts for key terms
- [ ] **Comparison tables** for "X vs Y" queries
- [ ] **Summary boxes** ("Key Takeaways") at top or bottom of long content

### AEO Dimension 3: People Also Ask (PAA) Coverage (20%)

**Check for:**
- [ ] Content addresses 5–10 related questions around the core topic
- [ ] Each related question answered in a concise paragraph (not just implied)
- [ ] Related questions identified from SERP PAA boxes for target keyword
- [ ] Questions embedded as H2/H3 headings, answers immediately follow

### AEO Dimension 4: Voice Search Readiness (20%)

**Check for:**
- [ ] Conversational, natural language phrasing in content
- [ ] Long-tail question coverage (who, what, when, where, why, how)
- [ ] Local signals (NAP, service area, hours) for local voice queries
- [ ] Concise answers to common questions (voice search prefers <30 words)
- [ ] `SpeakableSpecification` schema for voice-optimized sections (optional, limited support)

---

## Combined GEO + AEO Output

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ULTRA GEO + AEO AUDIT: [domain / page]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SCORES:
  GEO Readiness Score:  XX/100  [████████░░]
  AEO Score:            XX/100  [████████░░]

GEO BREAKDOWN:
  Citability:           [██████░░░░] XX/25
  Structural Readiness: [██████░░░░] XX/20
  Multi-Modal Content:  [██████░░░░] XX/15
  Authority Signals:    [██████░░░░] XX/20
  Technical Access:     [██████░░░░] XX/20

AEO BREAKDOWN:
  Featured Snippets:    [██████░░░░] XX/30
  Structured Formats:   [██████░░░░] XX/30
  PAA Coverage:         [██████░░░░] XX/20
  Voice Search:         [██████░░░░] XX/20

AI CRAWLER STATUS:
  GPTBot:         [Allowed / Blocked]
  PerplexityBot:  [Allowed / Blocked]
  ClaudeBot:      [Allowed / Blocked]
  OAI-SearchBot:  [Allowed / Blocked]

PLATFORM VISIBILITY:
  Google AI Overviews:  [Optimized / Needs Work / Blocked]
  Google AI Mode:       [Optimized / Needs Work]
  ChatGPT:              [Optimized / Needs Work]
  Perplexity:           [Optimized / Needs Work]
  Bing Copilot:         [Optimized / Needs Work]

BRAND MENTION SIGNALS:
  Wikipedia:   [Present / Absent]
  Reddit:      [Active / Absent]
  YouTube:     [Active / Absent]
  LinkedIn:    [Active / Absent]

INFRASTRUCTURE:
  llms.txt:    [Present / Absent / Needs Update]
  RSL 1.0:     [Implemented / Not Implemented]
  SSR:         [Yes / CSR / Unknown]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

TOP 5 GEO QUICK WINS:
1. Add "What is [topic]?" definition in first 60 words
2. Create 134–167 word self-contained answer blocks per section
3. Add question-based H2/H3 headings for top queries
4. Include specific statistics with source citations
5. Add publication/update date and author credentials

TOP 5 AEO QUICK WINS:
1. Restructure intro paragraph as direct 40–60 word answer
2. Convert process content to numbered steps
3. Add 5 PAA-matched question headings with concise answers
4. Create comparison table for "X vs Y" queries
5. Add Key Takeaways summary box at top of long content

MEDIUM EFFORT:
- Create /llms.txt file with key page descriptions
- Build entity presence on Reddit and YouTube
- Add SpeakableSpecification schema for key answer sections
- Claim and optimize Bing Places (powers ChatGPT)
- Implement RSL 1.0 licensing

HIGH IMPACT:
- Create original research/surveys (unique AI citation value)
- Build Wikipedia presence for brand and key authors
- Establish YouTube channel (strongest AI visibility correlation: 0.737)
- Get featured in "Best of [industry]" lists
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## DataForSEO Integration (Optional)
- `ai_optimization_chat_gpt_scraper` — check what ChatGPT returns for target queries
- `ai_opt_llm_ment_search` + `ai_opt_llm_ment_top_domains` — LLM mention tracking across AI platforms

## Error Handling

| Scenario | Action |
|----------|--------|
| URL unreachable | Report clearly, do not guess content |
| AI crawlers blocked | Report exactly which are blocked, provide specific robots.txt fixes |
| No llms.txt found | Note absence, provide ready-to-use template based on site content |
| No structured data | Provide specific schema recommendations for AI discoverability |
| JS-rendered content | Flag AI crawler limitation (AI bots don't execute JS) |
| No brand mentions detected | Provide step-by-step brand mention building strategy |

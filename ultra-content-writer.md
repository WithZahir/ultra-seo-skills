---
name: ultra-content-writer
description: >
  The ultimate SEO + GEO content creation skill combining write-content command + seo-content-writer
  + geo-content-optimizer from seo-geo-claude-skills. Writes fully optimized content with SEO structure,
  E-E-A-T signals, CORE-EEAT self-check, GEO citation optimization, and AEO featured snippet formatting.
  Produces ready-to-publish content with metadata, schema recommendations, and quality scores.
  Use when user says "write content", "create article", "write blog post", "content for [topic]",
  "write a guide", "create landing page content", "write about [topic]", or "SEO content".
user-invokable: true
argument-hint: "[topic] keyword=\"[target keyword]\" type=\"[content type]\" audience=\"[audience]\""
license: MIT
metadata:
  version: "1.0.0"
  category: seo
  sources: seo-geo-claude-skills write-content + seo-content-writer + geo-content-optimizer + claude-seo-main seo-content
---

# Ultra SEO + GEO Content Writer (2026)

## Supported Content Types

| Type | Min Words | Structure | Primary Goal |
|------|-----------|-----------|--------------|
| Blog post | 1,500 | Intro → Sections → Conclusion | Traffic + authority |
| How-to guide | 1,200 | Steps-based, numbered | Snippet + voice |
| Ultimate guide | 3,000+ | Comprehensive pillar | Topical authority |
| Comparison | 1,500 | Table-heavy, verdict | Commercial intent |
| Listicle | 1,200 | Numbered list format | Engagement + shares |
| Landing page | 800 | Problem → Solution → CTA | Conversions |
| Service page | 1,000 | Benefits + proof + CTA | Local/commercial |
| FAQ page | 1,000 | Q&A structured | AEO + snippet |

---

## Workflow (5 Steps)

### Step 1: Pre-Write Research

**SERP Analysis:**
- Identify top 5 ranking pages for target keyword
- Note: content format they use, word count range, angle/approach
- Identify gaps: what do they miss that your content will cover?
- Find featured snippet target: what format dominates (paragraph, list, table)?

**Intent Confirmation:**
- Informational → comprehensive guide format
- Commercial → comparison + verdict + recommendations
- Transactional → benefits-first, strong CTAs, trust signals
- Local → city-specific, NAP, service area details

**Keyword Map:**
- Primary keyword: [main target]
- Secondary keywords: [2–4 related terms]
- Semantic terms: [topic-relevant entities, concepts]
- Question targets: [3–5 PAA questions to answer]
- Featured snippet target: [specific query to target]

---

### Step 2: SEO Content Structure

**Title Formula (choose best fit):**
- Number: "X [Content Type] for [Audience] in [Year]"
- How-to: "How to [Achieve Outcome] (Even If [Common Objection])"
- Ultimate: "The Ultimate Guide to [Topic]: [Specific Benefit]"
- Comparison: "[Option A] vs [Option B]: [Deciding Factor]"
- Question: "Is [X] Worth It? [Honest Verdict] for [Audience]"

**Opening Paragraph (first 100 words):**
- Hook: stat, surprising fact, or direct pain point
- Primary keyword in first 50 words
- Preview what the reader will learn (answer-first)
- NO filler ("In this article, we will discuss...")

**Section Structure:**
- H2 headings for major sections (include secondary keywords)
- H3 headings for subsections (include semantic terms + questions)
- Question-formatted headings for PAA capture: "How Does X Work?", "What Is Y?"
- Short paragraphs: 2–4 sentences
- Bullet/numbered lists for multiple items
- Tables for comparisons, data, or structured information

**Featured Snippet Block (insert below a question H2/H3):**
```
[H3: Question in natural language?]

[40–60 word direct answer that fully resolves the question without needing context.
Include the primary keyword naturally. Be specific, not vague. This block should
be extractable on its own.]
```

**Closing Section:**
- Key takeaways / summary (5–7 bullet points)
- Clear next step CTA
- Related content links (internal linking)

---

### Step 3: E-E-A-T Signal Integration

Embed these signals throughout the content:

**Experience signals:**
- First-person examples: "When we audited 50 websites, we found..."
- Specific process documentation: "Here's exactly how we approach X"
- Named results: "This approach helped [Company] achieve X% improvement"
- Original data or unique observations

**Expertise signals:**
- Author attribution: name, credentials, relevant background
- Technical depth appropriate for audience
- Citations to primary sources (government, academic, industry reports)
- Accurate, verifiable claims only

**Authority signals:**
- Link to/cite authoritative external sources (open in new tab)
- Reference industry studies with specific dates and sources
- Quote named experts with proper attribution
- Mention relevant credentials or certifications

**Trust signals:**
- Publication date in content (not just meta)
- Last updated date (for revised content)
- Transparent author bio link
- Fact-checking notation for contentious claims

---

### Step 4: GEO Optimization Pass

After writing, apply GEO enhancements for AI citation readiness:

**Citability enhancements:**
- Rewrite vague statements as specific, quotable facts
- Add specific statistics with source citations
- Create 134–167 word self-contained answer blocks
- Ensure each H2 section begins with a direct answer (not context-building)

**Structural enhancements:**
- Verify question-based headings match common AI query patterns
- Add comparison tables where AI systems can extract structured data
- Ensure definitions follow "X is..." or "X refers to..." patterns
- Add "Key Facts" or "Quick Stats" callout box with bullet points

**Authority enhancements:**
- Verify all expert quotes include full name + credential + context
- Add "Why trust this?" note near author bio
- Link to primary sources (not secondary/tertiary interpretations)
- Add entity mentions (brand names, locations, products) with full context

**AI Platform Readiness:**
- Google AI Overviews: ensure content ranks organically (top 10) + passage-optimized
- ChatGPT: add entity clarity (full brand/person/product names), cite Wikipedia-trackable facts
- Perplexity: include Reddit-shareable angles, community discussion hooks
- Bing Copilot: IndexNow ping after publish, Bing-specific sitemap submission

---

### Step 5: AEO Optimization Pass

Ensure content is eligible for featured snippets and People Also Ask:

**Paragraph snippet (definition/explanation):**
- Find the H2/H3 closest to "What is X?" or "How does X work?"
- Ensure a 40–60 word direct answer immediately follows the heading
- Answer uses target keyword in first sentence

**List snippet (how-to/steps):**
- Use `<ol>` numbered lists for process content
- 4–8 steps is optimal
- Each step begins with an action verb: "Install...", "Configure...", "Test..."
- Step labels are descriptive (not "Step 1", "Step 2")

**Table snippet (comparison):**
- Clear column headers matching common comparison queries
- 3–5 columns maximum
- No merged cells
- First column = the comparison dimension

**PAA coverage:**
- Identify 5 People Also Ask questions for target keyword
- Each answered as a standalone H3 + 40–60 word paragraph
- Answers are self-contained (do not require reading full article)

---

## Final Content Quality Checklist

Before delivering, verify:

### SEO Checklist
- [ ] Primary keyword in title, H1, first 100 words, at least one H2
- [ ] No keyword stuffing (natural density 1–3%)
- [ ] Semantic terms and related keywords used throughout
- [ ] 3–5 internal links with descriptive anchor text
- [ ] 2–4 external links to authoritative sources
- [ ] Images have descriptive alt text with keywords
- [ ] Word count meets minimum for content type
- [ ] No duplicate content from other pages
- [ ] Featured snippet block present below question heading

### GEO Checklist
- [ ] 134–167 word self-contained answer blocks present
- [ ] Specific statistics with sources cited
- [ ] Question-based H2/H3 headings
- [ ] Definition patterns ("X is...") for key concepts
- [ ] Author credentials visible or linked
- [ ] Comparison tables for enumerable data

### E-E-A-T Checklist
- [ ] Author attribution with credentials
- [ ] Publication date included in content
- [ ] Primary source citations (not just secondary)
- [ ] First-person experience signals
- [ ] No vague, unsubstantiated claims

---

## Output Format

```markdown
# [Final Optimized Title]

**Meta Description**: "[description]" ([X] chars)
**Primary Keyword**: [keyword] | **Content Type**: [type]
**Target Audience**: [audience] | **Word Count**: ~[count]

---

[FULL WRITTEN CONTENT WITH ALL OPTIMIZATIONS APPLIED]

---

## SEO Metadata
| Element | Value |
|---------|-------|
| Title Tag | [optimized title] ([X] chars) |
| Meta Description | [description] ([X] chars) |
| URL Slug | /[recommended-slug] |
| Primary Keyword | [keyword] |
| Secondary Keywords | [list] |
| Featured Snippet Target | [query] |
| Word Count | [count] |

## CORE-EEAT Self-Check Scores
| Dimension | Score | Key Notes |
|-----------|-------|-----------|
| C — Contextual Clarity | X/10 | [notes] |
| O — Organization | X/10 | [notes] |
| R — Referenceability | X/10 | [notes] |
| E — Exclusivity | X/10 | [notes] |
| Experience (EEAT) | X/10 | [notes] |
| Expertise (EEAT) | X/10 | [notes] |
| Authority (EEAT) | X/10 | [notes] |
| Trust (EEAT) | X/10 | [notes] |
**GEO Score (CORE avg)**: X/10
**SEO Score (EEAT avg)**: X/10

## GEO Optimization Checklist
| Factor | Score (1–10) | Notes |
|--------|-------------|-------|
| Self-contained answer blocks | X/10 | |
| Quotable statements with data | X/10 | |
| Factual density + citations | X/10 | |
| Question-based headings | X/10 | |
| Authority signals | X/10 | |
**GEO Readiness**: X/10

## Schema Recommendations
[JSON-LD blocks ready to implement for this content type]

## Publishing Checklist
[ ] Upload to CMS with exact metadata above
[ ] Add featured image (1200×630px) with descriptive alt text
[ ] Add author bio with credentials
[ ] Set publication date
[ ] Submit URL to Google Search Console
[ ] Ping IndexNow for Bing indexing
[ ] Add internal links FROM related pages TO this new content
[ ] Share to social channels with OG image preview
```

## Tips
- Specify content type explicitly — affects CORE-EEAT weight profiles and structure
- Provide target audience for tone calibration (expert vs beginner)
- Run `ultra-keyword-strategy` first for competitive keyword analysis
- After publishing, run `ultra-onpage-meta` to verify on-page optimization
- Run `ultra-content-eeat` on published content after 30 days for quality verification

---
name: ultra-local-seo
description: >
  The ultimate local SEO skill combining seo-local + seo-maps + local signals from SEO-GEO-AEO.
  Covers GBP optimization, NAP consistency, citation health, review signals, local schema,
  location page quality, multi-location SEO, AI visibility for local, and industry-specific
  recommendations across 6 verticals (restaurant, healthcare, legal, home services, real estate, auto).
  Use when user says "local SEO", "Google Business Profile", "GBP", "map pack", "local pack",
  "citations", "NAP", "local rankings", "service area", or "multi-location".
user-invokable: true
argument-hint: "[url or business name] [city] [industry]"
license: MIT
metadata:
  version: "1.0.0"
  category: seo
  sources: claude-seo-main seo-local v1.9.0 + seo-maps v1.9.0 + SEO-GEO-AEO local signals
---

# Ultra Local SEO Analysis (March 2026)

## Key Statistics (2026)

| Metric | Value | Source |
|--------|-------|--------|
| GBP signals share of local pack weight | 32% | Whitespark 2026 |
| Proximity share of ranking variance | 55.2% | Search Atlas ML |
| Review signals weight (up from 16%) | ~20% | Whitespark 2026 |
| Local searches across all Google searches | 46% | Industry data |
| Mobile "near me" → visit within 24h | 76% | Google confirmed |
| ChatGPT/AI for local recommendations | 45% (up from 6%) | BrightLocal LCRS 2026 |
| ChatGPT local conversion rate | 15.9% | Seer Interactive |
| Google organic local conversion rate | 1.76% | Seer Interactive |
| Local pack ads growth (Jan 2025 → Jan 2026) | 1% → 22% | Sterling Sky |
| AI Overviews on local searches | Up to 68% | Whitespark Q2 2025 |

---

## Step 1: Business Type Detection

Identify before analysis — determines which checks apply:

### Brick-and-Mortar
Signals: physical street address in footer/content, Google Maps embed, "Located at", "Visit us"
Checks: Full NAP audit + map verification + address schema

### Service Area Business (SAB)
Signals: no visible address, "serving [city/region]", "we come to you", "mobile [service]"
Checks: `areaServed` schema (not `address.streetAddress`), service area pages

### Hybrid
Signals: both physical address AND service area language
Checks: Full NAP + SAB service area pages

### E-commerce (local pickup)
Signals: store locations page, "pickup available", local inventory
Checks: Store locator + location-specific pages

---

## Step 2: Industry Vertical Detection

| Vertical | Key Detection Signals | Industry Schema |
|----------|----------------------|-----------------|
| **Restaurant** | /menu, reservations, cuisine, "dine-in", "takeout" | `Restaurant` + `Menu` + `MenuSection` |
| **Healthcare** | insurance, patients, NPI, "Dr.", HIPAA notice | `MedicalClinic` / `Physician` + `MedicalSpecialty` |
| **Legal** | attorney, bar admission, practice areas, "free consultation" | `LegalService` + `Person` (attorney) |
| **Home Services** | service area, "free estimate", licensed/bonded, "24/7 emergency" | LocalBusiness subtype + `areaServed` |
| **Real Estate** | listings, MLS, agent bio, "open house", brokerage | `RealEstateAgent` + `Person` |
| **Automotive** | inventory, VIN, test drive, dealership, service dept | `AutoDealer` + `Car` + `Offer` |

---

## Section 1: Google Business Profile Signals (25%)

Primary category = **#1 local pack factor** (Whitespark 2026, score: 193).
Incorrect primary category = **#1 negative factor** (score: 176).

**Check for:**
- [ ] GBP embed or reference detectable on page (Maps iframe, place ID, reviews widget)
- [ ] Primary category signals align with business type
- [ ] Secondary categories (optimal: 4 additional, per BrightLocal)
- [ ] GBP posts presence (triggers Post Justifications in map pack)
- [ ] Photos/video evidence on site (45% more direction requests with photos)
- [ ] **Q&A content** — GBP removed Q&A December 2025 (replaced by Ask Maps Gemini AI). Recreate Q&A as FAQ sections on website. No export was available.
- [ ] **Google Verified badge** eligibility (replaced Guaranteed/Screened badges, October 2025)
- [ ] **GBP link strategy** — do NOT link to strongest website page (Sterling Sky Diversity Update — risks suppressing organic rankings). Link to a supporting page instead.
- [ ] Business hours visible on page (open-at-search-time ranking factor #5)

**Key 2026 Warnings:**
- Local pack ads grew from 1% → 22% of map pack results (Sterling Sky). Organic visibility increasingly squeezed.
- AI-powered local packs (mobile, US) now show only 1–2 businesses vs previous 3 (32% fewer shown).

---

## Section 2: Reviews & Reputation (20%)

**Review velocity matters more than total count.** The **18-day rule** (Sterling Sky): rankings cliff if no new reviews for 3 consecutive weeks.

**Check for:**
- [ ] Total review count (magic threshold: 10+ reviews, Sterling Sky)
- [ ] Star rating (68% of consumers only use 4.0+, 31% only use 4.5+, BrightLocal 2026)
- [ ] Review recency (74% of consumers only consider reviews from last 3 months)
- [ ] `aggregateRating` in schema: `ratingValue`, `reviewCount`, `bestRating`
- [ ] Third-party review presence (consumers use average of 6 review sites)
- [ ] Owner response patterns (88% would use business that responds)
- [ ] Multi-platform presence: Google + Yelp + BBB + industry-specific platforms

**Legal Compliance Checks:**
- [ ] No review gating (pre-screening satisfaction before review platform) — prohibited by Google + FTC ($53,088/violation)
- [ ] Healthcare: HIPAA prohibits confirming/denying reviewer is a patient in responses
- [ ] Legal: attorney-client privilege in review responses

---

## Section 3: Local On-Page SEO (20%)

**Dedicated service pages = #1 local organic factor AND #2 AI visibility factor** (Whitespark 2026).

**Check for:**
- [ ] Title tag contains city + service keywords
- [ ] H1 tag with local intent (city + service)
- [ ] NAP (Name, Address, Phone) visible in page HTML (footer, contact, header)
- [ ] Dedicated page for each core service (not all services on one page)
- [ ] Click-to-call button (`tel:` link) above the fold
- [ ] Contact form above the fold
- [ ] Embedded Google Map (geographic signal, not direct ranking factor — lazy-load for speed)
- [ ] Internal linking: hub-and-spoke, every key page within 3 clicks of homepage
- [ ] 2–5 contextual internal links per 1,000 words

**Location Page Quality (Multi-Location Sites):**
- [ ] **>60–70% unique content per location page** (industry consensus minimum)
- [ ] **Swap test**: if you can swap the city name and the content still makes sense, it's a doorway page (RicketyRoo method). HVAC company lost 80% rankings + 63% traffic in March 2024 Core Update for this pattern.
- [ ] Local photos, area-specific testimonials, local FAQs
- [ ] Store locator with individual crawlable URLs (SSR/SSG preferred over CSR)
- [ ] Subdirectory URL structure: `domain.com/locations/city-name/` (50%+ traffic lift vs subdomain, Bruce Clay)

---

## Section 4: NAP Consistency & Citations (15%)

**Citations are declining for traditional pack rankings but 3 of top 5 AI visibility factors are citation-related** (Whitespark 2026).

**NAP Extraction:**
Extract Name, Address, Phone from:
1. Visible page HTML (footer, contact page)
2. LocalBusiness JSON-LD schema
3. Any visible GBP data or embeds

Flag ANY discrepancy between these three sources.

**Citation Tier Audit:**

| Tier | Directories | Priority |
|------|------------|---------|
| Tier 1 | Google Business Profile, Apple Business Connect, Bing Places, Yelp, Facebook | Critical |
| Tier 2 | BBB, Yellow Pages, Foursquare, Angi, HomeAdvisor | High |
| Tier 3 | Industry-specific directories | Medium |
| Data Aggregators | Data Axle, Foursquare, Neustar/TransUnion | High (downstream distribution) |

**2026 Platform Alerts:**
- **Apple Business Connect**: Usage doubled to 27% (BrightLocal 2026) — claim immediately
- **Bing Places**: Powers ChatGPT, Copilot, and Alexa — critical for AI local visibility
- Google's July 2025 documentation removed "directories" from prominence definition

---

## Section 5: Local Schema Markup (10%)

Schema is NOT a direct ranking factor (John Mueller confirmed). Enables rich results (+43% CTR, Webstix).

**Check for:**
- [ ] LocalBusiness schema with correct industry subtype
- [ ] `name`, `address` (PostalAddress) — required
- [ ] `geo` with minimum 5 decimal places (Confirmed requirement)
- [ ] `openingHoursSpecification` (not deprecated `openingHours`)
- [ ] `telephone`, `url`, `priceRange` (<100 chars)
- [ ] `aggregateRating` with `ratingValue`, `reviewCount`, `bestRating`
- [ ] `image` — high-quality business photo URL
- [ ] SAB: `areaServed` with named service cities

**Industry Subtype Mapping:**

| Industry | Correct Type | Never Use |
|----------|-------------|-----------|
| Restaurant | `Restaurant` | Generic `LocalBusiness` |
| Legal | `LegalService` | Deprecated `Attorney` |
| Auto | `AutoDealer` | Deprecated `VehicleListing` |
| Healthcare | `MedicalClinic` / `Hospital` / `Dentist` | Generic `MedicalBusiness` |
| Home Services | `HomeAndConstructionBusiness` subtype | Generic `LocalBusiness` |

**Multi-location:** Each location page gets its own LocalBusiness with unique `@id`, linked via `branchOf` to the Organization on homepage.

---

## Section 6: Local Links & Authority Signals (10%)

Links = ~26% of local organic ranking (Whitespark 2026). **"Best of" list placements = #1 AI visibility citation factor.**

**Check for:**
- [ ] Chamber of Commerce mention or link (~80% more consumer visits, GlueUp)
- [ ] BBB accreditation badge (Google uses BBB for business verification)
- [ ] Local news/press mentions
- [ ] Community involvement (sponsorships, local events)
- [ ] "Best of" list placements (top AI visibility factor)
- [ ] Digital PR signals (66.2% of PR practitioners now track AI citations as KPI)
- [ ] Brand mentions: 3× more strongly correlated with AI visibility than backlinks (Ahrefs)
- [ ] Target link velocity: 5–10 quality local links/month for small businesses

---

## AI Search Impact on Local (2026)

**Local-specific AI facts:**
- ChatGPT does NOT access GBP directly — sources from Bing index, Yelp, TripAdvisor, BBB, Reddit
- Bing Places optimization is critical for ChatGPT/Copilot/Alexa visibility
- 3 of top 5 AI visibility factors are citation-related (Whitespark 2026)
- ChatGPT converts at 15.9% vs Google organic at 1.76% (Seer Interactive) — massive opportunity

**Platforms ChatGPT sources for local:**
- Bing Places (primary)
- Yelp
- TripAdvisor
- BBB
- Reddit local discussions
- Facebook business pages

---

## Output Format

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ULTRA LOCAL SEO ANALYSIS: [Business / Domain]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

LOCAL SEO SCORE: XX/100  [████████░░]
BUSINESS TYPE: [Brick-and-Mortar / SAB / Hybrid]
INDUSTRY VERTICAL: [Detected vertical]

DIMENSION SCORES:
  GBP Signals:           [██████░░░░] XX/25
  Reviews & Reputation:  [██████░░░░] XX/20
  Local On-Page SEO:     [██████░░░░] XX/20
  NAP & Citations:       [██████░░░░] XX/15
  Local Schema:          [██████░░░░] XX/10
  Local Authority:       [██████░░░░] XX/10

NAP CONSISTENCY:
  Page HTML:  [Name] | [Address] | [Phone]
  Schema:     [Name] | [Address] | [Phone]
  Discrepancies: [None / List discrepancies]

REVIEW HEALTH:
  Rating: X.X/5 | Count: X | Last Review: [date]
  Velocity: [Healthy / Warning: last review >18 days]
  Platforms: [Google / Yelp / BBB / others]

CITATION STATUS:
  GBP: [Claimed / Unclaimed / Needs Optimization]
  Apple Business Connect: [Claimed / Unclaimed]
  Bing Places: [Claimed / Unclaimed — CRITICAL for AI]
  Yelp: [Present / Absent]
  BBB: [Accredited / Present / Absent]

AI LOCAL VISIBILITY:
  ChatGPT Sources: [Bing / Yelp / TripAdvisor / BBB status]
  Local AI Pack Visibility: [Optimized / Needs Work]

TOP 10 PRIORITIZED ACTIONS:
  CRITICAL: ...
  HIGH:     ...
  MEDIUM:   ...
  QUICK WINS: ...

LIMITATIONS:
[What this analysis could NOT assess: geo-grid ranking, DA,
comprehensive backlinks, GBP Insights data, real-time local pack position]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## DataForSEO Integration (Optional)
- `local_business_data` — live GBP data extraction
- `google_local_pack_serp` — real-time local pack positions
- `business_listings` — automated citation auditing

## Error Handling

| Scenario | Action |
|----------|--------|
| URL unreachable | Report clearly, offer to analyze provided business details instead |
| No local signals on page | Report absence, ask user to confirm local business type |
| NAP not in HTML | Check schema and meta tags; if absent, flag Critical |
| Industry vertical unclear | Present top 2 detected verticals, ask user to confirm |
| Multi-location with 50+ pages | WARNING at 30+ pages (enforce 60%+ unique); HARD STOP at 50+ (require user justification) |

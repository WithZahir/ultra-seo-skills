---
name: ultra-schema
description: >
  The ultimate structured data skill combining seo-schema + generate-schema command + schema signals
  from SEO-GEO-AEO skill. Detects, validates, and generates Schema.org JSON-LD for all active types.
  Covers all active/restricted/deprecated types as of Feb 2026, December 2025 JS SEO guidance,
  and AI-specific schema for GEO/AEO visibility. Ready-to-paste JSON-LD output.
  Use when user says "schema", "structured data", "rich results", "JSON-LD", "markup",
  "schema validation", or "schema generation".
user-invokable: true
argument-hint: "[url or page type]"
license: MIT
metadata:
  version: "1.0.0"
  category: seo
  sources: claude-seo-main seo-schema v1.9.0 + seo-geo-claude-skills generate-schema + SEO-GEO-AEO
---

# Ultra Schema / Structured Data Audit & Generator (Feb 2026)

## Step 1: Detection

Scan for all structured data formats:
1. **JSON-LD** — `<script type="application/ld+json">` blocks (Google's stated preference)
2. **Microdata** — `itemscope`, `itemtype`, `itemprop` attributes in HTML
3. **RDFa** — `typeof`, `property` attributes

For each block found:
- Extract `@type` (handle `@graph` wrappers correctly — not malformed)
- List all properties present
- Identify format and location (head vs body, server-rendered vs JS-injected)

> **December 2025 Critical Guidance:** Structured data injected via JavaScript may face delayed processing by Google. For time-sensitive markup (Product, Offer, Article), always serve JSON-LD in the initial server-rendered HTML response. JS-injected structured data is valid but may take days–weeks to be processed.

---

## Step 2: Schema Type Status Reference (Feb 2026)

### ACTIVE — Recommend Freely
| Type | Use Case | Required Properties |
|------|----------|-------------------|
| `Organization` | All sites — brand entity | name, url, logo |
| `WebSite` | All sites — sitelinks searchbox | name, url |
| `WebPage` | All pages | name, url |
| `LocalBusiness` + subtypes | Physical/service businesses | name, address |
| `Product` | Product pages | name, description, offers |
| `ProductGroup` | Product variants | name, hasVariant |
| `Offer` | Pricing and availability | price, priceCurrency, availability |
| `Article` / `BlogPosting` | Blog and news content | headline, author, datePublished |
| `NewsArticle` | News publishers | headline, author, datePublished |
| `Person` / `ProfilePage` | Author bios | name |
| `BreadcrumbList` | All multi-level sites | itemListElement |
| `Review` / `AggregateRating` | Reviews and star ratings | reviewRating, author |
| `VideoObject` | Video content | name, description, thumbnailUrl, uploadDate |
| `ImageObject` | Key images | url, width, height |
| `Event` | Events | name, startDate, location |
| `JobPosting` | Job listings | title, datePosted, hiringOrganization |
| `Course` | Educational courses | name, provider |
| `Service` | Service descriptions | name, provider |
| `SoftwareApplication` / `WebApplication` | Apps and SaaS | name, operatingSystem, applicationCategory |
| `DiscussionForumPosting` | Forum/community content | headline, author |

### RESTRICTED — Specific Sites Only
| Type | Restriction | Notes |
|------|-------------|-------|
| `FAQ` | **ONLY government and healthcare authority sites** | Restricted August 2023 for commercial/general sites — do NOT use on commercial sites |
| `SpeakableSpecification` | Limited support | Voice search optimization, limited search engine adoption |

### DEPRECATED — Never Recommend
| Type | Retired | Reason |
|------|---------|--------|
| `HowTo` | September 2023 | Rich results removed by Google |
| `SpecialAnnouncement` | July 31, 2025 | Deprecated |
| `CourseInfo` | June 2025 | Retired |
| `EstimatedSalary` | June 2025 | Retired |
| `LearningVideo` | June 2025 | Retired |
| `ClaimReview` | June 2025 | Retired from rich results |
| `VehicleListing` | June 2025 | Retired from rich results |
| `Practice Problem` | Late 2025 | Retired from rich results |
| `Dataset` | Late 2025 | Retired from rich results |

---

## Step 3: Validation Rules

Check every detected schema block against:

### Universal Checks
- [ ] `@context` set to `"https://schema.org"` (not http)
- [ ] `@type` is a valid, non-deprecated Schema.org type
- [ ] No placeholder text (e.g., "Your Business Name Here")
- [ ] No relative URLs — all URLs must be absolute (`https://...`)
- [ ] Valid ISO 8601 date formats (`YYYY-MM-DD` or `YYYY-MM-DDThh:mm:ss`)
- [ ] No circular references
- [ ] Valid JSON syntax (properly closed brackets, no trailing commas)

### Type-Specific Required Properties

**Organization:**
- `name` (required)
- `url` (required)
- `logo` → ImageObject with `url`, `width`, `height`
- `sameAs` array (LinkedIn, Twitter/X, Facebook, YouTube, Wikipedia)

**LocalBusiness:**
- `name`, `address` → PostalAddress (required)
- `@type` must be correct industry subtype (not generic `LocalBusiness` if more specific exists)
- `geo` → GeoCoordinates with 5+ decimal places
- `telephone` in `+1-XXX-XXX-XXXX` format
- `openingHoursSpecification` (not deprecated `openingHours`)
- `aggregateRating` → `ratingValue`, `reviewCount`, `bestRating`

**Product:**
- `name`, `description` (required)
- `offers` → Offer with `price`, `priceCurrency`, `availability`
- `image` (recommended)
- `aggregateRating` (recommended)
- `brand` → Organization or Brand
- Serve in server-rendered HTML (not JS-injected) for time-sensitive pricing

**Article/BlogPosting:**
- `headline` ≤ 110 characters (required)
- `author` → Person with `name` (required)
- `datePublished` (required)
- `dateModified` (recommended)
- `image` → ImageObject (required for rich results)
- `publisher` → Organization with `logo`

**BreadcrumbList:**
- `itemListElement` array of ListItem (required)
- Each ListItem: `position`, `name`, `item` (URL)
- Matches visible breadcrumb on page

---

## Step 4: Generation Templates

### Organization (All Sites — Always Implement)
```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "[Company Name]",
  "url": "[https://domain.com]",
  "logo": {
    "@type": "ImageObject",
    "url": "[https://domain.com/logo.png]",
    "width": 300,
    "height": 100
  },
  "description": "[Company description 1-2 sentences]",
  "telephone": "[+1-XXX-XXX-XXXX]",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "[Street Address]",
    "addressLocality": "[City]",
    "addressRegion": "[State/Region]",
    "postalCode": "[ZIP]",
    "addressCountry": "[US]"
  },
  "sameAs": [
    "[https://linkedin.com/company/...]",
    "[https://twitter.com/...]",
    "[https://facebook.com/...]",
    "[https://youtube.com/...]"
  ]
}
```

### LocalBusiness (Brick-and-Mortar / SAB)
```json
{
  "@context": "https://schema.org",
  "@type": "[LocalBusiness subtype — e.g., Restaurant, MedicalClinic, LegalService]",
  "@id": "[https://domain.com/#business]",
  "name": "[Business Name]",
  "url": "[https://domain.com]",
  "telephone": "[+1-XXX-XXX-XXXX]",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "[Street]",
    "addressLocality": "[City]",
    "addressRegion": "[State]",
    "postalCode": "[ZIP]",
    "addressCountry": "US"
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": XX.XXXXX,
    "longitude": -XX.XXXXX
  },
  "openingHoursSpecification": [
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": ["Monday","Tuesday","Wednesday","Thursday","Friday"],
      "opens": "09:00",
      "closes": "17:00"
    }
  ],
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.8",
    "reviewCount": "127",
    "bestRating": "5"
  },
  "priceRange": "$$"
}
```

### Article / BlogPosting
```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "[Title ≤ 110 chars]",
  "description": "[Meta description]",
  "image": {
    "@type": "ImageObject",
    "url": "[https://domain.com/image.jpg]",
    "width": 1200,
    "height": 630
  },
  "author": {
    "@type": "Person",
    "name": "[Author Name]",
    "url": "[https://domain.com/author/name]",
    "sameAs": ["[https://linkedin.com/in/author]"]
  },
  "publisher": {
    "@type": "Organization",
    "name": "[Publisher Name]",
    "logo": {
      "@type": "ImageObject",
      "url": "[https://domain.com/logo.png]"
    }
  },
  "datePublished": "YYYY-MM-DD",
  "dateModified": "YYYY-MM-DD",
  "mainEntityOfPage": {
    "@type": "WebPage",
    "@id": "[https://domain.com/article-url]"
  }
}
```

### Product
```json
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "[Product Name]",
  "description": "[Product description]",
  "image": "[https://domain.com/product-image.jpg]",
  "brand": {
    "@type": "Brand",
    "name": "[Brand Name]"
  },
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.5",
    "reviewCount": "89",
    "bestRating": "5"
  },
  "offers": {
    "@type": "Offer",
    "url": "[https://domain.com/product]",
    "priceCurrency": "USD",
    "price": "29.99",
    "availability": "https://schema.org/InStock",
    "priceValidUntil": "YYYY-MM-DD"
  }
}
```

### BreadcrumbList
```json
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {"@type": "ListItem", "position": 1, "name": "Home", "item": "https://domain.com"},
    {"@type": "ListItem", "position": 2, "name": "[Category]", "item": "https://domain.com/category"},
    {"@type": "ListItem", "position": 3, "name": "[Page Title]", "item": "https://domain.com/category/page"}
  ]
}
```

---

## Step 5: AI-Specific Schema for GEO/AEO

### Person Schema (Author Credibility — Boosts AI Citations)
```json
{
  "@context": "https://schema.org",
  "@type": "Person",
  "name": "[Author Name]",
  "jobTitle": "[Job Title]",
  "description": "[Credentials and expertise summary]",
  "url": "[https://domain.com/author/name]",
  "image": "[https://domain.com/author-photo.jpg]",
  "sameAs": [
    "[https://linkedin.com/in/...]",
    "[https://twitter.com/...]",
    "[https://en.wikipedia.org/wiki/...]"
  ],
  "worksFor": {
    "@type": "Organization",
    "name": "[Organization]"
  }
}
```

### WebSite (Sitelinks Searchbox)
```json
{
  "@context": "https://schema.org",
  "@type": "WebSite",
  "name": "[Site Name]",
  "url": "https://domain.com",
  "potentialAction": {
    "@type": "SearchAction",
    "target": {
      "@type": "EntryPoint",
      "urlTemplate": "https://domain.com/search?q={search_term_string}"
    },
    "query-input": "required name=search_term_string"
  }
}
```

---

## Output Format

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ULTRA SCHEMA AUDIT: [domain / page]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SCHEMA DETECTED:
[List each schema type found with format: Type | Format | Status | Location]

VALIDATION RESULTS:
| Schema | Type | Status | Issues |
|--------|------|--------|--------|
| ...    | ...  | ✅/⚠️/❌ | ...  |

DEPRECATED TYPES DETECTED: [list with retirement dates]

MISSING OPPORTUNITIES:
[Page type-appropriate schema types not yet implemented]

GENERATED JSON-LD:
[Ready-to-paste JSON-LD blocks for each recommended type]

IMPLEMENTATION PRIORITY:
  Critical: [Types with validation errors blocking rich results]
  High:     [Missing types with rich result potential]
  Medium:   [Optimization improvements]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Error Handling

| Scenario | Action |
|----------|--------|
| URL unreachable | Report error, offer generation mode with user-provided page details |
| No schema found | Report absence, recommend types based on page content analysis, generate templates |
| Invalid JSON-LD | Report specific syntax errors (line/position), provide corrected output |
| Deprecated type detected | Flag with retirement date, recommend current replacement or removal |
| `@graph` wrapper | Recognize as valid JSON-LD (not malformed), parse all nested types |
| JS-injected schema | Flag delayed processing risk, recommend moving to server-rendered HTML |

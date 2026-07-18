---
name: seo-preflight
description: Add and validate SEO metadata, Open Graph tags, Twitter Cards, and JSON-LD for static HTML sites. Generates OG image prompts with proper specs.
use_when: User is preparing a static site for launch, fixing social preview issues, adding SEO metadata, or needs OG image prompts with correct dimensions.
user-invocable: true
---

<objective>
Ensure static HTML sites have complete SEO metadata for search engines and social platforms. Validates existing tags, adds missing ones, checks OG image requirements, and generates OG image prompts (routed through the `/art` skill) with proper OG specifications.
</objective>

<quick_start>
1. Read the HTML file (usually index.html)
2. Audit existing meta tags against requirements
3. Add missing SEO, OG, Twitter, and JSON-LD tags
4. Validate OG image requirements
5. Generate the OG image (1200×630) with your image tool of choice if one's needed
6. Output checklist with pass/fail status
</quick_start>

<meta_tag_requirements>

## Core SEO Tags (Required)

| Tag | Purpose | Optimal Length |
|-----|---------|----------------|
| `<title>` | Page title, search results headline | 50-60 chars |
| `<meta name="description">` | Search result snippet | 150-160 chars |
| `<meta name="robots">` | Crawl instructions | `index, follow` |
| `<link rel="canonical">` | Prevent duplicate content | Full URL |

## Optional SEO Tags

| Tag | Purpose |
|-----|---------|
| `<meta name="keywords">` | Topic hints (low SEO value, still useful) |
| `<meta name="author">` | Content attribution |
| `<html lang="en">` | Language declaration |

</meta_tag_requirements>

<open_graph_requirements>

## Open Graph Tags (Required for Social Sharing)

| Tag | Purpose | Requirements |
|-----|---------|--------------|
| `og:type` | Content type | `website`, `article`, `profile` |
| `og:url` | Canonical URL | Full URL with https |
| `og:title` | Social headline | 50-60 chars optimal |
| `og:description` | Social preview text | 100-150 chars |
| `og:image` | Preview image | Full URL, 1200×630px |
| `og:image:width` | Image width | `1200` |
| `og:image:height` | Image height | `630` |
| `og:site_name` | Site/brand name | Short name |
| `og:locale` | Language/region | `en_US`, `en_GB`, etc. |

## Example

```html
<meta property="og:type" content="website">
<meta property="og:url" content="https://example.com/">
<meta property="og:title" content="Site Name — Compelling Tagline Here">
<meta property="og:description" content="Clear value proposition in 100-150 characters.">
<meta property="og:image" content="https://example.com/og-image.png">
<meta property="og:image:width" content="1200">
<meta property="og:image:height" content="630">
<meta property="og:site_name" content="Site Name">
<meta property="og:locale" content="en_US">
```

</open_graph_requirements>

<twitter_card_requirements>

## Twitter Card Tags (Required)

| Tag | Purpose | Values |
|-----|---------|--------|
| `twitter:card` | Card type | `summary_large_image` (recommended) |
| `twitter:url` | Page URL | Full URL |
| `twitter:title` | Tweet headline | 50-60 chars |
| `twitter:description` | Tweet preview | 100-150 chars |
| `twitter:image` | Preview image | Same as og:image |
| `twitter:creator` | Author handle | `@username` (optional) |

## Example

```html
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:url" content="https://example.com/">
<meta name="twitter:title" content="Site Name — Compelling Tagline Here">
<meta name="twitter:description" content="Clear value proposition in 100-150 characters.">
<meta name="twitter:image" content="https://example.com/og-image.png">
<meta name="twitter:creator" content="@username">
```

</twitter_card_requirements>

<json_ld_requirements>

## JSON-LD Structured Data

Enables rich snippets in search results. Place in `<head>` or end of `<body>`.

### WebSite Schema (for homepages)

```html
<script type="application/ld+json">
{
    "@context": "https://schema.org",
    "@type": "WebSite",
    "name": "Site Name",
    "alternateName": "Optional Alternate Name",
    "url": "https://example.com/",
    "description": "Site description here.",
    "author": {
        "@type": "Person",
        "name": "Author Name",
        "url": "https://authorsite.com"
    }
}
</script>
```

### Article Schema (for blog posts)

```html
<script type="application/ld+json">
{
    "@context": "https://schema.org",
    "@type": "Article",
    "headline": "Article Title",
    "description": "Article description",
    "image": "https://example.com/article-image.png",
    "author": {
        "@type": "Person",
        "name": "Author Name"
    },
    "publisher": {
        "@type": "Organization",
        "name": "Site Name"
    },
    "datePublished": "2025-01-01",
    "dateModified": "2025-01-01"
}
</script>
```

</json_ld_requirements>

<favicon_requirements>

## Favicon & App Icons

| File | Size | Purpose |
|------|------|---------|
| `favicon-16x16.png` | 16×16 | Browser tab (standard) |
| `favicon-32x32.png` | 32×32 | Browser tab (retina) |
| `apple-touch-icon.png` | 180×180 | iOS home screen |
| `favicon.ico` | Multi-size | Legacy browsers (optional) |

### HTML Tags

```html
<link rel="icon" type="image/png" sizes="32x32" href="/favicon-32x32.png">
<link rel="icon" type="image/png" sizes="16x16" href="/favicon-16x16.png">
<link rel="apple-touch-icon" sizes="180x180" href="/apple-touch-icon.png">
<meta name="theme-color" content="#1B9AAA">
```

### Generation Tool

Use [realfavicongenerator.net](https://realfavicongenerator.net/) to generate all sizes from one source image.

</favicon_requirements>

<og_image_requirements>

## OG Image Best Practices

### Dimensions
- **Size:** 1200×630px (1.91:1 ratio)
- **Safe zone:** Keep important content within 1080×560px center
- **File size:** Under 1MB, ideally under 300KB
- **Format:** PNG or JPG

### Content Requirements (for optimal social performance)

| Element | Requirement | Rationale |
|---------|-------------|-----------|
| **Clear headline** | Large, readable text | Visible at thumbnail size |
| **Call-to-action** | Optional but recommended | "Learn more →", "Explore at..." |
| **Brand element** | Logo or brand colors | Recognition |
| **Visual interest** | Not just text | Stops the scroll |

### Common Issues (from opengraph.xyz)

| Issue | Fix |
|-------|-----|
| "Missing headline in image" | Add large text overlay |
| "Missing call-to-action" | Add subtle CTA text |
| "Title too short" | Expand to 50-60 characters |
| "Image too small" | Must be 1200×630 minimum |
| "Image not found" | Check URL is absolute and accessible |

### Testing Tools

- [opengraph.xyz](https://www.opengraph.xyz) - Visual preview + recommendations
- [cards-dev.twitter.com/validator](https://cards-dev.twitter.com/validator) - Twitter card preview
- [developers.facebook.com/tools/debug](https://developers.facebook.com/tools/debug) - Facebook debugger

</og_image_requirements>

<og_image_prompt_generation>

## OG Image Prompts

Generate the prompt below, then create the image with your image tool of choice at 1200×630 (see the OG image section). The prompt MUST account for:

1. **Text overlay space** - Leave room for headline/CTA
2. **1.91:1 aspect ratio** - Target 1200×630 (close enough)
3. **Simplicity** - Works at thumbnail size
4. **Brand colors** - Match site palette

### Prompt Template

```
[style] [subject with composition note], [brand colors],
flat design style, clean composition,
large empty space on [left/right] for text overlay,
minimal detail, works at small size
```

### Example (for tech/AI site)

```
mid-century modern illustration, stylized neural network brain
composed of geometric nodes and connecting lines,
teal orange cream color palette, flat vector art,
clean minimalist composition, large empty space on right side
for text overlay, retro-futuristic poster style
```

### Favicon Prompt Template

Favicons need extreme simplicity:

```
[style] icon design, simple geometric [symbol],
minimal [2-3] shapes only, solid [primary color] on [background],
flat vector icon, ultra minimal, bold shapes,
works at 16px size
```

</og_image_prompt_generation>

<process>

## Audit Process

**Step 1: Read HTML file**
- Locate `<head>` section
- Extract all existing meta tags

**Step 2: Check SEO basics**
- [ ] `<title>` exists and is 50-60 chars
- [ ] `<meta name="description">` exists and is 150-160 chars
- [ ] `<meta name="robots">` set appropriately
- [ ] `<link rel="canonical">` points to correct URL
- [ ] `<html lang="...">` attribute set

**Step 3: Check Open Graph**
- [ ] All required og: tags present
- [ ] og:title is 50-60 chars
- [ ] og:description is 100-150 chars
- [ ] og:image URL is absolute and accessible
- [ ] og:image dimensions specified (1200×630)

**Step 4: Check Twitter Cards**
- [ ] twitter:card set to summary_large_image
- [ ] All required twitter: tags present
- [ ] twitter:image same as og:image

**Step 5: Check JSON-LD**
- [ ] Appropriate schema type for page
- [ ] Valid JSON syntax
- [ ] Required fields populated

**Step 6: Check Favicons**
- [ ] favicon-32x32.png referenced
- [ ] favicon-16x16.png referenced
- [ ] apple-touch-icon.png referenced
- [ ] theme-color meta tag set

**Step 7: Validate OG Image**
- [ ] File exists at specified URL
- [ ] Dimensions are 1200×630 or larger
- [ ] Has text/headline overlay (recommended)
- [ ] Has CTA (recommended)

</process>

<output_format>

## Structured Output

```
═══ SEO PREFLIGHT: [filename] ═══

CORE SEO:
├── <title>:              [PASS|FAIL] ([X] chars, optimal: 50-60)
├── meta description:     [PASS|FAIL] ([X] chars, optimal: 150-160)
├── meta robots:          [PASS|FAIL|MISSING]
├── canonical URL:        [PASS|FAIL|MISSING]
└── html lang:            [PASS|FAIL|MISSING]

OPEN GRAPH:
├── og:type:              [PASS|MISSING]
├── og:url:               [PASS|MISSING]
├── og:title:             [PASS|FAIL] ([X] chars)
├── og:description:       [PASS|FAIL] ([X] chars)
├── og:image:             [PASS|MISSING]
├── og:image dimensions:  [PASS|MISSING]
└── og:site_name:         [PASS|MISSING]

TWITTER CARD:
├── twitter:card:         [PASS|MISSING]
├── twitter:title:        [PASS|MISSING]
├── twitter:description:  [PASS|MISSING]
└── twitter:image:        [PASS|MISSING]

STRUCTURED DATA:
└── JSON-LD:              [PASS|MISSING] ([schema type])

FAVICONS:
├── favicon-32x32:        [PASS|MISSING]
├── favicon-16x16:        [PASS|MISSING]
├── apple-touch-icon:     [PASS|MISSING]
└── theme-color:          [PASS|MISSING]

OG IMAGE QUALITY:
├── Has headline:         [YES|NO|UNKNOWN]
├── Has CTA:              [YES|NO|UNKNOWN]
└── Correct dimensions:   [YES|NO|UNKNOWN]

FIXES APPLIED: [count]
[List each fix]

STILL NEEDED:
[List remaining manual tasks - image creation, etc.]

OVERALL: [PASS|NEEDS ATTENTION]

Test at: https://www.opengraph.xyz
═══════════════════════════════════════
```

</output_format>

<aeo_note>

## Answer Engine Optimization (AEO) Quick Wins

Beyond classic SEO, optimise for AI answer engines (ChatGPT, Perplexity, Claude, Bing) that cite sources rather than rank links. For full content/citation audits, hand off to the `seo-llo-auditor` agent. For a static-site preflight, check these:

| Check | Why |
|-------|-----|
| **robots.txt allows AI crawlers** | GPTBot, ClaudeBot, anthropic-ai, PerplexityBot, Google-Extended, CCBot, Applebot-Extended set to `Allow: /`. Over-blocking = invisible in AI answers. |
| **Answer-first content** | First 1-2 sentences of each section answer the implied question before context. AI extracts the lede. |
| **Headings phrased as questions** | H2/H3 worded as what a user would ask an AI → clean Q→A extraction. |
| **Specific, verifiable facts** | Named numbers/dates/entities, not vague claims. AI cites verifiable specifics. |
| **Source citations** | Claims linked to primary/authoritative sources — content-level trust signal that lifts citation likelihood. |
| **FAQPage / HowTo JSON-LD** | Comprehensive schema measurably increases citation rate and primary-source prominence (recipe-site case study: 15% → 58% primary-source citations). |

Source: *Answer Engine Optimization* (Mammoth Club, 2026).

</aeo_note>

<integration>

## OG image generation

The `og:image` / `twitter:image` tags reference a preview image. Generate one with whatever tool you prefer — a text-to-image model, a template, or a screenshot of the page — export it at **exactly 1200×630** (the standard OG ratio), and place it at the `og:image` path this skill sets.

</integration>

<success_criteria>
Skill is complete when:
- [ ] All meta tags audited against requirements
- [ ] Missing tags added to HTML file
- [ ] Character counts validated for titles/descriptions
- [ ] OG image requirements documented
- [ ] OG image prompt generated (create the 1200×630 image with your image tool) if image needed
- [ ] Structured output provided
- [ ] Test URL provided (opengraph.xyz)
</success_criteria>

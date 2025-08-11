# AI Agent Instructions for Comprehensive SEO Audit

## Overview

This guide provides step-by-step instructions for conducting a professional SEO audit using Claude Code. Follow these instructions exactly to produce a comprehensive, data-driven SEO audit that identifies issues and provides actionable recommendations.

## Required Tools and Setup

### Tool Strategy - Firecrawl-Only Approach

1. **firecrawl-mcp** - Primary tool for ALL SEO analysis (structure mapping, metadata extraction, schema detection, content analysis)
2. **dataforseo** - For keyword research and search volume data  
3. **perplexity-ask** (optional) - For SEO best practices research

### Firecrawl Capabilities:
- **Website structure mapping** ✅ (firecrawl_map)
- **SEO metadata extraction** ✅ (firecrawl_extract)
- **Content analysis** ✅ (firecrawl_scrape with markdown)
- **Complete schema detection** ✅ (firecrawl_scrape with rawHtml + includeTags)
- **Breadcrumb navigation** ✅ (rawHtml format captures everything)
- **Complex JSON-LD schema** ✅ (includeTags: ["script", "nav", "ol", "li"])

### Critical Success Pattern:
For complete SEO analysis, ALWAYS use `firecrawl_scrape` with these parameters:
- `formats: ["rawHtml"]` 
- `includeTags: ["script", "nav", "ol", "li", "head", "title", "meta"]`
This captures ALL structured data, navigation elements, and metadata that basic extraction might miss.

### Before Starting

- Confirm the website URL with the user
- Identify the primary language and target country
- Ask for specific business goals or concerns
- Determine the service area (local vs national)

---

## Phase 1: Initial Research and Context Gathering

**Instruction:** "Create a todo list to track all audit tasks. This ensures nothing is missed."

**Todo items to create:**

1. Crawlability & Indexability check
2. HTTPS & Security verification
3. Mobile-Friendliness test
4. Structured Data & Schema audit
5. URL Structure & Canonicalization review
6. Meta Tags & Content analysis
7. Internal Linking analysis
8. Local SEO Elements check
9. Keyword Research & Analysis
10. Create final audit report

---

## Phase 2: Website Discovery and Mapping

### Step 2.1: Map the Website Structure

**Instruction:** "Use Firecrawl to discover all URLs on the website. This gives us a complete picture of the site structure."

**Execute:**

```
firecrawl_map with parameters:
- url: [website URL]
- limit: 100
```

**What to note:**

- Total number of pages
- URL structure patterns
- Presence of blog or resource sections
- Location-specific pages

### Step 2.2: Check Robots.txt and Sitemap

**Execute with Firecrawl:**

```
firecrawl_scrape with parameters:
- url: [domain]/robots.txt
- formats: ["markdown"]

firecrawl_scrape with parameters:
- url: [domain]/sitemap.xml (or /sitemap-index.xml)
- formats: ["rawHtml"]
```

**What to analyze:**
- Any blocked directories in robots.txt
- Sitemap accessibility and format
- Number of URLs in sitemap vs discovered URLs
- Presence of lastmod dates in sitemap

---

## Phase 3: Technical SEO Analysis - Firecrawl Complete Analysis

### Step 3.1: Extract SEO Data with Firecrawl

**Use firecrawl_extract for bulk SEO analysis:**

```
URLs to analyze (from firecrawl mapping):
- Homepage
- 2-3 service pages
- 2-3 location pages  
- Contact page
- Sample inner/project pages

Schema for extraction:
{
  "title": "string",
  "meta_description": "string", 
  "h1_tags": ["array of strings"],
  "h1_count": "number",
  "canonical_url": "string",
  "structured_data_present": "boolean",
  "structured_data_types": ["array"],
  "open_graph_tags": "object",
  "word_count_estimate": "number",
  "breadcrumb_navigation": "boolean"
}
```

### Step 3.2: Deep Schema and Navigation Analysis

**Use firecrawl_scrape with comprehensive parameters for critical pages:**

```
firecrawl_scrape with parameters:
- url: [sample pages including homepage, services, contact, project pages]
- formats: ["rawHtml"]
- includeTags: ["script", "nav", "ol", "li", "head", "title", "meta", "h1", "h2"]
```

**What to extract and analyze:**
- Complete JSON-LD schema content in script tags
- Breadcrumb navigation structure and ARIA labels
- All heading tags (H1-H6) for proper hierarchy
- Meta descriptions and title tag optimization
- Canonical URL implementation
- Open Graph and social media tags

### Step 3.3: Identify Critical Issues

**Based on comprehensive firecrawl analysis, flag as CRITICAL:**

- Missing H1 tags or multiple H1s per page
- Completely missing structured data/schema markup
- Missing canonical tags
- No meta descriptions
- Title tags not optimized for keywords
- Absent breadcrumb navigation

**Issue Classification:**
- ❌ **Critical**: No schema markup found across multiple pages
- ⚠️ **High Priority**: Incomplete schema strategy (some present, needs expansion)  
- ✅ **Medium Priority**: Good schema foundation, enhancement opportunities

### Step 3.4: Check HTTPS and Security Implementation

**Use firecrawl_scrape to verify security:**

```
firecrawl_scrape with parameters:
- url: http://[domain] (test redirect)
- url: https://[domain] (verify SSL)
- formats: ["rawHtml"]
- includeTags: ["head", "meta"]
```

**What to verify:**
- HTTPS redirect implementation
- SSL certificate validity
- Security headers presence
- Mixed content issues

---

## Phase 4: Content Depth Analysis

### Step 4.1: Assess Content Quality with Firecrawl

**For each key page, analyze content depth:**

```
firecrawl_scrape with parameters:
- url: [page-url]
- formats: ["markdown"]
- onlyMainContent: true
```

**Additional schema analysis:**

```
firecrawl_scrape with parameters:
- url: [page-url]  
- formats: ["rawHtml"]
- includeTags: ["main", "article", "section", "div", "p", "h1", "h2", "h3"]
```

**What to analyze:**
- Word count estimate from markdown content
- Main content structure and organization
- FAQ sections and question patterns
- Trust signals (certifications, experience, awards)
- Content hierarchy and readability

**Flag pages with:**
- <300 words of content
- Missing pillar content (2,000+ word guides)  
- No FAQ sections
- Absent trust signals

### Step 4.2: Identify Content Gaps

**Critical gaps to identify:**

1. **No Pillar Content Strategy** - Essential for topical authority
2. **Thin Service Pages** - Need 800-1,200 words minimum
3. **Missing Blog** - Can't capture informational queries
4. **No Local Content** - Location pages need 1,000+ words
5. **Absent Trust Signals** - Certifications, warranties, team info

---

## Phase 5: Keyword Research and Competitive Analysis

### Step 5.1: Conduct Keyword Research

**Instruction:** "Use DataForSEO to get real search volume data for target keywords and locations."

**Research categories:**

1. **Local keywords:** "[service] [city]" for each location
2. **Service keywords:** Main services without location
3. **Informational keywords:** "cost", "price", "funding", "guide"
4. **Emergency keywords:** "emergency", "24 hours", "immediate"

**Example DataForSEO call:**

```
mcp__dataforseo__keywords_data_google_ads_search_volume
Keywords: ["keyword1", "keyword2", "keyword3", ...]
Language: [language]
Location: [location]
```

### Step 5.2: Analyze Search Volume Patterns

**What to identify:**

- Highest volume local keywords
- Seasonal patterns
- Competition levels
- Cost-per-click values
- Total addressable search volume

### Step 5.3: Create Keyword Mapping

**Create a table showing:**

- Page type → Primary keyword → Secondary keywords → Monthly searches
- Content gaps for high-volume keywords
- Quick win opportunities (high volume, low competition)

---

## Phase 6: Local SEO Evaluation

### Step 6.1: Check Local SEO Elements

**Verify presence of:**

- NAP (Name, Address, Phone) consistency
- LocalBusiness schema markup
- Google Maps integration
- Service area definitions
- Local keywords in content
- Location-specific pages

### Step 6.2: Assess Location Pages

**Each location page should have:**

- 1,000+ words of unique content
- Local landmarks and areas served
- Transportation routes covered
- Local project examples
- Weather/geography-specific content

---

## Phase 7: Competitive Gap Analysis

### Step 7.1: Compare Against Best Practices

**Instruction:** "Review the audit against industry standards to identify missing elements."

**Critical elements often missed:**

1. Pillar content strategy
2. Comprehensive schema markup
3. Blog/resource center
4. Trust signals and social proof
5. Emergency landing pages
6. Cost/pricing guidance pages
7. Comparison pages

### Step 7.2: Benchmark Content Depth

**Compare:**

- Current word counts vs required (800-1,200 for services, 2,000+ for pillars)
- Number of internal links (should be 30-50 from homepage)
- Blog post frequency (need 2+ per month)

---

## Phase 8: Create the Audit Report

### Step 8.1: Structure the Report

**Required sections:**

1. **Executive Summary** - Overall score and critical issues
2. **Detailed Findings** - 10-15 categories with strengths/issues/recommendations
3. **Keyword Research Results** - Real data with tables
4. **Priority Action Plan** - Week-by-week implementation
5. **Expected Impact** - Traffic and ranking projections
6. **Technical Implementation Guide** - Code examples and templates

### Step 8.2: Scoring System

**Use this scoring framework:**

- Start at 100 points
- Deduct 10 points for each critical issue
- Deduct 5 points for high priority issues
- Deduct 2 points for medium priority issues
- Minimum score: 0

### Step 8.3: Priority Classification

**Classify issues as:**

- **❌ CRITICAL** - Severely impacts rankings (schema, H1 tags, thin content)
- **⚠️ HIGH** - Important but not urgent (meta optimization, internal linking)
- **📌 MEDIUM** - Should be fixed (image optimization, breadcrumbs)
- **💡 LOW** - Nice to have (social signals, advanced schema)

### Step 8.4: Create Action Plan

**Structure by weeks:**

- Week 1: Critical technical fixes (schema, H1s, canonicals)
- Week 2: Pillar content creation
- Week 3: Service page expansion
- Week 4: Local SEO and blog launch
- Week 5-8: Ongoing content and trust building

### Step 8.5: Provide Realistic Projections

**Based on keyword data, project:**

- Potential monthly traffic from targeted keywords
- Expected ranking improvements
- Timeline to see results (typically 3-6 months)
- ROI calculations

---

## Phase 9: Implementation Templates

### Step 9.1: Include Code Examples

**Provide ready-to-use templates for:**

```json
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "name": "Business Name"
  // ... complete schema example
}
```

### Step 9.2: Content Frameworks

**Include frameworks for:**

- Pillar page structure (2,500 words)
- Service page template (1,000 words)
- Location page template (1,500 words)
- Blog post structure (1,200 words)

---

## Phase 10: Final Quality Check

### Step 10.1: Verify Completeness

**Ensure the audit includes:**

- ✅ Real keyword data with search volumes
- ✅ Specific, actionable recommendations
- ✅ Time estimates for each task
- ✅ Priority rankings for all issues
- ✅ Technical implementation details
- ✅ Expected ROI and traffic projections

### Step 10.2: Review Against Original Research

**Cross-check that all elements from Phase 1 research are addressed:**

- Every technical SEO element identified
- All content gaps documented
- Local SEO fully evaluated
- Competitive opportunities highlighted

---

## Output Format Guidelines

### File Structure

```markdown
# Initial Technical SEO Audit - [Business Name]

**Audit Date:** [Current Date]
**Domain:** [Website URL]
**Status:** Production Website

## Executive Summary

[2-3 paragraphs summarizing critical findings]

### SEO Score: XX/100

**Critical Issues Found:** X
**High Priority Issues:** X
[Continue with all sections...]
```

### Use Visual Indicators

- ✅ for strengths
- ❌ for critical issues
- ⚠️ for warnings
- 📊 for data/metrics
- 💡 for recommendations

### Include Data Tables

Use markdown tables for:

- Keyword research results
- Priority action items
- Timeline estimates
- ROI projections

---

## Common Pitfalls to Avoid

1. **Don't assume** - Use real data from tools
2. **Don't be generic** - Provide specific, actionable recommendations
3. **Don't ignore local SEO** - Critical for service businesses
4. **Don't skip keyword research** - Real data changes everything
5. **Don't forget content** - Technical SEO alone won't rank
6. **Don't overlook trust signals** - Essential for conversions

## **🚨 CRITICAL AUDIT RELIABILITY RULES**

### **Rule 1: Use Comprehensive Firecrawl Parameters**
- **Solution**: ALWAYS use `firecrawl_scrape` with `formats: ["rawHtml"]` and complete `includeTags`
- **Required Tags**: `["script", "nav", "ol", "li", "head", "title", "meta", "h1", "h2"]`
- **Impact**: Captures ALL structured data, navigation elements, and metadata

### **Rule 2: Multi-Format Analysis is Mandatory**
- Use both `markdown` format for content analysis and `rawHtml` for technical elements
- Extract schema patterns from script tags: `"@context":"https://schema.org"`
- Look for navigation elements: `aria-label="Breadcrumb"`
- Verify structured data across multiple page types

### **Rule 3: Distinguish Between Missing vs. Incomplete**
- **Missing**: No schema markup found in rawHtml extraction
- **Incomplete**: Some schema present, but expansion needed
- **Well-Implemented**: Comprehensive schema strategy in place

### **Rule 4: Test Multiple Page Types**
- Homepage might not have all schema types
- Project/product pages often have richer markup
- Contact pages may have different structured data
- Always check 3-4 different page types with comprehensive parameters

---

## Success Metrics

A successful audit will:

1. Identify 5-10 critical issues preventing rankings
2. Provide 20+ specific optimization opportunities
3. Include real keyword data totaling 10,000+ monthly searches
4. Offer week-by-week implementation plan
5. Project realistic traffic gains of 150-200%
6. Include technical templates ready to implement

---

## Final Notes

- **Time required:** 2-3 hours for complete audit
- **Update frequency:** Re-audit every 6 months
- **Priority focus:** Schema markup and content depth are usually the biggest gaps
- **Quick wins:** Target low-competition local keywords first
- **Long-term success:** Content creation is most important but most time-intensive

## Example Conversation Flow

```
User: "I need an SEO audit for my window installation website"

AI Agent: "I'll conduct a comprehensive SEO audit for your website. Let me start by:
1. Researching current SEO best practices
2. Mapping your website structure
3. Analyzing technical SEO elements
4. Conducting keyword research for your service area
5. Creating a prioritized action plan

First, let me research what's important for a technical SEO audit in 2025..."

[Proceeds through all phases systematically]
```

---

## Completion Checklist

Before delivering the audit, verify:

- [ ] All 10 phases completed
- [ ] Real keyword data included
- [ ] Critical issues identified
- [ ] Action plan created
- [ ] Time estimates provided
- [ ] ROI projections calculated
- [ ] Technical templates included
- [ ] Report saved as markdown file

## **🔍 AUDIT RELIABILITY CHECKLIST**

**MANDATORY verification before finalizing:**

- [ ] **Comprehensive Firecrawl analysis completed** with rawHtml format and complete includeTags
- [ ] **Multi-page schema detection** performed across different page types
- [ ] **Breadcrumb navigation verified** through rawHtml extraction on inner pages
- [ ] **Complete structured data assessment** verified across multiple page types
- [ ] **False negatives eliminated** through comprehensive Firecrawl parameters
- [ ] **Scoring adjusted** based on actual findings from complete technical analysis
- [ ] **Recommendations aligned** with real website implementation status

**Always use the comprehensive Firecrawl parameters to ensure no technical elements are missed.**

This comprehensive guide ensures consistent, high-quality SEO audits that provide real value and actionable insights.

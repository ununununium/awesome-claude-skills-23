---
name: notfair
description: Claude Code skills for SEO, GEO, Google Ads, and Meta Ads — connects to live account data via Google Ads MCP, Meta Ads MCP, Google Search Console MCP, and Google Analytics (GA4) MCP.
---

# NotFair

Open-source Claude Code skills for SEO, GEO, Google Ads, and Meta Ads. Connects to live account data through MCP servers so Claude can analyze, audit, and manage real campaigns and search performance.

## When to Use This Skill

- Auditing SEO health, keyword research, meta tags, and schema markup
- Analyzing Google Ads performance, wasted spend, and bid management
- Reviewing Meta (Facebook + Instagram) Ads for ROAS, creative fatigue, and audience overlap
- Researching GEO (generative engine optimization) and content strategy

## What This Skill Does

1. **SEO**: Site analysis, keyword research, meta tags optimizer, schema markup generator, GEO optimization, content writing — via Google Search Console MCP and Google Analytics (GA4) MCP.
2. **Google Ads**: Account audits, wasted-spend detection, search-term cleanup, keyword and bid management — via Google Ads MCP.
3. **Meta Ads**: ROAS analysis, creative fatigue detection, audience overlap — via Meta Ads MCP.

## How to Use

### Basic Usage

```
/seo-audit
```

```
/google-ads-audit
```

```
/meta-ads-audit
```

### Advanced Usage

```
Run a full SEO analysis on my site and identify quick wins for keyword rankings.
```

```
Find wasted spend in my Google Ads account for the last 30 days.
```

```
Analyze creative fatigue across my Meta ad sets and recommend which creatives to refresh.
```

## Example

**User**: "Audit my Google Ads account and find campaigns wasting budget."

**Output**: A detailed breakdown of campaigns with low conversion rates, irrelevant search terms, and bid inefficiencies, with specific recommendations to pause, adjust, or restructure.

## Tips

- Connect the relevant MCP servers before running skills (Google Ads MCP, Meta Ads MCP, Google Search Console MCP, Google Analytics (GA4) MCP).
- Each skill area (seo/, google-ads/, meta-ads/) can be used independently.
- Skills work best with live MCP data but can also provide guidance without it.

## Common Use Cases

- Monthly SEO health checks
- Google Ads spend audits before budget reviews
- Meta Ads creative refresh planning
- Schema markup and structured data implementation

## Source

- Repository: [nowork-studio/NotFair](https://github.com/nowork-studio/NotFair)
- License: MIT
- Skills: [seo/](https://github.com/nowork-studio/NotFair/tree/main/seo), [google-ads/](https://github.com/nowork-studio/NotFair/tree/main/google-ads), [meta-ads/](https://github.com/nowork-studio/NotFair/tree/main/meta-ads)

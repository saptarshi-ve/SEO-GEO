# GEO Audit Report: Vibe Engine AI

**Engine:** `geo-seo-claude` (zubair-trabzada) — native `geo-audit` skill, 5 parallel subagents
**Audit Date:** 2026-06-09
**URL:** https://vibe-engine.ai
**Business Type:** SaaS — "AI Revenue Platform" / GEO platform (founded 2024, US; legal entity *Bitachon Enterprises LLC dba Vibe Engine AI*)
**Pages Analyzed:** ~12 (homepage, /how-it-works, /plans, /about, /faq, /privacy, /resources/blogs + 3 posts, 2 case studies, 1 glossary term, /resources/geo-guide)

---

## Executive Summary

**Overall GEO Score: 58/100 (Poor — borderline Fair)**

Vibe Engine AI has done the *hard on-site GEO engineering* better than almost any startup its age — true server-side rendering, an AI-crawler-optimized robots.txt, both `llms.txt` and `llms-full.txt`, 7–9 server-rendered JSON-LD blocks per page, and a textbook pillar-cluster content map (glossary, /compare, /geo-for verticals). That is why **Technical (84)**, **Citability (74)**, and **Schema (72)** all score well.

The composite is dragged to 58 by the two highest-weighted *credibility* dimensions, where a 2024 startup is genuinely weak: **Brand Authority (18)** — no Wikipedia/Wikidata anchor, no review-site presence, severe brand-name collision — and **Content E-E-A-T (47)** — zero named authors/team, unsourced bold statistics, and case studies with unattributed dollar figures. The story is clear: *the site is structurally citable but not yet a recognized, trusted entity.*

### Score Breakdown

| Category | Score | Weight | Weighted |
|---|---|---|---|
| AI Citability | 74/100 | 25% | 18.50 |
| Brand Authority | 18/100 | 20% | 3.60 |
| Content E-E-A-T | 47/100 | 20% | 9.40 |
| Technical GEO | 84/100 | 15% | 12.60 |
| Schema & Structured Data | 72/100 | 10% | 7.20 |
| Platform Optimization | 66/100 | 10% | 6.60 |
| **Overall GEO Score** | | | **57.9 → 58/100** |

---

## Critical Issues (Fix Immediately)

1. **Identical boilerplate Article schema on every blog post.** Every `/resources/{slug}` ships the *same* Article block — headline "The Complete Guide to GEO 2026", `url:/resources`, datePublished 2026-01-15, wordCount 3800 — regardless of the actual post. AI models and Google will associate every post with the wrong content. Generate per-post `BlogPosting` (unique headline/url/dates/wordCount/image).
2. **Schema/page price mismatch.** Product schema says tier 1 = **$47**, the live `/plans` page shows **$97**, the `SoftwareApplication` offer says **$0**, and the Organization `hasOfferCatalog` lists $47/$497/$1997 — *three different price stories*. Google can flag pricing mismatch; AI extraction is misled. Reconcile all schema prices to the visible page.
3. **No entity anchor (Wikipedia/Wikidata) + brand-name collision.** "Vibe Engine AI" collides with vibeengine.io, Vibe.co (CTV, $50M Series B), vibe.us, vibe-ai.dev. With no Wikidata/Wikipedia item, LLMs have no authoritative signal to disambiguate it. This is the #1 off-site risk.

## High Priority Issues (Fix Within 1 Week)

4. **No named authors or team anywhere.** ~26 blog posts have no bylines; `/about` (~350 words) lists only mission/vision/values — no people, credentials, or photos. The single largest E-E-A-T lever and the cheapest to fix.
5. **Unsourced statistics throughout.** "AI traffic converts 4–5×", "14.2% vs 2.8%", "40%+ of buyers", "84.2% of AI Overviews…" — presented as fact with no citation. Trust + legal-exposure risk for a vendor selling measurable revenue.
6. **Missing `<h1>` on the homepage.** Document starts at H2; the hero "The Revenue Channel You Can't See" is not marked up as H1. Hurts topic extraction for search and AI.
7. **Missing `og:image`.** Degrades link previews when AI assistants / social surfaces cite the page. Add a 1200×630 branded card.
8. **No `aggregateRating` / `review`** on `SoftwareApplication` or `Product` — no star rich result and no social-proof signal for AI. (Add only with real, on-page-visible reviews — never invent ratings.)
9. **Not listed in the GEO-tool ecosystem.** Competitors (Profound, Goodie, Otterly) appear in 2026 "best GEO tools" roundups; Vibe Engine is absent from every one, and from Product Hunt / G2 / Capterra — exactly the pages Perplexity/ChatGPT cite for "best tool" queries.

## Medium Priority Issues (Fix Within 1 Month)

10. **Case-study credibility.** The `/resources/case-studies/vercel` study names a major brand with $28M ARR claims and no "illustrative" disclaimer; no named client testimonials anywhere. Add attribution or a clear illustrative disclaimer.
11. **Sitemap `lastmod` is one global timestamp** (`2026-06-03T17:09:05Z`) on all ~107–121 URLs — weakens freshness signal. Emit real per-URL modified dates.
12. **`/contact` is both Disallowed in robots AND returns 404; `/feed.xml` returns 404** despite an RSS link. Ship them or remove the references/rules.
13. **`FAQPage` over-applied** — the global 7-Q&A FAQPage appears on /plans, /about, and blog posts with no matching visible Q&A (violates Google's "markup must match visible content"). Scope it to /faq and /how-it-works.
14. **Duplicate viewport meta + `maximum-scale=5`** — invalid duplicate tag and a WCAG 1.4.4 zoom-restriction a11y issue.
15. **`llms.txt` under-links the best assets** — only ~18–20 links; the 15 glossary terms, case studies, and /geo-for hubs (the most citable content) aren't surfaced.
16. **No visible publish/updated dates** on blog/case-study/compare pages — freshness + trust gap.

## Low Priority Issues (Optimize When Possible)

17. `Referrer-Policy: origin-when-cross-origin` → upgrade to `strict-origin-when-cross-origin`; add `Permissions-Policy` and `X-Frame-Options: DENY` (CSP `frame-ancestors 'none'` already mitigates clickjacking).
18. Dedicated robots AI allowlist omits newer first-party bots (OAI-SearchBot, ClaudeBot, Perplexity-User) — covered by `*` but not curated.
19. No `speakable`, no `Person`, no `DefinedTerm` schema anywhere; build a real `/glossary` index (currently 404) with `DefinedTermSet`.
20. `www.vibe-engine.ai` does not resolve (apex only); title slightly short (~47 chars); LinkedIn handle inconsistent across schema blocks (`vibe-engine` vs `vibeengineai`).

---

## Category Deep Dives

### AI Citability — 74/100 (Good)
The genuine knowledge layer carries the site: 15 glossary terms (best asset, ~88/100 — definition-first, ideal answer-block length), ~26–30 deep blog posts (~82), and dual `llms.txt`/`llms-full.txt`. Weak spots: `/how-it-works` (38 — thin one-line UI steps) and `/about` (45 — generic boilerplate). Top fix: **attribute every statistic inline** (the homepage stat block jumps ~76→~88 with sources) and rebuild `/how-it-works` into 40–60-word answer blocks + a step table + FAQ.

### Brand Authority — 18/100 (Minimal)
Confirmed **absent** from Wikipedia and Wikidata (API-verified). LinkedIn page exists but thin (slug inconsistency: `/company/vibe-engine` works, `-ai` 404s); Instagram + Facebook exist; YouTube/Reddit/Product Hunt/G2/Capterra/Trustpilot not found; Crunchbase unverifiable (403 anti-bot). Severe **brand-name collision** with higher-authority "Vibe" products and no entity anchor to disambiguate. Low but *appropriate* for a sub-2-year-old startup — the penalty above baseline is driven by total Wikipedia/Wikidata absence and absence from GEO-tool listicles where competitors appear.
> Caveat: WebSearch in this environment returned some fabricated brand details (e.g., a "Beauty Tech Awards" mention); all presence/absence above was re-verified via direct API/URL fetches.

### Content E-E-A-T — 47/100 (Fair, leaning Poor)
Strong topical *architecture* (glossary + 5 /compare + 18 /geo-for + 26 blog posts), real Privacy/Terms with a disclosed legal entity (*Bitachon Enterprises LLC*), citation-friendly glossary. Undermined by: no named authors/team, unsourced statistics, unattributed case-study dollar figures, one-sided competitor claims, no physical address, no third-party reviews, no per-article dates. Per-dimension (0–25): Experience 11, Expertise 8, Authoritativeness 9, Trustworthiness 11.

### Technical GEO — 84/100 (Good)
The strongest category. True SSR (Next.js App Router, `x-nextjs-prerender:1`, edge-cached, TTFB ~179ms, Brotli) — JS-free AI crawlers see full content. **No AI crawler blocked**; dedicated allowlist for GPTBot, ChatGPT-User, anthropic-ai, Claude-Web, PerplexityBot, Google-Extended, YouBot, DeepSeekBot, meta-externalagent (others inherit `*`). Strong HSTS + CSP. Held back by: missing H1, missing og:image, flat sitemap freshness, /contact + /feed.xml 404s, duplicate viewport / `maximum-scale=5`.

### Schema & Structured Data — 72/100 (Good)
Unusually strong for a startup and **all server-rendered** (confirmed via raw `curl`): Organization (with `sameAs`×4), WebSite+SearchAction, WebPage, BreadcrumbList, SiteNavigation ItemList, SoftwareApplication, FAQPage, plus page-specific HowTo (/how-it-works), Product+Offer (/plans), Article (blog). Held back by the **critical Article-boilerplate and price-mismatch bugs**, Organization-as-author (no Person/E-E-A-T), missing `aggregateRating`, missing Wikipedia/Wikidata in `sameAs`, and generic per-page WebPage/Breadcrumb blocks.

### Platform Optimization — 66/100 (Moderate)
Per-engine readiness: Bing Copilot 64, Gemini 62, Google AIO 60, ChatGPT 55, Perplexity 50. Strong content architecture (llms.txt, /compare, /geo-for, glossary, FAQ) lifts the headline. Capped by zero entity graph (no Wikipedia/Wikidata), thin author E-E-A-T, no YouTube, no confirmed IndexNow.
> Correction: this subagent (WebFetch-based) reported "no JSON-LD in initial HTML." That is a **false negative** — the schema subagent (raw `curl`) and the GLINCKER tool both confirm 7–9 server-rendered JSON-LD blocks. Schema *is* in the HTML; do not act on the "missing schema" claim.

---

## Quick Wins (Implement This Week)

1. Fix the per-post Article schema (unique headline/url/dates/wordCount) — kills a sitewide misattribution bug.
2. Reconcile the $47/$97/$0/$1997 price mismatch across all schema and the page.
3. Add a single `<h1>` to the homepage and an `og:image` (1200×630).
4. Add author bylines (real Person) to blog posts + founder bios to `/about`.
5. Source or remove every headline statistic.

## 30-Day Action Plan

**Week 1 — Schema & on-page integrity:** per-post BlogPosting + Person author; fix price mismatch; add H1 + og:image; scope FAQPage to /faq + /how-it-works.

**Week 2 — Trust & credibility:** team/founder bios with photos + LinkedIn; source all statistics; add case-study disclaimers/attribution; publish a physical address + editorial policy; surface per-article dates.

**Week 3 — Entity & authority:** create a Wikidata item (instance of software company, foundingDate, sameAs); enrich Organization `sameAs` (Wikipedia/Wikidata/YouTube/X), fix LinkedIn slug; pitch Product Hunt / G2 / Capterra and GEO-tool roundups.

**Week 4 — Discovery & polish:** real `/glossary` index with DefinedTermSet; expand llms.txt to link glossary/case-studies/geo-for; fix /contact + /feed.xml; real per-URL sitemap lastmod; add `aggregateRating` once real reviews exist; security-header hygiene; launch YouTube explainer/comparison videos.

---

## Appendix: Subagent Scores

| Subagent | Category | Score |
|---|---|---|
| geo-ai-visibility | AI Citability | 74 |
| geo-platform-analysis | Brand Authority | 18 |
| geo-platform-analysis | Platform Optimization | 66 |
| geo-technical | Technical GEO | 84 |
| geo-content | Content E-E-A-T | 47 |
| geo-schema | Schema & Structured Data | 72 |

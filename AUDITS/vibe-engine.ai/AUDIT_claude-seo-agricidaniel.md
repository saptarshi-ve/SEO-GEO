# SEO + GEO Audit — `claude-seo` (AgriciDaniel) methodology

**Engine:** `claude-seo` (25 sub-skills / 18 specialist agents). Not separately installable here (its `/seo` skills collide with the active `geo` skill set), so this report **applies the claude-seo methodology** — falsifiable, primary-source-grounded findings — to the evidence already gathered (live fetch, robots/llms/sitemap, raw-HTML schema, and the 5 native subagents).
**Date:** 2026-06-09 · **URL:** https://vibe-engine.ai · **Industry detected:** SaaS

claude-seo's signature: every recommendation carries (a) the first-principle observation it rests on, (b) a **falsifiability check** — "how would we know this failed?", and (c) a **leading indicator** to watch. Format preserved below.

## Composite (claude-seo weighting ≈ technical+content+schema heavy, AI-search aware)

| Pillar (claude-seo agents) | Score | Notes |
|---|---|---|
| Technical SEO (`seo-technical`) | 84 | SSR, HTTPS/HSTS/CSP, fast TTFB; −H1, −og:image, −flat sitemap freshness |
| Content / E-E-A-T (`seo-content`) | 47 | No authors, unsourced stats, unattributed case studies |
| Schema (`seo-schema`) | 70 | Rich + server-rendered, but per-post Article boilerplate + price-mismatch bugs |
| AI-search / GEO (`seo-geo`) | 74 | Strong citable knowledge layer, llms.txt ×2, AI-crawler-allowed |
| Local SEO (`seo-local`) | n/a | Not a local business — excluded |
| **Composite (SaaS profile)** | **~69 / 100** | Higher than native 58 because claude-seo under-weights off-site Brand Authority |

## Falsifiable findings (claude-seo house style)

**F1 — [Critical] Per-post Article schema is identical boilerplate.**
- *Observation:* every `/resources/{slug}` carries the same `Article` (headline "GEO 2026 Guide", url `/resources`, fixed dates, wordCount 3800). Google's structured-data guidance requires markup to describe *this* page.
- *Falsifiability:* fetch two different post URLs, diff their `<script type="application/ld+json">` Article block — if identical, it has failed. (Currently fails.)
- *Leading indicator:* GSC "Unparsable structured data" / duplicate-headline coverage; AI answers attributing the wrong title to a post.

**F2 — [Critical] Schema↔page price mismatch.**
- *Observation:* schema $47/$497/$1997 vs page $97 vs SoftwareApplication $0. Google flags Merchant price mismatches; AI extracts the wrong price.
- *Falsifiability:* compare `offers.price` to the rendered price string per tier — any delta = fail. (Currently fails on tier 1.)
- *Leading indicator:* Merchant/Rich-Results "price mismatch" warning; AI quoting an out-of-date price.

**F3 — [High] No Person author / author authority signal.**
- *Observation:* per Google's AI-optimization & E-E-A-T guidance, author identity is a primary trust signal; site uses `author: Organization` and has no bylines/bios.
- *Falsifiability:* grep all blog posts for `"@type":"Person"` in author position — zero = fail. (Currently fails.)
- *Leading indicator:* lower inclusion rate in AI answers vs authored competitors; flat author-entity presence in Knowledge Graph.

**F4 — [High] Missing `<h1>` + `og:image` on homepage.**
- *Observation:* single descriptive H1 is the canonical topic signal; og:image governs citation/share previews.
- *Falsifiability:* `count(<h1>)==0` or no `og:image` in raw HTML = fail. (Both currently fail.)
- *Leading indicator:* poor SERP/AI snippet topic match; blank social/AI link previews.

**F5 — [High] Unsourced statistical claims.**
- *Observation:* Google's AI-optimization guide rewards verifiable, sourced claims; "4–5× conversion", "14.2% vs 2.8%", "84.2% of AI Overviews" appear with no citation.
- *Falsifiability:* for each headline stat, is there an inline source link? None = fail. (Currently fails.)
- *Leading indicator:* AI engines declining to quote otherwise-ideal stat blocks; YMYL-adjacent trust complaints.

**F6 — [Medium] Sitemap freshness is a single global timestamp.**
- *Observation:* all URLs share `lastmod 2026-06-03T17:09:05Z` — a deploy stamp, not edit dates.
- *Falsifiability:* if ≥2 distinct-age pages share an identical `lastmod`, the signal is fake = fail. (Currently fails.)
- *Leading indicator:* crawl-frequency not tracking real updates; stale-content ranking decay.

**F7 — [Medium] Broken `/contact` (404 + Disallow) and `/feed.xml` (404).**
- *Falsifiability:* HTTP status of each ≠ 200 = fail. (Both 404.)
- *Leading indicator:* lost contact-intent conversions; RSS subscribers/aggregators erroring.

**F8 — [Medium] FAQPage markup on pages without matching visible Q&A** (/plans, /about, posts) — violates Google's content-match rule.
- *Falsifiability:* does every page carrying FAQPage render the same Q&As visibly? No = fail. (Currently fails.)

## claude-seo verdict
A **technically excellent SaaS site with a credibility deficit and three concrete schema-integrity bugs**. Under claude-seo's SaaS-weighted, falsifiable lens it scores ~69 — the schema bugs (F1, F2) and authorship gap (F3) are the highest-ROI fixes because each has a clean pass/fail test and a measurable leading indicator. Off-site authority (where the native engine scores it 18) is treated by claude-seo as a separate `seo-backlinks`/entity workstream, not an on-page audit failure.

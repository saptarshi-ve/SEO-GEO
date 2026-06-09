# Master GEO/SEO Audit — vibe-engine.ai

**Target:** https://vibe-engine.ai — SaaS "AI Revenue Platform" / GEO platform (founded 2024, US; legal entity *Bitachon Enterprises LLC dba Vibe Engine AI*)
**Audit date:** 2026-06-09
**Engines run:** 5 (3 executable, 2 methodology) across the 5 cloned repos

This folder contains one audit per repo plus this synthesis. Where engines disagree, the disagreement is itself the insight: **scores diverge because each engine scopes a different question.**

---

## Scores at a glance

| Engine (repo) | Type | Score | Scope |
|---|---|---|---|
| **GLINCKER** `geo-audit-action` | ✅ ran (npx) | **95/100 (A)** | On-page AI-readiness, 20 rules, single page |
| **geo-seo-claude** (native `geo-audit`) | ✅ ran (5 subagents) | **58/100** | Full GEO incl. off-site Brand + E-E-A-T (weighted) |
| **claude-seo** (AgriciDaniel) | 📐 methodology | **~69/100** | SaaS-weighted SEO+GEO, falsifiable, on-page heavy |
| **aaron-he-zhu** CORE-EEAT | 📐 methodology | **40/100** (GEO 51 / SEO 29) | Content quality, 80 items, **R10 veto** |
| **aaron-he-zhu** CITE | 📐 methodology | **27/100** | Domain authority, 40 items |
| **199-bio** `seo-geo-optimizer` | ✅ ran (python) | **68/100 (C)** ⚠ | Single local HTML file; *2 analyzers crashed* |

### Why the spread (95 → 27) is expected, not contradictory
- **GLINCKER (95)** and **199-bio (68)** judge **one page's on-page mechanics**. vibe-engine.ai's infrastructure is excellent, so the infra-only engine scores it an A.
- **native (58)** and **aaron CITE (27)** weight **off-site authority + credibility** (Brand 20%, E-E-A-T 20% / Citation 35%). A 2024 startup with no Wikipedia, no backlinks, and no reviews scores low there — correctly.
- **aaron CORE-EEAT (40)** is **content-quality** with a hard **veto** on self-contradicting data → the price mismatch alone caps it.

> **One-line takeaway:** *vibe-engine.ai is one of the most technically GEO-ready startup sites you'll see (infra A-grade), but it is not yet a recognized, trusted entity, and it ships three concrete schema-integrity bugs. Fix the bugs + build authority and every score converges upward.*

---

## What ALL engines agree on (high-confidence findings)

These appeared independently across multiple engines — treat as ground truth:

| # | Finding | Flagged by | Severity |
|---|---|---|---|
| 1 | **Missing `og:image`** | GLINCKER (R05), native technical | High |
| 2 | **Heading hierarchy broken** (no/duplicate H1, H2→H4 skip) | GLINCKER (R08), native, aaron O01 | High |
| 3 | **No named authors / credentials** | native E-E-A-T, 199-bio, aaron Ept01/02 | High |
| 4 | **Off-site authority near-zero** (no Wikipedia/Wikidata, no reviews, no media) | native Brand 18, aaron CITE 27 | Critical (strategic) |
| 5 | **Schema is rich AND server-rendered** (positive) | GLINCKER (R04), native schema 72 | ✅ strength |
| 6 | **Excellent AI-crawler infra** (llms.txt ×2, AI-allowlisted robots, SSR, fast TTFB) | all 3 executable + native | ✅ strength |

### Bugs only the deep audit caught (highest ROI — clean pass/fail tests)
| Bug | Detail | Where |
|---|---|---|
| **Per-post Article schema is identical boilerplate** | every blog post ships headline "GEO 2026 Guide", url `/resources`, fixed dates/wordCount | native schema, claude-seo F1 |
| **Schema↔page price mismatch** | $47 (schema) vs $97 (page) vs $0 (SoftwareApp) vs $47/$497/$1997 (OfferCatalog) | native schema, claude-seo F2, **aaron R10 veto** |
| **`/contact` (404 + Disallow) & `/feed.xml` (404)** | RSS link advertised but resource missing; contact intent broken | native technical, claude-seo F7 |
| **Sitemap `lastmod` = one global timestamp** on all URLs | fake freshness signal | native technical, claude-seo F6 |

---

## Consolidated 30-day action plan (deduped across all 5 engines)

### Week 1 — Integrity & on-page (removes the aaron veto, fixes A-grade gaps)
- [ ] **Reconcile all schema prices** to the live `/plans` page ($97 etc.) — fixes the R10 veto + Merchant risk.
- [ ] **Per-post `BlogPosting` schema** (unique headline/url/datePublished/dateModified/wordCount/image) — kills sitewide misattribution.
- [ ] **Add a single `<h1>`** to the homepage; fix the H2→H4 skip.
- [ ] **Add `og:image`** (1200×630 branded card) + matching `twitter:image`.
- [ ] **Scope `FAQPage`** to /faq + /how-it-works (remove from /plans, /about, posts).

### Week 2 — Credibility / E-E-A-T (the 40%-weighted gap)
- [ ] **Real named authors** (Person schema + bios + LinkedIn) on every post; founder/team bios + photos on `/about`.
- [ ] **Source every statistic** ("4–5×", "14.2% vs 2.8%", "84.2%…") or remove it.
- [ ] **Case-study fixes**: named/attributed testimonials, or an explicit "illustrative" disclaimer (esp. the Vercel $28M study).
- [ ] Publish **physical address**, **editorial policy**, **corrections policy**, and revenue-claim disclaimers; surface **per-article dates**.

### Week 3 — Entity & authority (fixes Brand 18 / CITE 27)
- [ ] **Create a Wikidata item** (instance of software company, foundingDate, sameAs) — #1 leverage for entity recognition + name disambiguation.
- [ ] **Enrich Organization `sameAs`** (Wikipedia/Wikidata/YouTube/X); fix LinkedIn slug inconsistency (`vibe-engine` vs `vibeengineai`).
- [ ] **Solve brand-name collision**: always "Vibe Engine AI" + descriptor in titles/schema (vs Vibe.co, vibeengine.io, vibe.us).
- [ ] **Get listed** on Product Hunt / G2 / Capterra and pitch 2026 GEO-tool roundups (competitors Profound/Goodie/Otterly already appear; you're absent).

### Week 4 — Discovery & polish
- [ ] Real per-URL sitemap `lastmod`; fix `/contact` + `/feed.xml` (ship or remove references).
- [ ] Build a crawlable `/glossary` index (currently 404) with `DefinedTermSet`/`DefinedTerm`.
- [ ] Expand `llms.txt` to link glossary (15), case studies, /geo-for hubs.
- [ ] Add `aggregateRating` to SoftwareApplication/Product **only with real on-page reviews**.
- [ ] Security hygiene: `Permissions-Policy`, `Referrer-Policy: strict-origin-when-cross-origin`, `X-Frame-Options`; remove duplicate viewport + `maximum-scale=5`; add OAI-SearchBot/ClaudeBot/Perplexity-User to the AI allowlist; launch YouTube explainer videos.

---

## Files in this folder
| File | What |
|---|---|
| [GEO-AUDIT-REPORT_geo-seo-claude.md](GEO-AUDIT-REPORT_geo-seo-claude.md) | Full native audit (5 subagents, composite 58) |
| [AUDIT_glincker-geo-audit-action.md](AUDIT_glincker-geo-audit-action.md) | GLINCKER 95/A + [raw JSON](glincker-geo-audit.json) |
| [AUDIT_199bio-seo-geo-optimizer.md](AUDIT_199bio-seo-geo-optimizer.md) | 199-bio 68/C (with caveats) + [reports](199bio-report/) |
| [AUDIT_claude-seo-agricidaniel.md](AUDIT_claude-seo-agricidaniel.md) | claude-seo falsifiable methodology (~69) |
| [AUDIT_aaron-seo-geo-skills.md](AUDIT_aaron-seo-geo-skills.md) | CORE-EEAT 40 + CITE 27 |
| [homepage.html](homepage.html) | Raw SSR homepage captured for the audits |

### Methodology notes & caveats
- **WebSearch** in this environment returned some fabricated brand details (a "Beauty Tech Awards" mention, hallucinated team names); all brand presence/absence was re-verified via direct API/URL fetches (Wikipedia/Wikidata APIs, direct platform URLs).
- The native **platform** subagent (WebFetch-based) wrongly reported "no JSON-LD in HTML." The **schema** subagent (raw `curl`) and GLINCKER both confirm 7–9 server-rendered JSON-LD blocks. **Schema is present** — disregard the false negative.
- **199-bio** crashed two analyzers (`has_faq_schema` bug) and false-negatived schema; its 68 is the least reliable number here.

# GEO Audit — `geo-audit-action` (GLINCKER)

**Engine:** `@glincker/geo-audit` npm CLI (the engine behind the GitHub Marketplace "GEO Audit – AI Readiness Score" action), v0.1.0
**Type:** Executable — *actually run* via `npx @glincker/geo-audit https://vibe-engine.ai --json`
**Date:** 2026-06-09 · **Duration:** 512ms · Raw output: [glincker-geo-audit.json](glincker-geo-audit.json)

## Result: **95 / 100 — Grade A**

A deterministic, single-page, 20-rule check across 4 categories. It rewards exactly the on-page/technical infrastructure vibe-engine.ai has built well, which is why it scores far higher than the credibility-weighted native audit (58).

| Category | Score |
|---|---|
| AI Discoverability | 40 / 40 |
| Structured Data | 33 / 35 |
| Content Quality | 33 / 38 |
| Technical AI-Readiness | 21 / 21 |

### Only 2 deductions (both confirmed by other engines)
| Rule | Status | Finding | Impact |
|---|---|---|---|
| R08 Heading Hierarchy | ⚠ warn (5/10) | "Skipped from H2 to H4" (1 H1, 25 headings) | −5 |
| R05 OpenGraph Tags | ⚠ warn (8/10) | Missing `og:image` | −2 |

### What it confirmed (independent verification of native findings)
- **R01 llms.txt** ✅ found, valid markdown · **R19 llms.txt quality** ✅ 5/5 signals
- **R02 robots.txt AI rules** ✅ 5 AI crawlers named (GPTBot, PerplexityBot, Google-Extended, anthropic-ai, ChatGPT-User)
- **R03 sitemap.xml** ✅ valid, referenced in robots · **R18 RSS feed** ✅ `/feed.xml` link detected *(note: native audit found `/feed.xml` returns 404 — the link exists but the resource does not)*
- **R04 JSON-LD** ✅ Organization, WebSite, WebPage, BreadcrumbList, SoftwareApplication, FAQPage — **confirms schema is server-rendered** (refutes the platform subagent's "no JSON-LD" false negative)
- **R09 SSR** ✅ 5013 chars server-rendered · **R11 TTFB** ✅ 179ms · **R12** ✅ Brotli · **R14** ✅ HTTPS · **R20** ✅ viewport

> **Note on R08:** GLINCKER reports 1 H1; the native `geo-technical` subagent reports *zero* H1 in raw HTML. The discrepancy is likely H1 detection method (GLINCKER may count an ARIA/role or post-parse heading). Treat "homepage H1" as a confirmed issue to verify in view-source either way.

## Interpretation
This engine measures **AI-readiness of the page you give it** — infrastructure, schema, crawlability. It does **not** assess off-site brand authority, entity recognition, or E-E-A-T credibility. The 95 (A) is accurate *for what it scopes*; it is not in conflict with the native 58 — they measure different things. Use GLINCKER as a fast CI gate (`fail-under`), and the native multi-agent audit for the strategic credibility picture.

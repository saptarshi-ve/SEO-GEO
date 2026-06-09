# SEO + GEO Audit — `seo-geo-claude-skills` (aaron-he-zhu) methodology

**Engine:** aaron-he-zhu's CORE-EEAT (80-item content) + CITE (40-item domain authority) frameworks, scored per the repo's own rubrics (Pass 10 / Partial 5 / Fail 0).
**Type:** Methodology application (the `/aaron:audit` skills aren't separately installed here; rubrics applied to gathered evidence).
**Date:** 2026-06-09 · **URL:** https://vibe-engine.ai · **Content type profile:** Landing + Blog/insights + Comparison + FAQ

> CORE = GEO (content body) · EEAT = SEO (source credibility) · CITE = domain authority. "Should an AI engine cite this source?" needs all three.

---

## 1. CORE-EEAT (content quality, 80 items)

### GEO Score (CORE) = (C + O + R + E) / 4 = **51 / 100 — Low**

| Dim | Score | Highlights |
|---|---|---|
| **C — Contextual Clarity** | 70 | ✅ C01 intent, C03 query coverage, C06 audience ("$3M–$30M operators"), C07 coherence · ⚠ C02 answer-first (marketing hero buried), C04/C05/C08/C09/C10 partial |
| **O — Organization** | 55 | ✅ O04 lists, O06 chunking, O07 emphasis · ❌ **O01 heading hierarchy (no H1, H2→H4 skip)**, O10 multimedia (1 image) · ⚠ O05 schema present but Article boilerplate, O03 no true comparison tables |
| **R — Referenceability** | 40 | ✅ R01 data precision, R07 entity precision, R08 internal-link graph · ❌ **R02 citation density (≈0 external cites)**, R03 source hierarchy, R04 evidence-claim, R05 methodology, **R10 content consistency → VETO** |
| **E — Exclusivity** | 40 | ✅ E06 gap filling (niche GEO topics) · ⚠ E01 case-study "data" unsourced, E04/E07/E08/E09/E10 partial · ❌ E02 no named framework, E03 no primary research, E05 no original visuals |

### SEO Score (EEAT) = (Exp + Ept + A + T) / 4 = **29 / 100 — Poor**

| Dim | Score | Highlights |
|---|---|---|
| **Exp — Experience** | 35 | ✅ Exp07 before/after + Exp08 quantified (case studies) · ❌ Exp02/04/06/09/10 — no first-hand proof, screenshots, problems, or limitations |
| **Ept — Expertise** | 30 | ✅ Ept03 vocabulary · ❌ **Ept01 author identity (no bylines)**, **Ept02 credentials**, Ept05 methodology, Ept10 editorial process |
| **A — Authority** | 5 | ❌ Almost total fail: A01 backlinks, A02 media, A07 Knowledge Graph, A08 entity consistency all absent; only A05 brand-recognition partial |
| **T — Trust** | 45 | ✅ T01 legal (Privacy+Terms), T03 HTTPS/HSTS, T07 no ads · ❌ T05 editorial policy, T06 corrections, T08 YMYL disclaimers (revenue claims), T09 reviews · ⚠ T02 contact (email+Calendly, no address), T04 N/A |

### CORE-EEAT Total (unweighted) = (51 + 29) / 2 = **40 / 100 — Low**

### 🚫 VETO TRIGGERED — R10 (Content Consistency)
The site's data **contradicts itself**: `/plans` shows tier 1 at **$97** while Product schema says **$47**, `SoftwareApplication` says **$0**, and the Organization `hasOfferCatalog` says **$47/$497/$1997** — plus the identical boilerplate Article block (wrong headline/dates on every post) and two 404 links (`/contact`, `/feed.xml`). Per aaron's rubric, a veto fail activates the **Critical Fail Cap** — the reported quality score is **capped and cannot be presented as "Medium/Good"** until the price contradiction is resolved. C01 (clickbait) and T04 (affiliate disclosure) do **not** veto (title delivers; no affiliate links).

---

## 2. CITE (domain authority, 40 items)

### CITE Score = C×0.35 + I×0.20 + T×0.25 + E×0.20 = **27 / 100 — Low**

| Dim | Weight | Score | Why |
|---|---|---|---|
| **C — Citation** | 35% | 0 | No measurable referring-domain volume/quality, AI-citation frequency, or editorial links yet (sub-2-yr-old domain) |
| **I — Identity** | 20% | 15 | ✅ I04 schema coverage (server-rendered on all pages = 10) · ⚠ I03 brand SERP partial · ❌ I01 Knowledge Graph, I05 author entities, I06 tenure (<5yr), I07 cross-platform consistency, I09 unlinked mentions |
| **T — Trust** | 25% | 70 | ✅ All 3 veto items PASS — **T03 link-traffic coherence**, **T05 profile uniqueness**, **T09 no penalty/deindex** · ✅ T07 security, T08 freshness · ❌ T10 review signals |
| **E — Eminence** | 20% | 30 | ✅ E04 AI-crawler-friendly + fast, E08 topical breadth · ⚠ E05 multi-platform, E07 long-tail · ❌ E01/E02 organic visibility/traffic, E06 media coverage, E09 geo reach |

**No CITE veto triggered** — the trust/manipulation veto items (T03, T05, T09) all pass cleanly. The 27 is a *youth-and-obscurity* score, not a *manipulation* score: the domain is clean, just not yet referenced or recognized.

---

## 3. Combined verdict (CORE-EEAT + CITE = 120-item picture)

| Layer | Score | Band |
|---|---|---|
| GEO content (CORE) | 51 | Low |
| SEO source (EEAT) | 29 | Poor |
| Domain authority (CITE) | 27 | Low |

**"Should AI engines cite this source?"** — *Not reliably yet.* The content is structurally GEO-aware (strong C/O, good internal graph) but fails the referenceability and credibility layers that aaron's framework weights for citation trust: no sourced claims (R02–R05), no named authors (Ept01/02), no entity recognition (A07/I01), and a self-contradicting price (R10 veto).

### aaron-style priority fixes (veto first, then highest-weighted dims)
1. **Resolve R10 (veto):** unify all schema prices with the live page. Removes the cap.
2. **R02–R05:** add inline citations + sources to every statistic and case study; document methodology.
3. **Ept01/Ept02:** real named authors with bios/credentials on all content.
4. **O01:** add a single `<h1>`, fix H2→H4 skip.
5. **I01/A07:** create a Wikidata item (Knowledge Graph anchor) — the highest-leverage CITE-Identity fix.
6. **T05/T06/T08:** publish editorial policy, corrections policy, and YMYL/revenue-claim disclaimers.

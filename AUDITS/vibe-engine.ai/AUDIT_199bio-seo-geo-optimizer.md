# SEO/GEO Audit — `claude-skill-seo-geo-optimizer` (199-biotechnologies)

**Engine:** Python stdlib scripts (`scripts/audit_report.py --format all`)
**Type:** Executable — *actually run* against the saved homepage HTML (this skill audits **local files**, not live URLs)
**Date:** 2026-06-09 · Raw output: [199bio-report/audit_report.json](199bio-report/audit_report.json) · [audit_report.md](199bio-report/audit_report.md) · [audit_report.html](199bio-report/audit_report.html)

## Result: **68 / 100 (C — Poor)** — ⚠ unreliable, see caveats

This skill orchestrates content-structure, metadata, keyword, and entity analyzers on a single HTML file. On vibe-engine.ai's homepage it produced a 68, **but two of its analyzers crashed on its own internal bug**, so the score is artificially depressed and partly wrong.

### What it found (valid)
| Section | Finding |
|---|---|
| Keywords | 929 words; 10 primary / 15 semantic / 10 long-tail / 15 question keywords; 13 "voice-search-ready" questions |
| Entities | 6 organizations, Knowledge-Graph-ready=Yes |
| Top critical item | "Add credentials to author name (MD, PhD, etc.) for citation boost" — **agrees** with the native E-E-A-T finding (no named/credentialed authors) |

### ⚠ Caveats — do not trust the 68 at face value
1. **Script bug:** content-structure and metadata analyzers both errored with `name 'has_faq_schema' is not defined` — a defect in the skill's own code. These sub-scores were lost, dragging the composite down.
2. **False negative — "No JSON-LD schema found":** the script's schema detector failed, but the raw HTML *does* contain multiple `application/ld+json` blocks (independently confirmed by GLINCKER and the native schema subagent: Organization, WebSite, SoftwareApplication, FAQPage, etc.). **The site has rich schema.**
3. **Naive entity extraction:** it mislabelled phrases like *"our SEO agency"* and *"You already have an SEO agency"* as organizations, and *"tracking AI citations"* as a person/author — these are extraction errors, not real entities.
4. **Single static file only:** this engine never crawls; it judged the homepage HTML in isolation (no glossary, blog, schema-rich inner pages).

## Interpretation
Useful as a **local pre-publish linter** (keyword density, question coverage, entity hints) run on a file before deploy. Its 68 is **not** a credible site-level GEO score for vibe-engine.ai — the two analyzer crashes plus the schema false-negative make it the least reliable of the five engines here. The one signal worth keeping: it independently flagged the missing author credentials.

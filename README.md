# SEO-GEO — Claude SEO/GEO skill repos + vibe-engine.ai audit

This workspace clones five public SEO/GEO Claude-skill repos (one folder each) and runs each one's audit against **vibe-engine.ai**.

## Repos (one folder each)
| Folder | Source | What it is | Runnable here? |
|---|---|---|---|
| [claude-seo/](claude-seo/) | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 25 sub-skills / 18 agents, `/seo audit`, falsifiable findings | methodology (skills collide with active set) |
| [seo-geo-claude-skills/](seo-geo-claude-skills/) | [aaron-he-zhu/seo-geo-claude-skills](https://github.com/aaron-he-zhu/seo-geo-claude-skills) | 20 skills, `/aaron:`, CORE-EEAT (80) + CITE (40) | methodology |
| [geo-seo-claude/](geo-seo-claude/) | [zubair-trabzada/geo-seo-claude](https://github.com/zubair-trabzada/geo-seo-claude) | 13 skills / 5 agents, `/geo audit` — **the installed native skill** | ✅ ran (5 subagents) |
| [claude-skill-seo-geo-optimizer/](claude-skill-seo-geo-optimizer/) | [199-biotechnologies/claude-skill-seo-geo-optimizer](https://github.com/199-biotechnologies/claude-skill-seo-geo-optimizer) | Python stdlib scripts, audits local HTML files | ✅ ran (python) |
| [geo-audit-action/](geo-audit-action/) | [GLINCKER/geo-audit-action](https://github.com/GLINCKER/geo-audit-action) | GitHub Action / `@glincker/geo-audit` npm CLI, 20 rules | ✅ ran (npx) |

> The GitHub Marketplace "GEO Audit – AI Readiness Score" action resolves to `GLINCKER/geo-audit-action`. The Twitter/X link (@sairahul1) is context, not a repo. `ArtSabintsev/geo-audit-skill` does not exist (404).

## The audit
**→ [AUDITS/vibe-engine.ai/README.md](AUDITS/vibe-engine.ai/README.md)** — master synthesis + 30-day action plan, with one report per engine.

**Headline:** vibe-engine.ai scores **A (95) on on-page AI-readiness** but only **58 (native) / 40 (content quality) / 27 (domain authority)** once off-site authority and credibility are weighted — plus three concrete schema-integrity bugs (price mismatch, boilerplate Article schema, broken /contact + /feed.xml). It's a technically GEO-ready 2024 startup that isn't yet a recognized, trusted entity.

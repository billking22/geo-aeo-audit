# GEO/AEO Audit Skill

Codex skill for auditing and improving AI crawler readability, GEO/AEO quality, and crawler-visible SEO semantics for modern websites.

## What It Covers

- AI crawler and Markdown extraction readability
- Server-rendered facts such as AUM, dates, product names, and official links
- Semantic HTML, headings, link text, accessible names, and structured data
- `/llms.txt` strategy for visual-heavy or product-heavy sites
- Visual noise from animations, counters, decorative images, carousels, and logo walls
- Critical content visibility for FAQ, product details, risk notes, pricing, compliance copy, and other SEO/AEO-critical text
- Maintenance patterns for shared content sources across UI, metadata, JSON-LD, sitemap, and `/llms.txt`

## Key Principle

Important text should be crawler-visible. If content matters for search engines, AI crawlers, or answer engines, keep it in server-rendered HTML where possible. For accordions, tabs, drawers, and mobile disclosures, prefer CSS-controlled visibility over conditional rendering that unmounts the text.

## Files

- `SKILL.md`: core skill workflow and trigger guidance
- `references/geo-aeo-checklist.md`: deeper implementation and audit checklist
- `agents/openai.yaml`: UI metadata for the skill

## Typical Use

Ask Codex to use this skill when a site has unclear AI crawler output, messy SEO/AEO semantics, missing `/llms.txt`, noisy Markdown extraction, hidden FAQ answers, client-only facts, empty icon links, or duplicated product copy that can drift across pages.

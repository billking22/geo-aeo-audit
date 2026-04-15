---
name: geo-aeo-audit
description: Audit and improve a website for GEO/AEO, SEO metadata, AI crawler readability, llms.txt, structured data, server-rendered facts, semantic HTML, accessible names, and Markdown extraction quality. Use when a user asks about generative engine optimization, answer engine optimization, AI search/readability, crawler output looking unclear, messy tags, missing or confusing SEO, llms.txt usefulness, or maintaining AI-facing site content.
---

# GEO/AEO Audit

## Goal

Make the page easy for search engines, AI crawlers, answer engines, and Markdown extractors to understand without damaging the visual experience, animation, or product design.

## Workflow

1. Inspect the crawler-visible output first.
   - Use the user's pasted Markdown scrape when available.
   - Otherwise compare raw HTML, rendered text, metadata, JSON-LD, sitemap, robots, and any existing `/llms.txt`.
   - Treat crawler output as the ground truth for AEO quality, not the browser screenshot.

2. Separate three layers.
   - Canonical knowledge: company description, products, metrics, dates, official links, FAQ, legal or risk language.
   - Semantic layer: `title`, description, headings, links, lists, alt text, structured data, accessible names, server-rendered content.
   - Visual layer: animation text, decorative images, counters, logo walls, carousels, icon-only links, duplicated desktop/mobile layouts.

3. Fix facts at the server boundary.
   - Server render important metrics and dates so crawlers do not see zero, placeholders, or loading states.
   - Cache external API facts with a short revalidate window and a nonzero fallback when appropriate.
   - Keep client animation as a visual overlay; do not make animated intermediate values the only text node.

4. Make AI-readable content explicit.
   - Add a concise hidden or visible summary near complex visual sections.
   - Use one clear page H1 that says what the product/company is.
   - Give icon-only links accessible names and preferably hidden text.
   - Use descriptive CTA text instead of empty links.
   - Keep important explanatory content in the DOM even when it is visually collapsed. For FAQ, product details, risk notes, eligibility rules, pricing, metrics, and compliance copy, prefer CSS-hidden or accordion-disclosed content over conditional rendering that unmounts the text.
   - Add JSON-LD for Organization, WebSite, navigation, products, FAQs, articles, and measurable facts where relevant.

5. Reduce visual noise in extraction.
   - Decorative images should have empty alt, `aria-hidden`, and `data-nosnippet`.
   - If a Markdown extractor still lists them, render purely decorative raster/SVG assets as CSS backgrounds.
   - If animated split text is extracted as spaced characters, render characters through CSS content or keep a clean semantic duplicate and hide the visual text from assistive/crawler surfaces.
   - If a counter animation leaks mid-animation values, keep the final value as the real text node and render animated values through CSS content or a non-semantic visual layer.

6. Add `/llms.txt` when the site is visual-heavy or product-heavy.
   - Treat it as an AI-facing summary, not a replacement for semantic HTML, metadata, sitemap, robots, or JSON-LD.
   - Generate it from shared content/data when possible.
   - Include canonical URL, company summary, products, official links, important live facts, and AI reading notes.

7. Make maintenance sane.
   - Avoid duplicating product copy across desktop/mobile components, metadata, JSON-LD, and `/llms.txt`.
   - Prefer shared content modules such as `src/content/site.ts`, `src/content/products.ts`, and `src/content/partners.ts`.
   - Render UI, metadata, structured data, and `/llms.txt` from the same source of truth.

8. Validate.
   - Run type/build checks used by the repo.
   - Locally fetch `/`, `/llms.txt`, sitemap, and key pages.
   - Search rendered HTML for zero placeholders, loading text, duplicate H1s, empty links, missing collapsed FAQ answers, noisy split text, and intermediate animation values.
   - Re-run the external AI/Markdown crawler if available and compare before/after.

## When Auditing

Start findings with the highest-risk crawler confusions:

- Incorrect facts: zero AUM, stale dates, missing product names, wrong canonical URL.
- Ambiguous identity: weak H1, unclear title/description, duplicate or conflicting summaries.
- Empty or misleading links: icon-only anchors, CTA links with no text, image-only product cards.
- Missing collapsed content: FAQ answers or important copy hidden behind client-only conditional rendering.
- Visual noise: decorative images, logo walls, carousels, split text, counters.
- Maintenance drift: repeated copy in multiple components and metadata files.

For a deeper checklist, read `references/geo-aeo-checklist.md`.

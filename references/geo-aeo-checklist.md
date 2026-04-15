# GEO/AEO Checklist

Use this checklist when auditing a real site or implementing fixes.

## Inputs

- Pasted Markdown scrape from an AI crawler or browser reader
- Raw HTML from `curl -s URL`
- Rendered text from Playwright, browser devtools, or crawler output
- Metadata from the document head
- JSON-LD scripts
- `robots.txt`, `sitemap.xml`, `manifest.json`, and `/llms.txt`
- Desktop and mobile routes if server-side device branching is used

## Page Identity

- Exactly one clear semantic H1 per page.
- The H1 should identify the company/product and category, not only a slogan.
- Title and description should match the page purpose and canonical URL.
- Metadata, visible summary, JSON-LD, and `/llms.txt` should not contradict each other.
- Avoid multiple visual H1s for decorative typography; use `div`/`p` for visual-only headings when a clean H1 already exists.

## Critical Content Visibility

- Keep important copy in the DOM even when it is not visually expanded.
- Avoid conditionally rendering or unmounting SEO/AEO-critical text after client state changes.
- FAQ answers, product details, pricing, risk notes, eligibility rules, metrics explanations, compliance copy, and "how it works" text should be present in server-rendered HTML where possible.
- For accordions, tabs, drawers, and mobile-only disclosures, prefer CSS-controlled visibility (`hidden`, `display`, `max-height`, transforms, `sr-only`, or animation classes) over `{isOpen && <Answer />}` when the content is important for crawlers.
- Use `aria-expanded`, `aria-controls`, and stable IDs for interactive disclosure UI.
- Do not add FAQPage JSON-LD for answers that are absent from the page HTML.
- It is fine to conditionally render purely decorative UI, heavy media, charts, or authenticated/private content.

## Live Facts and Metrics

- Server render important live numbers.
- Use framework caching or ISR/revalidate for API-backed values.
- Use a reasonable nonzero fallback only when the business accepts it.
- Never let crawlers see `0`, `--`, `loading`, skeleton text, or animated intermediate numbers as the primary fact.
- Include a machine-readable sentence near the metric, for example: `Company processes $X in assets under management as of DATE.`
- If the visual value animates, keep the final value in a stable text node and render animated values through CSS content, canvas, SVG text, or another visual-only layer.

## Links and CTAs

- Icon-only anchors need `aria-label` and hidden text.
- Product card links need descriptive text such as `Open BB Prime`.
- Avoid empty anchors and image-only links in crawler-visible HTML.
- External links should use canonical official URLs.
- Footer and header social links should have stable labels.

## Visual Noise

- Decorative images: empty alt, `aria-hidden`, `data-nosnippet`.
- If a Markdown extractor still emits decorative images, render them as CSS backgrounds.
- Logo walls and carousels should have a concise text summary before or near the visual wall.
- Duplicated carousel items should be hidden from extraction when possible.
- Split-letter animation should not expose characters as separate text nodes.
- SVG paths are usually fine visually but can bloat raw HTML; avoid using SVG text for core copy unless it has semantic text nearby.

## Structured Data

- Add Organization JSON-LD with `name`, `url`, `logo`, `description`, `sameAs`, and relevant `knowsAbout`.
- Add WebSite JSON-LD.
- Add ItemList or Offer/WebApplication entries for products.
- Add Article/BlogPosting for blog posts.
- Add FAQPage for FAQ content that is actually present on the page. If FAQ answers are in accordions, keep answers mounted and hide them with CSS when collapsed.
- Include important facts with `additionalProperty` or appropriate schema fields when useful.
- Keep JSON-LD generated from shared content data to avoid drift.

## `/llms.txt`

- Use when the site is visual-heavy, animation-heavy, product-heavy, or has business-critical facts.
- Keep it concise and factual.
- Include:
  - Site name and canonical URL
  - One-sentence company/product summary
  - Current important metrics if they can be server fetched
  - Product list with official URLs
  - Official social/docs links
  - AI reading notes for visual elements that should not be over-interpreted
- Do not rely on it as the only AEO layer. Semantic HTML and JSON-LD still matter.
- Generate it dynamically from shared content modules where possible.

## Maintenance

- Move repeated copy into shared content modules.
- Render desktop/mobile components from the same data.
- Render metadata, JSON-LD, sitemap, and `/llms.txt` from the same product/site definitions.
- Keep page-specific copy near route-level metadata only when it is truly page-specific.
- Add short validation commands or smoke checks for crawler-facing output.

## Practical Search Patterns

Use these patterns in the repo:

```bash
rg -n "<h1|aria-label|<img|motion\\.img|data-nosnippet|application/ld\\+json|metadata|llms.txt|sitemap|robots" src public
rg -n "loading|0\\.00|--|Coming soon|href=['\"]\\s*['\"]|alt=['\"](Img|image|.*Img)['\"]|\\{.*&&|return null|display: none" src
rg -n "FAQ|faq|accordion|collapse|isOpen|expanded|tabs|drawer" src
curl -s http://localhost:PORT/ | rg -o "\\$[0-9][0-9,.]*|<h1|aria-label|loading|hero-left|base-left"
curl -s http://localhost:PORT/llms.txt | sed -n '1,120p'
```

## Output Shape

When reporting to the user:

- State whether there are major problems first.
- Separate current crawler issues from recommended changes.
- Say which fixes protect facts, which fixes reduce noise, and which fixes improve maintainability.
- Mention that `/llms.txt` is useful but supplemental.
- Call out deployment timing: crawler output will not change until the deployed URL includes the fixes.

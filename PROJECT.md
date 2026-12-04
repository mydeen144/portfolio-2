# Portfolio (sketchboard)
Goal: Personal portfolio + products showcase for Mydeen Pitchai.
Users: Recruiters, clients, search engines / AI search.
Stack: Static HTML/CSS/JS (one big index.html with board + list views), Vercel (cleanUrls), GTM/GA4.
Repo / live link: github.com/mydeen144/portfolio-2 · mydeen-pitchai.vercel.app

## Structure
- index.html: board (world cards, minimap, drawers, tour lists PROJ/TOUR) + list view (#l-work, #l-notes)
- work/*.html: case studies and product pages (fillam, mks-store)
- products/history.html: changelog of own products (filter chips)
- notes/*.html: blog notes (TechArticle + FAQ schema)
- img/: webp images · sitemap.xml · llms.txt · vercel.json

## Done ✅
- "My products" board card (data-card="products"): Fillam + MKS Store + empty "Product 03" slot; plays sketch like "also"
- MKS Store product page with APK download + GitHub code link, FAQ + SoftwareApplication schema
- Product history page; "Built with Claude AI" sections on both product pages
- 2 SEO notes: offline billing app, fair pricing; list-view notes, sitemap, llms.txt updated

## To-do ⏳ (top = next)
- Replace MKS mock screens (img/mks_*.webp) with real test-mode screenshots from the phone
- Real Fillam dates for product history; Chrome Web Store link when live
- New product → add one .mcard in the products card (replace "Product 03"), a work/ page, history entries, sitemap

## Decisions
- 2026-12-04 One "My products" card holding all products (not one card each), so new products just add a tile.
- 2026-12-04 MKS Store: public APK download + code link; Fillam code stays private.
- 2026-12-04 Say "built with Claude AI" in text only (no Claude/Anthropic logo).

## Last session (2026-12-04)
- Added products card, MKS page, history page, 2 notes; fillam drawer removed (board now opens product pages).
- MKS screenshots are HTML mockups of the app UI — swap for real ones.

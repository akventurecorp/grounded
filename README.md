# Grounded 2027

A collective new year's resolution for living alongside another intelligence.

**Live site:** https://akventurecorp.github.io/grounded/

The site used to live at `/grounded2027/`. That old address is kept working by the small [grounded2027](https://github.com/akventurecorp/grounded2027) repo, which only redirects here. Page titles keep the year ("Grounded 2027"); URLs leave it out.

> As we step into the unknown, the most important thing we can do is stay in touch with reality, and each other. Here's to a grounded (and normal) 2027!

A single-page, static site inspired by the [Oxford Futurists](https://oxfordfuturists.org/) practice, a philosophical inquiry into collective creativity between a human artist and a machine intelligence.

## What's inside

- **Hero**: a generative canvas of two intelligences, human (warm, organic) and machine (cool, lattice), intertwining.
- **Manifesto**: revealed word by word as you scroll.
- **Two intelligences**: human and machine co-creation.
- **Stay grounded**: five resolutions for 2027.
- **The constellation**: add your own pledge as a light in the sky (stored only in your browser).
- **Questions, answered**: a short FAQ (also published as FAQPage structured data).
- **A toast at dawn**.

## Tech

One `index.html` with inline CSS and JavaScript, no build step. Fonts come from Fontsource via jsDelivr. The page is responsive and accessible, and it respects `prefers-reduced-motion`.

Search and answer engines: canonical, Open Graph and Twitter tags, a 1200×630 `og-image.png`, JSON-LD (the shared publisher `Organization` `https://akventurecorp.github.io/#organization`, `WebSite`, `WebPage` with `speakable`, `BreadcrumbList`, `Article`, `FAQPage`), `robots.txt` (open to all crawlers, including AI crawlers), `sitemap.xml` and `llms.txt` (plus `llms-full.txt`).

To run it locally, open `index.html` in a browser.

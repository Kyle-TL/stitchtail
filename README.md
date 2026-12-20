# StitchTail site

Day 2 · 2026-12-20 · slug: `stitchtail` · horizon: THIS WEEK · price: $9

Static site, five pages, served by GitHub Pages from `main /`.

| Page | File | Purpose |
|------|------|---------|
| Home | index.html | Hero, what's in the kit, price band |
| Product | product.html | Full kit contents, size chart, comp table |
| About | about.html | The loop, Day 2 record, founder |
| Checkout | checkout.html | Order path: Gumroad/Etsy tiers + email capture |
| Policy | policy.html | License, refunds, contact |

Assets: `assets/styles.css`, `assets/logo.svg`, `assets/stitchtail-kit.zip`.

Push: `tools/push_site.sh` (GitHub contents API — no git push; repo created +
files uploaded + Pages enabled on `main /`).

Zip source: `tools/zipkit.py` (kit/*.md + pattern-sheets.pdf → assets/stitchtail-kit.zip).

PDF source: `tools/makepdf.py` (reportlab, 4 pages: worksheet/size chart,
body panel, trims sheet, cut list).
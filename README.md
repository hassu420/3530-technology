# CreditCore Landing Page

A single-file, production-grade landing page for **CreditCore** by 3530 Technologies — a Loan Origination System built for community banks.

The page mirrors a FinBest-style two-column hero with arched imagery, then continues through about, services, platform highlights, process timeline, FAQ/contact, testimonials, team, and a CTA / newsletter section.

## Preview

Open `index.html` directly in any modern browser, or serve it with a static server:

```bash
# Python
python -m http.server 8000

# Node (npx)
npx serve .
```

Then visit `http://localhost:8000`.

## Project structure

```
creditcore-landing/
├── index.html          # The full page (HTML + inline CSS + inline JS)
├── assets/
│   ├── logo.png        # Brand logo (used in navbar + footer)
│   └── favicon.png     # Browser favicon
├── README.md
├── LICENSE
└── .gitignore
```

## Tech

- Plain HTML5 with inline CSS and vanilla JS — no build step, no dependencies.
- Google Fonts: Playfair Display (display) + DM Sans (body).
- Stock photography pulled at runtime from `source.unsplash.com` with a `loremflickr.com` fallback (no images bundled beyond the logo and favicon).

## Sections

- Top utility bar (address, email, socials)
- Sticky navbar — large centered logo, centered nav links, right-aligned CTA
- Hero — two-column with arched bank-themed photo, decorative shapes, slide indicators
- About — dual-image composition with feature checklist
- Services — 3-card grid (Consumer, Small Business, Online Lending)
- Marquee partner strip
- Platform — 4-card filterable portfolio grid
- Process — 3-step timeline with stat cards and dual imagery
- FAQ — accordion + badge metrics
- Testimonials — 2-card grid with avatars and ratings
- Team — 3-card grid with hover socials
- CTA / newsletter signup
- Footer with brand, links, contact, and socials
- Scroll-to-top floating button

## Deployment

This is a fully static site. Drop the folder onto any static host:

- **GitHub Pages** — push to a repo, enable Pages from the repo settings, point at `main` branch root.
- **Netlify / Vercel** — drag-and-drop the folder, or connect the repo.
- **Cloudflare Pages** — same; build command empty, output directory `.`.

## Credits

- Brand assets © 3530 Technologies LLC.
- Stock images served by Unsplash and LoremFlickr per their respective licenses.

## License

See `LICENSE`.

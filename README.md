# ENODO Global Website

Marketing website for **ENODO Global** — a Human Behavioral Intelligence platform delivering real-time geopolitical and political risk analytics. The site positions ENODO's Intelligence-as-a-Service (IaaS) offering: behavioral intelligence across 180+ countries, designed to flag geopolitical instability, political risk, and market dislocation 6–30 months ahead of conventional models, with NGA-validated methodology.

Live site: [enodoglobal-website.vercel.app](https://enodoglobal-website.vercel.app)

## Repository structure

```
clients/
  index.html          Public marketing site (single-page)
  our-offering.html    Internal strategy brief: verticals, revenue tiers, marketing tactics, partnerships
  vercel.json          Vercel deployment config (clean URLs, no trailing slash)
  ENODO_Logo_*         Brand logo assets
```

The site is static — plain HTML/CSS/JS with no build step or framework. All styling is inlined per page, using CSS custom properties for theming (dark navy/steel palette on the public site, light steel/grid palette on the internal offering page).

### `index.html`

The public-facing marketing page. Covers:

- Hero section with a simulated live risk dashboard
- The problem ENODO solves and why conventional models fail
- The "instability sequence" — ENODO's early-warning methodology
- The platform's layered architecture and forecast horizons (tactical/operational/strategic)
- API/integration positioning
- About, industries served, and credibility/proof points
- Content offer and contact/CTA

SEO/social metadata (Open Graph, Twitter cards, JSON-LD `Organization` schema) and canonical URL are set for the production Vercel domain.

### `our-offering.html`

An internal go-to-market brief (not linked from the public nav) outlining target verticals (defense, energy, hedge funds/PE, crisis PR), pricing tiers, marketing tactics, and channel partnerships.

## Deployment

Hosted on [Vercel](https://vercel.com). `clients/vercel.json` sets `cleanUrls` and disables trailing slashes. Pushing to `main` deploys the production site.

## Local development

No build tooling required — open the HTML files directly in a browser, or serve the `clients/` directory with any static file server:

```bash
npx serve clients
```

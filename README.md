# OmniMACS — Production Website

**Fractional Growth Partner for Platform Startups & B2B Tech Companies.**

Live site: https://omnimacs.com

---

## Overview

This repository hosts the production marketing website for **OmniMACS**, built as a static site with **Jekyll** and deployed via **GitHub Pages**.

### Tech Stack
- **Static Site Generator:** Jekyll (GitHub Pages, `kramdown`, `jekyll-sitemap`)
- **UI & Layout:** Bootstrap 5.3, custom CSS variables (`stylesheets/style.css`)
- **Typography & Icons:** Inter (Google Variable Font), Font Awesome 6.4
- **Lead Capture & Analytics:** HubSpot Forms (EU1) on `/get-proposal/`, Google Tag Manager (GTM) & GA4

---

## Repository Structure

| Path | Purpose |
| :--- | :--- |
| `_config.yml` | Site metadata, production URL, plugins, and `pillars` collection config |
| `_layouts/default.html` | Global shell (head metadata, GTM, sticky navbar, footer, image lightbox modal) |
| `_layouts/pillar.html` | Nested layout for the three core service pillar pages |
| `_pillars/` | Service pillar pages (`growth-strategy`, `growth-architecture`, `growth-engines`) |
| `index.html` | Homepage (hero, trust bar, problem/positioning, pillars, operator advantage, CTA) |
| `why-omnimacs/` | Track record, commercial proof points, and modular sprint overview |
| `get-proposal/` | Form-first qualification page with embedded HubSpot proposal form |
| `stylesheets/style.css` | Brand palette variables, typography utilities, section styles, and SVG watermarks |
| `CNAME` | Custom domain binding for `omnimacs.com` |

---

## Local Development

Ensure Ruby and Bundler are installed, then run:

```bash
bundle install
bundle exec jekyll serve --livereload
```

Preview locally at `http://localhost:4000`.

---

## Deployment Workflow

1. Develop and visually verify changes in the staging repository (`blucrane/OmniMACS-staging`).
2. Promote approved changes to the `main` branch of this repository (`blucrane/OmniMACS`).
3. GitHub Pages automatically builds and publishes to [https://omnimacs.com](https://omnimacs.com).

---

## Development Conventions

- **Links & Assets:** Use Jekyll's `| relative_url` filter for all internal links and local assets; reserve `| absolute_url` for canonical tags, Open Graph metadata, and sitemaps.
- **Styling:** Prefer Bootstrap 5.3 utility classes (`fw-semibold`, `g-4`, `py-5`) and existing CSS variables in `stylesheets/style.css` (`--brand-primary`, `--brand-dark`, `--brand-secondary`) over inline styles.
- **Spelling & Voice:** Use UK/South African English (`optimised`, `specialised`, `organisation`) consistently across all copy.
- **Analytics Events:** Push custom interactions (such as `contact_copy`) to `window.dataLayer` for GTM processing.

---

## Licence & Contact

© 2026 OmniMACS. All rights reserved.  
The source code, copy, bespoke illustrations, and brand assets in this repository are proprietary and may not be copied, redistributed, or reused without prior written permission.

- **Website:** [https://omnimacs.com](https://omnimacs.com)
- **Email:** [hello@omnimacs.com](mailto:hello@omnimacs.com)

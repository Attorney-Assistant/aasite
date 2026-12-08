# Attorney Assistant — Marketing Website

## Architecture

- **Framework:** Astro (SSG, static output) with Tailwind CSS v3
- **Hosting:** Hostinger (Apache/LiteSpeed, `public_html/`)
- **CI/CD:** GitHub Actions builds on push to `main`, then FTP-deploys `dist/` to Hostinger via `SamKirkland/FTP-Deploy-Action`
- **Daily rebuild:** Scheduled at 6 AM EST (cron) to pick up new CMS content
- **Webhook rebuild:** `repository_dispatch` event `hubspot_blog_update` triggers rebuild on HubSpot blog publish

## Content Sources (build-time)

- **HubSpot CMS** — Blog posts (67+), tags, testimonials, landing pages (HubDB). Requires `HUBSPOT_ACCESS_TOKEN` env var.
- **Outrank.so** — AI-generated SEO blog articles, pulled at build time. Requires `OUTRANK` env var (API key from the Outrank "Next.js Blog" integration).
- **BabyLoveGrowth.ai (retired Aug 2026)** — legacy AI SEO articles, frozen as a static archive in `src/data/blg-articles.json` (no API calls; `scripts/freeze-blg.mjs` documents how it was captured).
- **WordPress XML** — Legacy page content imported from `scripts/output/wp-xml-pages.json` (static, not live)
- **Google Places API** — Reviews fetched at build time via `scripts/fetch-google-reviews.mjs`

## Brand

- **Logo:** 2026 rebrand (July 2026) — tri-chevron "A" mountain mark, replacing the old headset/speech-bubble icon. Files in `public/brand/logos/` (`long_*` horizontal, `tall_*` vertical, `*_icon` symbol/favicon).
- **Colors:** Navy `#15385f`, Gold `#f9a62d` (`gold-dark #d98a00` hover, `gold-light #fef6e8`), Blue `#51a6dc`. Source of truth is `tailwind.config.mjs` — verify there before trusting any other doc, including this one. (A newer orange-based palette (`#f59f26`) exists in some design-system references but has not been rolled out to this site; keep using gold here unless told otherwise.)
- **Fonts:** Sora (headings, `font-heading`), Inter (body, `font-body`). Verify against `tailwind.config.mjs`'s `fontFamily` block.
- **Service pillars:** **Staffline** (formerly Impact Assistants) — a dedicated full-time virtual staff member for one firm; always list first when naming both. **Frontline** (formerly Intake 360) — a 24/7 live intake team that answers and signs cases; never call it an answering service. A third pillar, **Backline**, exists in brand architecture only — it is not sold and should never appear in site copy or campaigns.
- **Design tokens:** Dark premium aesthetic, grain-overlay textures, gold dividers, scroll reveal animations (`.reveal` class)

## Key Conventions

- **Containers:** `container-wide` (`max-w-7xl`) and `container-narrow` (also `max-w-7xl` — intentionally same width)
- **Landing pages:** Live under `/lp/` directory, excluded from navigation
- **Blog routing:** `/blog/[slug]` — unified layer merges HubSpot + BLG posts, sorted by date
- **Legacy pages:** Catch-all `[...slug].astro` renders remaining WP XML pages not yet migrated
- **Redirects:** `.htaccess` in `public/` handles legacy URL redirects (old WP paths → new routes)
- **Image optimization:** `scripts/optimize-images.mjs` converts PNG/JPG to WebP; skips `brand/logos`, `legacy`, `wp-content/uploads`

## Environment Variables

Set in `.env` locally and in GitHub repo secrets for CI:

- `HUBSPOT_ACCESS_TOKEN` — HubSpot private app token
- `OUTRANK` — Outrank.so API key (build fails soft without it: Outrank posts are skipped)
- `GOOGLE_PLACES_API_KEY` (secret name: `GOOGLE_MAPS_API`) — Google reviews
- `SITE_URL` — Canonical site URL (defaults to `https://attorneyassistant.com`)
- FTP secrets: `FTP_SERVER`, `FTP_USERNAME`, `FTP_PASSWORD`, `FTP_SERVER_DIR`

## Tracking

- **Meta Pixel:** ID `819356476465129` — `Lead` events on form submissions
- **HubSpot:** Tracking script loaded globally
- **Google Tag Manager:** Loaded globally

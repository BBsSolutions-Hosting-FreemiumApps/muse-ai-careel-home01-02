# Careel — home01 (Muse-fixversie)

Statische placeholder-homepage voor Careel (kunst en groen leven), in drie talen.
Gebouwd als fixronde op de audit van
`careel-front-page-home-01-home-careel-eu-placeholder-versie` (22 december 2026).

## Bestanden

- `index.html` — Nederlands
- `en.html` — English
- `ro.html` — Română
- `style.css` — één stylesheet, geen frameworks; alleen een klein script in de HTML dat de menu's sluit bij een klik elders
- `assets/` — logo, favicon en kaartillustraties (SVG, zelfstandig, geen externe bestanden nodig)
- `llms.txt`, `llms-full.txt`, `robots.txt`, `sitemap.xml`, `agents.md`, `humans.txt` — GEO/SEO-bestanden voor AI en zoekmachines
- `content/` — dezelfde inhoud als markdown per taal (`nl.md`, `en.md`, `ro.md`)
- `STATUS.md` — overdracht en open punten
- `CHANGELOG.md` — wat er in de fixronde is veranderd

De bestanden `index._old-originalhtml` en `style-old.css` zijn de oude referentieversie.
Ze worden nergens gelinkt en horen niet in een deploy thuis.

## Lokaal bekijken

Open `index.html` in een browser, of serveer de map:

```bash
python3 -m http.server 8000
```

## Deploy

Preview: https://muse-ai-careel-home01-02.pages.dev (Cloudflare Pages,
noindex, geen custom domain). Canonical/hreflang wijzen naar
`https://careel.eu/` — controleer eerst of dat het definitieve domein is.
Zie `STATUS.md`.

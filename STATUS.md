# STATUS — Careel home01

Laatst bijgewerkt: 22 december 2026 (Muse, fixronde na audit)

## Stand

- Audit van de placeholderversie gedaan op 22 december 2026; Ben gaf daarna
  opdracht de fix in deze repo (`muse-ai-careel-home01-02`) te zetten.
- Fix staat in deze repo op `main`.
- Preview live sinds 22 december 2026 op https://muse-ai-careel-home01-02.pages.dev
  (Cloudflare Pages-project `muse-ai-careel-home01-02`, met noindex).
  Geen custom domain;
  de echte site is niet aangeraakt. NL/EN/RO live gecontroleerd in de browser.
- Eén builder per ronde: deze ronde was Muse. Volgende ronde pas na Bens akkoord.

## Wat er is gefixt

Zie `CHANGELOG.md`.

## Open punten vóór livegang

1. **Domein controleren.** Canonical, hreflang en Open Graph wijzen naar
   `https://careel.eu/`. Klopt dat als definitief domein, of wordt het
   `home.careel.eu`?
2. **Contactadres bevestigen.** De CTA mailt naar het adres dat op de huidige
   Casa Careel-site staat. Bevestig dat dit het juiste contactadres is.
   De oude contactpagina toont een kapotte formulier-shortcode en wordt
   daarom niet meer gelinkt.
3. **Echte foto's en logo.** De ontbrekende `assets/*.jpg/png` zijn vervangen
   door eigen SVG-illustraties en een tekstlogo, zodat niets gebroken is.
   Vervang ze door het echte logo en echte foto's zodra die er zijn.
4. **Externe bestemmingen.** "Groen Leven" gaat naar
   `backup.artandgreen.careel.eu` (oude inhoud, tarieven 2020) en "Kunst"
   naar `careel.exto.org`. Beslis of die zo blijven of dat er nieuwe
   bestemmingen komen; het woord "backup" in een publieke URL oogt als
   placeholder.
5. **Oude referentiebestanden.** `index._old-originalhtml` en
   `style-old.css` staan nog in de repo als vergelijkingsmateriaal.
   Verwijderen kan zodra Ben dat zegt; ze worden nergens gelinkt.
6. **Thema onthouden** kan niet zonder JavaScript. De pagina volgt nu het
   systeemthema en de schakelaar werkt per bezoek. Wil Ben persistentie,
   dan komt er een klein script bij.

## Controle gedaan

- Alle lokale verwijzingen (HTML, CSS, SVG, markdown) bestaan in de repo.
- Externe links geopend en gecontroleerd op 22 december 2026.
- Eén CSS-bestand met `:root`-variabelen; alleen een klein script dat
  de menu's sluit bij een klik elders. Thema blijft puur CSS.
- GEO/SEO: llms.txt, llms-full.txt, robots.txt, sitemap.xml, agents.md,
  humans.txt en JSON-LD aanwezig (gegenereerd door generate.py).
  Preview blijft noindex via X-Robots-Tag in _headers.

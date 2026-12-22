# CHANGELOG

## 22 december 2026 — fixronde na audit (Muse)

### Blokkers opgelost
- Ontbrekende bestanden toegevoegd: `en.html`, `ro.html` (volledige
  vertalingen), `content/nl.md`, `content/en.md`, `content/ro.md` en
  `assets/` met `logo.svg`, `favicon.svg`, `green-living.svg`, `art.svg`.
  Geen gebroken afbeeldingen of taal-links meer.
- "Over Ons" linkte naar een kalenderpagina; linkt nu naar de
  Over-sectie op de pagina zelf (`#over`).
- "Contact" linkte naar een pagina met een kapotte formulier-shortcode;
  linkt nu naar de contactsectie (`#contact`) met een mailknop.
- CTA "Klaar om te beginnen?" had geen knop; heeft nu een mailknop en een
  knop naar de Over-sectie. Ook de hero heeft nu twee acties.

### Verbeteringen
- `.cards` heeft nu dezelfde `max-width` (64rem) als de rest van de pagina.
- Header-nav heet nu `main-nav` in plaats van `footer-nav`.
- Thema volgt het systeem (`prefers-color-scheme`); de schakelaar wisselt
  naar het andere thema. Nog steeds puur CSS, geen JavaScript.
- Canonical, absolute hreflang, Open Graph, Twitter-card, theme-color en
  favicon toegevoegd.
- Skip-link, zichtbare focus op alle links, `prefers-reduced-motion` en
  geen sticky header op mobiel (die was drie rijen hoog).
- Niet-onderbouwde claim "honderden creatieve mensen" verwijderd.
- Kaarten openen niet meer in een nieuw tabblad; afbeeldingen hebben
  breedte/hoogte en de eerste kaart laadt met voorrang.
- `README.md` uitgeschreven en `STATUS.md` toegevoegd als overdrachtspunt.

## 22 december 2026 — preview op Cloudflare Pages

- Preview gedeployd naar https://muse-ai-careel-home01-02.pages.dev
  (project `muse-ai-careel-home01-02`, noindex via `_headers`/`robots.txt`
  in de deploy, geen custom domain). NL/EN/RO live gecontroleerd.

## 22 december 2026 — aanpassingen op verzoek van Ben

- Copyrightregel "© 2006–2026 Careel" uit de footer verwijderd (alle talen).
- Licht/donker-knop staat nu links in de header, en dezelfde knop staat
  ook links in de footer. Beide knoppen bedienen dezelfde schakelaar.
- Preview opnieuw gedeployd naar https://muse-ai-careel-home01-02.pages.dev
- Footer-knop liet de pagina naar boven springen (focus op de checkbox
  bovenaan); checkbox staat nu fixed, dus de pagina blijft staan.
- Footer-knoppen "Over Ons"/"Contact" vervangen door dezelfde knoppen
  als in de CTA erboven: "Stuur een e-mail" en "Meer over Careel"
  (vertaald in EN/RO). Header blijft Over Ons/Contact.
- CTA-knoppen "Stuur een e-mail"/"Meer over Careel" uit de
  "Klaar om te beginnen?"-sectie verwijderd (staan al in de footer).
- Hamburger-menu rechtsboven (puur HTML/CSS via details/summary):
  begint met de taal-switch, daarna Over Ons, Contact en de
  licht/donker-knop. Volledige taal-switch uit de header gehaald.
- In de header tussen logo en Over Ons een vlag-uitklap met de
  huidige taal en de andere talen (inline SVG-vlaggen, omdat
  emoji-vlaggen op Windows als letters renderen).
- Licht/donker-knop in de header verplaatst naar links van het
  hamburger-menu; footer-knop blijft links staan.
- Knoppen "Verken Groen Leven"/"Verken Kunst" onder de intro-tekst
  verwijderd en in het hamburger-menu gezet, boven Over Ons en
  Contact (na de taal-switch). De categoriekaarten blijven staan.
- Menu's (vlag-uitklap en hamburger, header én footer) klappen nu in
  bij een klik elders op de pagina, op een link in het menu, of met
  Escape (klein inline script; thema blijft puur CSS).
- Over Ons/Contact in header en footer gecentreerd tussen vlag en
  licht/donker-knop (grid: 1fr auto 1fr; op smaller scherm eigen rij).
- Footer ziet er nu hetzelfde uit als de header (logo+vlag links,
  Over Ons/Contact midden, licht/donker + hamburger rechts; panelen
  openen omhoog). "Stuur een e-mail"/"Meer over Careel" staan in het
  footer-menu.
- GEO/SEO-bestanden toegevoegd en gelinkt onder de licht/donker-knop
  in het footer-menu: llms.txt, llms-full.txt, robots.txt (AI-crawlers
  welkom), sitemap.xml (met hreflang), agents.md en humans.txt.
  Plus JSON-LD (Organization/WebSite/WebPage) in de head.
  Preview blijft noindex via X-Robots-Tag; robots.txt is voor live.
- In de footer zijn Over Ons/Contact in het midden vervangen door één
  "Stuur een e-mail"-knop (vertaald in EN/RO). Header houdt Over
  Ons/Contact. Mail/Meer-knoppen uit het footer-menu gehaald om
  dubbelingen te voorkomen.
- Footer rustiger: alleen een klein vlaggetje (klikbaar, zelfde
  uitklap) in plaats van de witte taal-pill, en een subtiele
  licht/donker-knop (transparant, dunne rand) in plaats van de witte
  pill. Header blijft zoals hij was.
- In het footer-menu staan "Voor AI en zoekmachines" en de
  GEO/SEO-links nu bovenaan, boven de taal-switch, in plaats van
  onder de licht/donker-knop.

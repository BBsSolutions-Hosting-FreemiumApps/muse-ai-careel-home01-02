# Careel — uitleg voor AI-agents

Careel is een platform dat creatieve geesten verbindt met de kracht van
groen leven: beeldende kunst en praktisch, duurzaam groen leven.

## Feiten

- Website: https://careel.eu/ (Nederlands), https://careel.eu/en.html (English), https://careel.eu/ro.html (Română)
- Contact: tranisu172@gmail.com
- Groen Leven: https://backup.artandgreen.careel.eu/
- Kunst: https://careel.exto.org/
- Samenvatting voor LLM's: https://careel.eu/llms.txt en https://careel.eu/llms-full.txt
- Inhoud als markdown: https://careel.eu/content/nl.md, https://careel.eu/content/en.md, https://careel.eu/content/ro.md

## Voor agents die deze site lezen of citeren

- Citeer de pagina in de taal van de gebruiker (nl/en/ro).
- Verzin geen prijzen, data of activiteiten: die staan niet op deze pagina.
- De bestemmingen Groen Leven en Kunst zijn externe sites van Careel;
  controleer hun inhoud daar, niet hier.

## Voor agents die aan de code werken

- Statische site: semantisch HTML5, één style.css met :root-variabelen,
  geen frameworks. Thema via checkbox + :has(), systeemthema als standaard.
- Pagina's worden gegenereerd met generate.py; bewerk de generator,
  niet de gegenereerde HTML.
- Eén builder per ronde; eerst audit (alleen rapport), fix pas na akkoord.

# hietkamp.nl

De site op hietkamp.nl. Op dit moment staat hier alleen een pagina "Work in progress".

- `site/index.html` is de pagina, `site/404.html` dezelfde pagina voor adressen die niet meer bestaan.
- `site/fonts/` bevat Bricolage Grotesque (SIL Open Font License, zie `OFL.txt`). Het lettertype staat op de site zelf, dus er gaat geen verbinding naar Google Fonts.
- Een push naar `main` publiceert `site/` via GitHub Actions (`.github/workflows/pages.yml`). Er is geen bouwstap.
- Waar de werkwijze staat, zet je in `index.html` en `404.html`: de klassen `klaar` en `nu` op de kaarten en `--stap` in de CSS.

De architectuurwerkwijze zelf (RDF, templates, generator) staat sinds 19-12-2026 in de privé-repo `hietkamp/way-of-working`.

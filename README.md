# Prototype website P. de Vries Bos- en Landschapsverzorging

Klikbaar prototype van de nieuwe website (CAD-1013, Cadform x Elderhorst Media).
Stand van 11 december 2026, omgezet vanuit het ontwerpcanvas.

## Openen

- **Online:** zet GitHub Pages aan via *Settings → Pages → Deploy from a branch → `main` / root*.
  Na een minuut staat het prototype op `https://<account>.github.io/<repo>/`.
- **Lokaal:** start in deze map `python3 -m http.server` en open http://localhost:8000.
  Dubbelklikken op een .html-bestand werkt ook: elke pagina is volledig zelfstandig.

## Pagina's

| Bestand | Pagina |
|---|---|
| `index.html` | Homepage |
| `bomen-rooien.html`, `boomverzorging.html`, `bosonderhoud.html` | Diensten |
| `stormschade.html`, `essentaksterfte.html` | Thema's |
| `over-ons.html`, `materieel.html` | Over ons |
| `projecten.html`, `project.html` | Projecten (overzicht en detail) |
| `vacatures.html`, `vacature.html` | Werken bij (overzicht en detail) |
| `hout-en-snippers.html` | Hout en snippers (formulier) |
| `contact.html` | Contact |
| `prototype-sitemap.html` | Sitemap van het prototype |

## Goed om te weten

- **Niet indexeerbaar:** elke pagina heeft `noindex, nofollow`, zodat Google het prototype niet oppikt
  naast de echte site. Voor de livegang moet die tag er weer uit, want alle pagina's van de echte site
  moeten indexeerbaar zijn.
- **Formulieren** versturen niets: ze tonen alleen de bevestiging.
- **Natuurbouw** linkt nog naar een tijdelijk anker (`#van-oostrum-westbroek`) in plaats van naar de site
  van Van Oostrum Westbroek.
- **Placeholders** (grijze vlakken met `[Foto …]`) zijn plekken waar nog beeld moet komen.

## Opbouw

Elke pagina is één zelfstandig HTML-bestand: foto's, logo en video staan er als data-URL in, net als de scripts.

- De opmaak staat in een `<template>`, de logica (menu, carrousel, lightbox, filters, responsive gedrag
  onder 1040 px) in `<script type="text/x-dc">`.
- Onderaan elke pagina staan een kleine runtime die de sjablonen rendert en Preact 10 (MIT-licentie).
- Foto's zijn voor het prototype verkleind naar maximaal 1600 px breed.

Design & realisatie [Cadform](https://cadform.nl)

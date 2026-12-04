# PDF Studio

En enkel PDF-app som kjører helt i nettleseren – ingen server, ingen opplasting.

**Åpne appen:** https://soulpou.github.io/El-PDF/

## Installere som app (virker uten nett)

- **PC (Chrome/Edge):** trykk *Installer* i verktøylinja, eller installer-ikonet i adressefeltet. Appen får eget vindu og ikon, og kan velges under «Åpne med» for PDF-filer.
- **Android:** Chrome-menyen → *Installer app* / *Legg til på startskjermen*.
- **iPhone/iPad:** Safari → Del → *Legg til på Hjem-skjerm*.

Etter første besøk virker appen helt uten nett. Når du er på nett, hentes nye versjoner automatisk.

## Funksjoner

**Lese**
- Kontinuerlig rulling, miniatyrbilder av sider, hopp til side
- Zoom (knapper, Ctrl + hjul / styreflate-knip), tilpass bredde / tilpass side
- Passordbeskyttede PDF-er kan åpnes for lesing

**Tegne og kommentere**
- Penn, overstrekingspenn, rektangel, pil
- Tekstbokser (flere linjer, valgfri størrelse og farge)
- Kommentarer (gule notater) – lagres som ekte PDF-kommentarer som vises i Acrobat, Edge, Preview osv.
- Velg/flytt (V), endre farge/tykkelse på valgt objekt, slett med Delete
- Viskelær
- Kommentar rett på en tegning: når du er ferdig med en strek, et rektangel eller en pil, trykk *Legg til kommentar* (eller Enter). Tegningen får en blå boble – klikk på den for å lese eller endre. Med Velg-verktøyet: dobbeltklikk eller Enter på en tegning.
- Panel med alle kommentarer og tekstbokser

**Kombinere filer**
- *Kombiner* åpner en egen visning der hver PDF vises som et kort med filnavn, forhåndsvisning og antall sider
- Ordne rekkefølgen ved å dra kortene, med ◀ ▶, eller *Sorter A–Å* (smart sortering: «Tegning 2» før «Tegning 10»)
- Velg filnavn, og trykk *Kombiner og lagre* – eller *Kombiner og rediger* for å tegne/kommentere først
- Velger du flere filer i *Åpne*, går appen rett til kombiner-visningen
- I sidepanelet står filnavnet over sidene som kom fra hver fil

**Redigere sider**
- Roter, slett og flytt sider
- Legg til sider fra andre PDF-er (slå sammen dokumenter)

**Annet**
- Angre/gjør om for alt (Ctrl+Z / Ctrl+Y)
- Lagre som ny PDF (Ctrl+S) – tegninger og tekst blir brent inn i sidene
- Fungerer med mus, berøring og penn (f.eks. iPad/Surface)

## Hurtigtaster

| Tast | Verktøy |
|---|---|
| H | Les / bla |
| V | Velg / flytt |
| P | Penn |
| M | Overstrekingspenn |
| R | Rektangel |
| A | Pil |
| T | Tekst |
| C | Kommentar |
| E | Viskelær |
| Ctrl+Z / Ctrl+Y | Angre / gjør om |
| Ctrl+S / Ctrl+O | Lagre / åpne |
| Ctrl + / − / 0 | Zoom inn / ut / tilpass |
| Enter | Kommentar til det du nettopp tegnet / det som er valgt |
| Delete | Slett valgt objekt |

## Kjøre lokalt

Nettlesere tillater ikke PDF.js-workeren fra `file://` i alle tilfeller, så det enkleste er en liten lokal server:

```bash
python -m http.server 8000
# åpne http://localhost:8000
```

## Teknisk

- `index.html` – hele appen (HTML, CSS og JS i én fil)
- `manifest.webmanifest`, `sw.js`, `icons/` – gjør den installerbar og brukbar uten nett (PWA). Øk `VERSION` i `sw.js` når bibliotekene i `lib/` byttes ut.
- `lib/` – [PDF.js](https://github.com/mozilla/pdf.js) 3.11.174 (visning) og [pdf-lib](https://github.com/Hopding/pdf-lib) 1.17.1 (lagring). Lagt inn lokalt så appen virker uten nett.

Annoteringer lagres internt i sidens opprinnelige koordinatsystem (PDF-punkter), så de følger med når sider roteres, og konverteres til PDF-koordinater ved lagring.

## Kjente begrensninger / ideer videre

- Tekst lagres med standardfonten Helvetica: æøå og vanlige vestlige tegn virker, men spesialtegn som ✓ og emoji blir til `?`. (Kan løses ved å bygge inn en Unicode-font.)
- Eksisterende tekst i PDF-en kan ikke redigeres – bare dekkes over/legges til.
- Tegninger blir flate (innbrent) ved lagring; bare kommentarer forblir redigerbare i andre programmer.
- Ideer: tekstsøk, signatur, utfylling av skjema, lagre arbeid automatisk mellom økter.

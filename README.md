# Vendespil

Vendespil (memory) for børn fra 4 til 8 år. Vend to kort ad gangen og find parrene. Kører i browseren på både mobil og computer — `index.html` og en mappe med billeder, ingen afhængigheder.

**Aktuel version: Vendespil 0.4.0**

## Spil som app (fuld skærm)
Åbn spillet på GitHub Pages på mobilen og vælg **Føj til hjemmeskærm** (Safari: Del-knappen, Chrome: menuen ⋮). Så starter det i fuld skærm uden browserlinje og kan spilles offline. På Android kan du også trykke på fuldskærmsknappen øverst.

## Spil
- Tryk på et kort for at vende det. Passer de to kort sammen, bliver de liggende.
- Passer de ikke, vender de om af sig selv efter lidt over et sekund — eller med det samme, når man trykker på næste kort.
- Ingen tid og intet at tabe. Til sidst får man 1–3 stjerner efter antal træk, og rekorden for hver størrelse gemmes.
- **2 spillere:** finder man et par, må man tage en tur mere. Bordets kant og topbaren viser, hvis tur det er.

## Valg i menuen
- **Tema:** Skoven (standard) · Legetøj · Stjernenat · Klassisk (det oprindelige udseende).
- **Billeder:** Dyr · Frugt · Trafik · Havet · Natur · Mad · Sport · Eventyr · Kryb · Hjemme · Farver · Ansigter · Tøj · Musik · Værktøj — eller Blandet.
- **Størrelse:** 4×4 (standard), 5×5 (midterkortet er en fri stjerne) eller 6×6.
- **Spillere:** 1 eller 2.

## Versioner
Navngivning: **Vendespil 0.x.x** — større ændring hæver første x, mindre ændring hæver andet x.

### Vendespil 0.4.0
- Fire temaer: Skoven, Legetøj og Stjernenat er nye, Klassisk er det oprindelige udseende. Gameplayet er uændret.
- Alle 270 motiver som 3D-figurer i de nye temaer, ens på alle telefoner og computere.

### Vendespil 0.3.0
- Menuer, topbar og kort vokser med skærmen, så alt er stort og let at se på tablet, computer og tv.

### Vendespil 0.2.0
- 15 kategorier: nye er Farver, Ansigter, Tøj, Musik og Værktøj.
- Mere kompakt menu på små skærme.

### Vendespil 0.1.0
- Første version: 10 kategorier à 18 billeder, 3 størrelser, 1–2 spillere, stjerner, rekord, lyd, konfetti, app-installation og fuld skærm.

## Filer
- `index.html` – spillet til GitHub Pages (med app-installation).
- `game.html` – samme spil i artifakt-udgaven til Claude.
- `motiver/` – 3D-figurerne, et ark pr. kategori. Fra Microsofts Fluent Emoji (MIT-licens, se `motiver/LICENSE.txt`).

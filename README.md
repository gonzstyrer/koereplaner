# NT Køreplaner

Hurtig og overskuelig knap-oversigt over alle busser, regionaltog og telebusser i **Nordjyllands Trafikselskab (NT)** – baseret på åbne GTFS-data fra Rejseplanen Labs.

**Live side:** https://gonzstyrer.github.io/koereplaner/

## Funktioner
* Opdelt i 6 farvekodede kategorier med NT-farver: **Bybus**, **Regional**, **Lokal**, **Xbus**, **Natbus** (inkl. natkørende Xbusser) og **Telebus**.
* Hurtig søgning på linjenummer, by, kommune eller stoppested samt by-/kommune-filtre og favoritter.
* Interaktiv køreplan-popup med retningsvalg, dagtype (*I dag / Hverdag / Lørdag / Søndag / valgfri dato*), automatisk fremhævning af næste afgang og klikbare stoppesteder.
* **Offline PWA** (kan installeres direkte på mobilen fra GitHub Pages) + GitHub Actions workflow til både ugentlig GTFS-opdatering og **Android `.apk`-byg**.

## Lokal brug
```bash
npm run update:gtfs   # Henter nyeste GTFS.zip fra Rejseplanen Labs og bygger public/data/
npm run serve         # Starter lokal server på http://localhost:4173
```

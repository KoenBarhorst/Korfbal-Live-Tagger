# GitHub Pages-handleiding

Zo publiceer je Korfbal Live Tagger 1.07122026.1.U als website via GitHub Pages.

## Eenmalig instellen

1. Maak op GitHub een repository aan, bijvoorbeeld `korfbal-live-tagger`.
2. Pak `Korfbal-Live-Tagger-1.07122026.1.U.zip` uit.
3. Zet de **inhoud** van de map `Korfbal-Live-Tagger-1.07122026.1.U` in de root van de repository. `index.html` staat dan direct in de root, niet in een submap.
4. Ga in de repository naar **Settings › Pages**.
5. Kies bij **Source** voor **Deploy from a branch**, selecteer de branch (meestal `main`) en de map `/ (root)`, en klik op **Save**.
6. Na een paar minuten staat de app op `https://<gebruikersnaam>.github.io/<repository>/`.

## Een nieuwe versie plaatsen

1. Vervang de bestanden in de repository door de inhoud van de nieuwe releasemap.
2. Commit en push de wijzigingen.
3. Open de site opnieuw. De service worker haalt de nieuwe versie op; sluit de app helemaal af en open hem opnieuw als je nog de oude versie ziet.

## Goed om te weten

- Wedstrijdgegevens staan in de browser van het apparaat, niet op GitHub. Publiceren of bijwerken van de site wist geen wedstrijden.
- De installatie als webapp en het offline gebruik werken alleen via `https://` (GitHub Pages) en niet als je `index.html` als los bestand opent.
- Zie [INSTALLEREN-ALS-WEBAPP.md](INSTALLEREN-ALS-WEBAPP.md) om de app op een telefoon of tablet te zetten.

# Korfbal Live Tagger

Versie 1.10122026.5.U — 10 december 2026

Korfbal Live Tagger is een webapp om tijdens een korfbalwedstrijd kansen, doelpunten, balbezit, wissels, time-outs, kaarten en highlights vast te leggen. Na de wedstrijd analyseer je één of meerdere wedstrijden, met xG (expected goals), heatmaps, scoreverloop en een afdrukbaar rapport.

De vormgeving is vernieuwd volgens de gepubliceerde visuele richtlijnen van Tractie. De bestaande korfbalfunctionaliteit, berekeningen, gegevensopslag, import en export zijn behouden. Om de app zelfstandig en offline bruikbaar te houden, gebruikt deze release geen externe Tractie-package.

## Gebruik

1. Open `index.html` in Safari, Chrome of Edge, of open de gepubliceerde GitHub Pages-site.
2. Kies **Nieuwe wedstrijd starten** en doorloop de stappen Teams, Spelers, Opstelling en Start. Bij Start kies je welk vak als eerste in de aanval staat. De thuisploeg begint de 1e helft met de bal, de uitploeg de 2e helft.
3. Tik tijdens de wedstrijd op het veld om een kans vast te leggen. Weet je bij een kans van de tegenstander niet wie verdedigde, kies dan **Onbekend**. De knoppen links staan in de groepen Klok, Wissels & kaarten en Overzicht. Houd je de tablet rechtop (weergave Tablet), dan staan de live statistieken onder het veld. Tijdens een helft blijft het scherm aan, als de browser dat ondersteunt.
4. In de rust staat boven het veld een herinnering om een back-up op te slaan.
5. Download na afloop **Alles downloaden (.zip)**: de CSV, de back-up, het xG-profiel en een Excelbestand met de highlights. Een groen vinkje op een knop laat zien dat dat bestand na het einde van de wedstrijd al is gedownload.
6. Laad voor de analyse via **Historische wedstrijd(en) laden** de bestanden van één of meer wedstrijden. Onder **Rapport** maak je een PDF voor je spelers. Elke pagina toont bovenaan de wedstrijd (of bij meerdere wedstrijden de periode) en onderaan een korte uitleg van K, G, xG en Goals − xG. Bij minder dan 3 kansen staat buiten de zonekaarten goals/kansen, bijvoorbeeld 1/2. Zonekaarten tonen altijd percentages in de percentagestand; bij minder dan 3 kansen zijn die minder betrouwbaar en herkenbaar aan een sterretje en een grijze zone.
7. Via **Historische wedstrijden samenvoegen** kun je meerdere CSV-wedstrijden en JSON-xG-profielen selecteren en als één JSON-bestand downloaden. De bestandsnaam begint met de lokale datum van downloaden (`JJJJ-MM-DD`). Laad het bestand later via **Historische wedstrijd(en) laden**. Ook eerder samengevoegde bestanden kunnen worden toegevoegd. Het bundelbestand bevat wedstrijd- en spelergegevens: bewaar en deel het zorgvuldig. Oudere versies van de app kunnen dit bundelformaat niet inlezen.

Bij onderdelen met een i-knop staat uitleg in de app zelf.

In de historische analyse en het rapport volgen aanval- en verdedigingsminuten de vakrol en geregistreerde wissels; onvolledige oudere bestanden kunnen afwijkingen geven. **Wist je dat?** toont aanvullende inzichten over schotvolgorde en aanvalstijd als die gegevens beschikbaar zijn.

## Gegevens en privacy

- Alle gegevens blijven in de browser op het apparaat. Er gaat niets naar een server.
- Een afgelopen wedstrijd blijft op het apparaat staan totdat je een nieuwe wedstrijd start. Open hem via **Afgelopen wedstrijd openen** om de bestanden alsnog te downloaden.
- De app onthoudt per wedstrijd welke bestanden je hebt gedownload, ook na het herladen. Een back-up of ZIP telt als veilige kopie als hij na de laatste wedstrijdactie is gemaakt. Anders waarschuwt de app bij **Terug naar startscherm** en **Nieuwe wedstrijd starten**.
- Op iPhone en iPad hebben Safari en de webapp op het beginscherm elk een eigen opslag. Zet een wedstrijd over met **Back-up opslaan** en **Back-up herstellen**.

## CSV-export

Elke regel is één gebeurtenis (`event_type`), zoals `shot`, `turnover`, `interception`, `substitution`, `opponent_substitution`, `timeout`, `card` of `highlight_tag`. Kolommen die vaak worden gebruikt:

| Kolom | Betekenis |
|---|---|
| `shot_type` | De kanssoort die je zelf hebt gekozen. Leeg als Kanssoorten registreren uit staat; een vrije bal of strafworp wordt altijd ingevuld. |
| `xg_shot_type` | De kanssoort waarmee de xG is berekend. Een schot tot en met 2,5 meter telt als doorloopbal / korte kans. |
| `attack_participant_names` | De vier spelers van het vak dat de aanval speelde of verdedigde. |
| `own_substitutions_remaining`, `opponent_substitutions_remaining` | Resterende wissels op het moment van die regel. |
| `timeout_duration_seconds` | Duur van de time-out in seconden, gemeten tussen Time-out en Hervat wedstrijd. |
| `shot_motion_type` | `static` (Stilstaand) of `dynamic` (In beweging). |

Het bestand gebruikt een puntkomma als scheidingsteken en UTF-8 met BOM, zodat Excel het direct goed opent.

## Projectstructuur

| Pad | Inhoud |
|---|---|
| `index.html` | De volledige app. Opmaak en programmacode staan in dit ene bestand, zodat de app ook los en offline werkt. |
| `Korfbal Live Tagger - Versie 1.10122026.5.U.html` | Zelfstandige testversie, identiek aan `index.html`. |
| `manifest.webmanifest`, `service-worker.js` | Installeren als webapp en offline gebruik na het eerste bezoek (alleen via http of https). |
| `assets/icons/` | App-iconen. |
| `css/`, `js/` | Gereserveerd voor een eventuele toekomstige opsplitsing. Deze bestanden worden nu niet geladen. |
| `docs/` | Handleidingen voor GitHub Pages en installeren als webapp. |

## Publiceren en installeren

- [GitHub Pages-handleiding](docs/GITHUB-PAGES-HANDLEIDING.md)
- [Installeren als webapp](docs/INSTALLEREN-ALS-WEBAPP.md)

## Releasecontract

- Het releasearchief bevat de projectbestanden direct op het hoogste niveau, zoals in de oorspronkelijke projectmap.
- Open de zelfstandige HTML-testversie of `index.html`; beide bevatten de volledige app en zijn identiek.
- De wijzigingen per versie staan in [CHANGELOG.md](CHANGELOG.md) en in de app onder de i-knop rechtsboven.

## Vormgeving en Tractie

- De app gebruikt lokaal toegepaste, Tractie-geïnspireerde kleuren, typografie, knoppen, kaarten en tabellen.
- De bestaande donker/licht-knop en de illustratie op de startpagina zijn behouden.
- De officiële `@tractie`-packages zijn niet opgenomen. De app blijft één zelfstandig HTML-bestand en behoudt offline gebruik zonder buildstap of externe afhankelijkheden.
- De Tractie-ontwikkelaarsdocumentatie vermeldt dat de officiële webpackages via de NS Azure Artifacts-feed beschikbaar zijn voor NS Azure-accounts met Reader-toegang tot het Tractie-project.

## Testoverzicht

- Browsercontrole: startscherm met een synthetische actieve en afgelopen wedstrijd gecontroleerd; hervatten opent de wedstrijd.
- Historische analyse: een wedstrijdbestand geladen en de zonefilters en de weergave op verschillende schermbreedtes gecontroleerd.
- Bundeldownload: datum in de bestandsnaam gecontroleerd rond een lokale jaarwisseling.
- Niet volledig opnieuw getest: live-wedstrijdregistratie, wedstrijdexport, PDF-rapport en offline installatie.

# Changelog

## 1.22122026.1.U — 22 december 2026

- Deze versie bevat alles uit 1.21122026.1.U en 1.21122026.2.U. Beide versies blijven ongewijzigd beschikbaar, zodat je ze naast elkaar kunt bekijken.
- Live: de live statistieken hebben een schakelaar **Totaal | Detail | Percentage** over de volle breedte onder de titel, met daaronder een korte uitleg van de gekozen weergave (bijvoorbeeld "doelpunten/kansen per kanssoort"). **Percentage** toont per speler het scorepercentage per kanssoort: Schot, Kort (doorloopbal/korte kans), Vrij (vrije bal) en Straf (strafworp), met een totaalregel voor Aanval en Verdediging. Werkt ook op het telefoonscherm Statistieken. De keuze wordt op het apparaat onthouden en komt niet in exports.
- Opmaak: de hele app volgt de opmaakregels van het Tractie-ontwerpsysteem (alleen maten en vormen):
  - vaste lettergrootten (12, 14, 16, 18-20 en 22-28 px) en regelhoogten; labels en koppen in zinsvorm in plaats van hoofdletters;
  - afrondingen van 3 px (segment), 6 px (knoppen, velden) en 12 px (kaarten, tegels, dialogen, meldingen);
  - knoppen en invoervelden van minimaal 44 px; kleine knoppen in de kop en de i-knopjes hebben een onzichtbaar aanraakvlak van minimaal 44 px;
  - segmentknoppen met vette selectie (minimaal 40 px), tabbladen van 48 px met een lijn van 2 px, tabellen met een vette kop en een lijn van 1 px;
  - dialogen met een voetregel en de hoofdactie rechts; meldingen verschijnen onder in het midden;
  - een duidelijke focusrand, korte overgangen en geen overgangen bij de instelling minder beweging.
  Dat geldt voor het startscherm, de instellingen, de wedstrijdvoorbereiding, de historische analyse (ook Seizoen, Heatmap en Rapport) en de dialogen. Kleuren, thema en huisstijl blijven zoals ze waren; er zijn geen NS-kleuren, -lettertypen of -logo's toegevoegd.
- Live: de wedstrijd past in Normaal en Tablet nog steeds op één scherm. Daarom zijn daar alleen afrondingen en kleine teksten op de Tractie-schaal gebracht en blijft de compacte indeling. De telefoonweergave is ongewijzigd.
- Licht thema: de knoppen Doelpunt (groen) en Mis (rood) bij het resultaat van een kans hebben weer hun kleur; ze werden door de algemene lichte knopkleur grijs.
- Spelerkeuze bij een kans: bij de keuze van de speler na een kans kun je nu ook in de aanval Onbekend kiezen; zo'n kans telt mee voor het team en het vak (ook in xG, Detail, heatmap en historische analyse), maar niet voor een speler. Het poppetje staat links van de naam in een vaste kolom, zodat poppetjes en namen recht onder elkaar staan; dames hebben een lichtroze knop, heren een lichtblauwe en Onbekend een grijs poppetje.
- Bewuste afwijkingen van Tractie: koppen zijn vet (700) omdat het systeemlettertype geen halfvet heeft; knoppen die (nog) niet kunnen worden gebruikt blijven uitgeschakeld als bescherming tegen vergissingen; de grote cijfers (score, klok) en de compacte live-tabel houden hun eigen maat.

## 1.21122026.2.U — 21 december 2026

- Live: rustigere bolletjes in de strip onder het scorebord. Rood = aanval zonder schot, grijs = aanval met 1 tot 4+ schoten zonder doelpunt, groen = doelpunt. De historische analyse houdt de volledige kleuren.
- Live (Normaal en Tablet): de strip toont de laatste 10 tot 20 afgeronde aanvallen per ploeg, zoveel als er passen. Na de rust staat er een streepje tussen de laatste aanval voor en de eerste aanval na de rust. Op de telefoon blijven het er 10.
- Live: **Schoten per aanval** staat niet meer in de rechterkolom, maar onder **Meer > Schoten per aanval**.
- Live: naast **Momentum** staat een i-knop. Die laat zien hoe het momentum is bepaald: de laatste 5 afgeronde aanvallen per ploeg, +1 per schot en +3 extra bij een doelpunt (maximaal 6 per aanval), met de punten per aanval en de regel voor de rode driehoek.
- Live: de wedstrijd past in Normaal en Tablet op één scherm, ook op lage en smalle schermen zoals 1366×768 en 1024×768; het veld en de kolommen schalen mee. De telefoonweergave is ongewijzigd.
- Live: de live statistieken hebben een schakelaar **Totaal | Detail**, in de rechterkolom en op het telefoonscherm Statistieken. Detail toont per speler doelpunten/kansen per kanssoort: Schot, Kort (doorloopbal/korte kans), Vrij (vrije bal) en Straf (strafworp), met een totaalregel per kanssoort voor Aanval en Verdediging. De keuze wordt op het apparaat onthouden en komt niet in exports.
- Historisch: knop **Alles selecteren / Alles deselecteren** bij de wedstrijdkeuze.
- Historisch: nieuwe pagina **Seizoen** met per speler de ontwikkeling van doelpunten, xG en persoonlijke xG (vanaf 4 wedstrijden), het beste en minste vak (doelsaldo per vak per wedstrijd) en de beste en minste wedstrijd.
- PDF-rapport met meerdere wedstrijden: elke spelerspagina krijgt een lijngrafiek met doelpunten tegenover de persoonlijke xG per wedstrijd, met markering erboven of eronder. De zonekaarten onderaan staan links voor en rechts tegen, net als de rest van de pagina.
- Opmaak: afstanden, afrondingen, typografie en schaduwen volgen de opmaakregels van het Tractie-ontwerpsysteem. Kleuren, thema en huisstijl blijven zoals ze waren; er zijn geen NS-kleuren, -lettertypen of -logo's toegevoegd.

## 1.21122026.1.U — 21 december 2026

- Nieuw: tabel **Schoten per aanval** in de live statistieken en in de historische teamanalyse. Per ploeg zie je hoeveel afgeronde aanvallen 0, 1, 2, 3 of 4+ schoten hadden, met aantal en percentage. Een lopende aanval telt pas mee als hij is afgerond.
- Nieuw: gekleurde stippen per aanval (rood 0, oranje 1, lichtoranje 2, geel 3, lichtgeel 4+, groen bij een doelpunt) en een live strip met de laatste 10 afgeronde aanvallen per ploeg.
- Nieuw: momentum over de laatste aanvallen, met een rode waarschuwingsdriehoek als de tegenstander duidelijk beter is. De waarschuwing gebruikt hysterese, zodat hij niet steeds aan en uit springt.
- Oude bestanden zonder betrouwbare aanvalsgegevens tonen een duidelijke melding; er worden geen aanvallen verzonnen.
- Scorebord: compacter; club en team staan op één regel en de xG-waarde kleurt groen als een ploeg meer scoort dan de xG, rood als hij minder scoort en grijs bij gelijk.
- Het veld is alleen zichtbaar als de klok loopt. Bij pauze, time-out, rust en einde wedstrijd staat er een duidelijke melding.
- Rechts boven Vrije bal en Strafworp staat het kopje **Kanssoort**, in dezelfde stijl als de kopjes links.
- De letter g in de knoppen Eigen en Tegen wordt niet meer afgesneden.

## 1.10122026.6.U — 10 december 2026

- Telefoon: de titel staat vrij van de statusbalk en Dynamic Island; compacte topbalk met titel, info en thema op één rij en de weergaveknoppen eronder.
- Telefoon: het live scherm past op één iPhone-scherm (o.a. iPhone 14 Pro Max); de onderste knoppenrij blijft boven de home-indicator.
- Telefoon: Live statistieken (Vak A en Vak B) vallen niet meer onder de statusbalk en scrollen binnen het veilige schermgebied.

## 1.10122026.5.U — 10 december 2026

- Alle filters in de historische analyse volgen één vaste standaard: dezelfde labels, knophoogtes en kolommen.
- Zones zijn ingedeeld in Weergave en Filters; xG gebruikt hetzelfde raster en de periodes heten overal Hele wedstrijd / 1e helft / 2e helft.
- Keuzeknoppen tonen duidelijk de actieve keuze, ook bij Spelers (Beide/Dames/Heren).
- Filters schalen mee: vier, twee of één kolom afhankelijk van de breedte; knoppen lopen niet meer over twee regels.

## 1.10122026.4.U — 10 december 2026

- De PDF-waarschuwing bij meerdere wedstrijden verschijnt pas bij Afdrukken / Opslaan als PDF.
- Normaal, Tablet en Telefoon zijn visueel gecontroleerd: samenvattingstegels staan vier naast elkaar, filterknoppen overlappen niet meer en tabellen passen binnen de kaart.
- Telefoon: nette hervat-/openknop, spelerskaarten, scrollbare spelerstabel, gestapelde heatmap en zones en een gebalanceerde navigatie.
- Samenvoegen heeft een eigen icoon op het startscherm.

## 1.10122026.3.U — 10 december 2026

- Samengevoegde historische bestanden krijgen de lokale downloaddatum in de bestandsnaam.
- De drie vaste startacties staan naast elkaar; de knop voor hervatten of openen van de afgelopen wedstrijd toont ook de wedstrijdgegevens.
- Historische navigatie en zonefilters zijn rustiger en overzichtelijker ingedeeld.

## 1.10122026.2.U — 10 december 2026

- Wedstrijdbestanden en xG-profielen kunnen lokaal in één bestand worden samengevoegd en later opnieuw worden geladen.
- Historische wedstrijdselectie toont datum, thuisteam, uitteam en score uitgelijnd, met het eigen team gemarkeerd.
- Kleine keuzelijsten zijn knoppen geworden; de zonefilters en de titel in de bovenbalk zijn visueel verbeterd.
- De app blijft als zelfstandig HTML-bestand beschikbaar.

## 1.10122026.1.U — 10 december 2026

### Vernieuwd
- De vormgeving is bijgewerkt met Tractie-geïnspireerde kleurthema's, typografie, knoppen, kaarten en tabellen.
- De historische analyse en het laden van historische bestanden zijn visueel overzichtelijker gemaakt.
- De startillustratie, PWA-iconen en bestaande donker/licht-knop zijn behouden.

### Behouden
- De wedstrijdregistratie, analyses, xG-berekeningen, historische gegevens, lokale opslag, import en export zijn niet gewijzigd.
- De zelfstandige HTML- en offline architectuur blijft behouden; er zijn geen externe packages toegevoegd.

## 1.07122026.1.U

### Opgelost
- Aanvals- en verdedigingsminuten in de historische analyse en het rapport volgen de geregistreerde vakwissels en spelerswissels.
- Spelers die na een kaart zonder vervanger uitvallen, tellen daarna niet meer mee voor de speelminuten.

### Verbeterd
- **Wist je dat?** toont aanvullende inzichten over schotvolgorde en aanvalstijd wanneer die gegevens beschikbaar zijn.

## 1.04122026.2.U

### Opgelost
- Zonekaarten in de historische analyse en het PDF-rapport tonen in de percentagestand uitsluitend percentages. Bij minder dan 3 kansen geven een sterretje en grijze kleur aan dat het percentage minder betrouwbaar is.
- In tabellen blijft bij minder dan 3 kansen het aantal goals/kansen staan.

## 1.04122026.1.U

### Nieuw en verbeterd
- Elke pagina van het spelersrapport (PDF) toont bovenaan de wedstrijd: beide ploegen, de uitslag en de datum, bijvoorbeeld *zaterdag 5 december 2026*. Bij een rapport over meerdere wedstrijden staan er het aantal wedstrijden en de periode.
- Onderaan elke rapportpagina staat een korte uitleg van K, G, xG en Goals − xG. Is er een persoonlijk xG-profiel gebruikt, dan staat dat in die uitleg.
- Bij een kans van de tegenstander staat onder de verdedigers de keuze **Onbekend**. Zo'n kans telt mee voor het team, het vak en de xG van Totaal tegen, maar niet voor een speler. In de CSV blijft de verdediger leeg.
- Bij minder dan 3 kansen staat in de analyse en het rapport het aantal goals en kansen, bijvoorbeeld 1/2, in plaats van een percentage als 0% of 100%. In de zonekaarten krijgen zulke zones een neutrale grijze kleur.
- Goals − xG kleurt groen als het gunstig is en rood als het ongunstig is. Bij Tegen is een plus ongunstig.
- De zinnen bij **Wist je dat?** gebruiken aantallen en zijn neutraler geformuleerd.
- Het blok **Datakwaliteit** gebruikt gewone taal en toont alleen wat aandacht nodig heeft.
- Datums staan op het startscherm, in de analyse en in het rapport in Nederlandse notatie (05-12-2026). Koppen en meldingen tonen *1 wedstrijd* of *2 wedstrijden* in plaats van *wedstrijd(en)*.
- De tabellen in het rapport hebben vaste kolombreedtes en de eerste kolom heet **Kanssoort**.
- Houd je de tablet rechtop (weergave Tablet), dan staan de live statistieken onder het veld, met Vak A en Vak B naast elkaar. Liggend verandert er niets.
- Het scoreverloop op de telefoon toont per moment drie regels: tijd en score, gebeurtenis en speler, en de details met een korte aanduiding (#1 in aanval, #1 pers., seconden).
- Op een smal scherm, zoals een tablet die rechtop staat, staan de analysetabellen onder elkaar.

### Opgelost
- Op een tablet die rechtop stond, vielen **Undo**, **Highlight taggen**, **Vrije bal** en **Strafworp** achter de live statistieken. Dit zat ook al in eerdere versies.
- In de analyse op een tablet die rechtop stond, vielen de kolommen xG en G-xG weg.
- Het scoreverloop stak op tablet en telefoon iets buiten het scherm, en op de telefoon liepen de kop en de teksten door elkaar.
- Het technische blok **Persoonlijke xG** staat niet meer op de spelerspagina's.
- Het geschatte aantal pagina's bij **Rapport** klopt weer.

### Ongewijzigd
- De CSV-export (137 kolommen), de xG-berekening en de bestandsnamen zijn niet gewijzigd.
- Liggend op de tablet, op de telefoon en in de weergave Normaal is het live scherm zelf niet veranderd.

## 1.03122026.4.U

### Opgelost
- Als jullie de uitploeg zijn, begint de 1e helft weer volgens de spelregels met de bal bij de thuisploeg: de balk toont **Wij verdedigen** en het gekozen eerste aanvalsvak valt aan zodra jullie de bal krijgen. Een oudere versie gaf jullie altijd de eerste aanval, ook als uitploeg. Thuiswedstrijden veranderen niet.
- Na Undo of Back-up herstellen telt een terugkeer op een lege plek na een gele kaart weer mee als wissel. Eerder zakte het aantal gebruikte wissels dan één terug, waardoor je onterecht een extra wissel kreeg.
- Na het downloaden van de ZIP blijft het downloadsymbool op de knop **Alles downloaden (.zip)** staan.

### Nieuw en verbeterd
- Op het eindscherm staat een groen vinkje op **Alles downloaden (.zip)**, **Back-up opslaan**, **CSV exporteren** en **xG-profiel downloaden** zodra dat bestand na het einde van de wedstrijd is gedownload. Het vinkje blijft na het herladen staan. Een bestand van vóór het einde van de wedstrijd krijgt geen vinkje.
- De uitleg bij **Welk vak valt als eerste aan?** noemt nu wie elke helft met de bal begint.

### Ongewijzigd
- De 2e helft begint zoals voorheen bij de uitploeg, met het vak dat de 1e helft in de aanval eindigde.
- De CSV-export, de berekeningen en de historische analyse zijn niet gewijzigd.

## 1.03122026.3.U

### Nieuw en verbeterd
- Tijdens een helft blijft het scherm van je telefoon of tablet aan, zodat het niet op slot gaat terwijl je registreert. In de rust en na de wedstrijd mag het scherm weer uit. Dit werkt als de browser het ondersteunt; anders verandert er niets.
- In de rust staat boven het veld een herinnering om een back-up op te slaan, met de knop **Back-up opslaan**. Na het downloaden toont de balk een vinkje met *Back-up gedownload*.
- De app onthoudt per wedstrijd welke bestanden zijn gedownload, ook na het herladen van de app. De waarschuwingen bij Terug naar startscherm en Nieuwe wedstrijd starten kloppen daardoor ook na het herladen.
- Een back-up of ZIP telt alleen als veilige kopie als hij na de laatste wedstrijdactie is gemaakt. Een back-up uit de rust is dus niet genoeg voor het einde van de wedstrijd.

### Opgelost
- In de lichte weergave is de uitgeschakelde knop Balverlies, bijvoorbeeld in de rust, weer leesbaar.

### Ongewijzigd
- De CSV-export, de berekeningen en de historische analyse zijn niet gewijzigd.

## 1.03122026.2.U

### Opgelost
- Een expliciete strafworp krijgt weer altijd de vaste strafworp-xG van 0,83 en telt overal als Strafworp. Strafworpen die met 1.30112026.1.S, 1.30112026.1.N of 1.03122026.1.U een foutieve xG kregen, worden bij het herstellen of inlezen gecorrigeerd.
- Eerste helft beëindigen via Meer werkt volledig en toont bij een voortijdig einde één duidelijke waarschuwing met de huidige speeltijd.
- Na het herladen van de app, bijvoorbeeld tijdens de rust, reageren Start 2e helft en de andere wedstrijdknoppen weer direct.
- Alles downloaden (.zip) bevat daadwerkelijk het Excelbestand met de highlights.
- Undo na een highlight laat geen onterechte goal meer in de stand achter, en een highlight neemt altijd de juiste stand over.
- Na het downloaden van de ZIP waarschuwt Terug naar startscherm niet langer ten onrechte.
- De Safari-tips voor afdrukken en bewaren als PDF verschijnen weer op iPhone, iPad en Safari op de Mac.

### CSV-export
- De spelers per aanval (`attack_participant_ids`, `attack_participant_names`) blijven bewaard, ook nadat Undo is gebruikt.
- `own_substitutions_remaining` en `opponent_substitutions_remaining` tonen per regel de resterende wissels op dat moment in plaats van de stand bij het exporteren.
- `timeout_duration_seconds` bevat de werkelijke duur van de time-out in seconden.

### Nieuw en verbeterd
- De lichte weergave is voor alle schermen uitgewerkt, wordt zonder waarschuwing ingeschakeld en op het apparaat onthouden.
- De knop voor donker en licht is een korfbal: blauw met geel (donker) en oranje met wit (licht).
- I-knoppen met uitleg bij onderdelen waar dat helpt; de bovenbalk toont waar je bent.
- De knoppen links naast het veld staan in groepen (Klok, Wissels & kaarten, Overzicht) en hebben allemaal een symbool; Time-out staat onder Pauze en de wisselknoppen Eigen en Tegen staan naast elkaar.
- De wisselknoppen tonen een teller met het aantal gebruikte wissels; de teller wordt rood als alle wissels zijn gebruikt.
- Op het scorebord staat een korfbal bij de ploeg die in balbezit is.
- Zolang de klok stilstaat, is Hervatten groen en staat de klok in oranje met de toevoeging gepauzeerd.
- Het kaartsymbool is schuin half geel en half rood; de balk Wij vallen aan of Wij verdedigen heeft een eigen kleur en symbool.
- Highlight taggen toont hoeveel highlights zijn getagd.
- De wizardstappen tonen hun naam: Teams, Spelers, Opstelling en Start.
- De knoppen voor de beweging bij een schot heten Stilstaand en In beweging (in de CSV blijven de waarden `static` en `dynamic`).
- Een afgelopen wedstrijd is na het herladen weer te openen via Afgelopen wedstrijd openen. Nieuwe wedstrijd starten waarschuwt als van die wedstrijd in deze sessie nog geen back-up of ZIP is gedownload.
- De GitHub-versie is installeerbaar als webapp en werkt na het eerste bezoek ook offline.

## 1.03122026.1.U
- Releaseversie en zichtbare versievelden gelijkgetrokken.
- Vaste releasestructuur toegevoegd: ZIP plus losse zelfstandige HTML-testversie.
- Zelfstandige HTML-testversie tevens opgenomen in de ZIP.

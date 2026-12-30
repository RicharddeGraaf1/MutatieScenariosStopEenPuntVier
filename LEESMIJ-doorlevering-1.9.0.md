# Doorleveringen in LVBB-Ozon 1.9.0

De doorleveringen van scenario 1 t/m 7 staan sinds 30-12-2026 in de vorm van uitleverschema 1.9.0, opgezet zoals de voorbeelden van Johan. De aanleveringen zijn niet aangepast.

## Hoe een levering in elkaar zit

- Elke toestand staat dubbel in `consolidaties.xml`: eerst als `Toestand` (nieuw), daarna de volledige lijst als `BekendeToestand` (oud).
- `verwerkt`, `nogTeVerwerken` en `nietVerwerkt` wijzen naar een **regelingversie** (`/akn/nl/act/.../nld@n`), niet naar het besluit.
- Een `Toestand` noemt alleen de doelen die er op die datum bij komen. Een toestand die al geldt en niet verandert, staat niet in de nieuwe lijst. De oude lijst is altijd volledig.
- Bij elk besluit, elke rectificatie en elke mededeling zit een proefversie met renvooi. De tekst in `consolidaties.xml` is schoon.
- Een toestand heet `nld@<datum van inwerkingtreding>` in plaats van `nld@1`.
- `aanleverType` bestaat niet meer; de namespace is `https://standaarden.overheid.nl/stop/imop/consolidatie/`.
- Geometrie gaat mee als GIO (xml en gml), niet als los gml-bestand met `manifest-bhkv.xml`.

## Tijdlijn per scenario

| levering | toestand | inhoud | verwerkt | nogTeVerwerken | nietVerwerkt |
|---|---|---|---|---|---|
| 1 Initieel | 2023-01-01 tot 2023-03-01 | @1 | @1 | | |
| | vanaf 2023-03-01 | @2 | @2 | | |
| 2.1 Initieel | vanaf 2022-01-01 | @1 | @1 | | |
| 2.2 Wijziging | vanaf 2022-02-01 | @2 | @2 | | |
| 2.3 Inhaalbesluit | vanaf 2022-01-15, zonder totdatum | @3 | @3 | | |
| | vanaf 2022-02-01 | @3 | | @2 | |
| 2.4 Revisie | 2022-01-15 tot 2022-02-01 | @3 | @3 | | |
| | vanaf 2022-02-01 | @4 | @2, @4 | | |
| 3.1 Initieel | vanaf 2025-08-01 | @1 | @1 | | |
| 3.2 Besluit 1 | vanaf 2025-09-01 | @2 | @2 | | |
| 3.3 Besluit 2 | vanaf 2025-09-01 | @2 | @2 | @3 | |
| 3.4a Revisie op tijd | vanaf 2025-09-01 | @4 | @2, @3, @4 | | |
| 3.4b Rectificatie, te laat | 2025-09-01 tot 2025-09-12 | @2 | @2 | @3 | |
| | vanaf 2025-09-12 | @4 | @3, @4 | | |
| 4.1 Initieel | vanaf 2023-01-01 | @1 | @1 | | |
| 4.2 Rectificatie | vanaf 2023-01-31 | @2 | @2 | | |
| 5.1 Initieel | vanaf 2023-01-01 | @1 | @1 | | |
| 5.2 Mededeling | 2023-01-01 tot 2023-01-12 | @1 | @1 | | @2 |
| | vanaf 2023-01-12 | @2 | @2 | | |
| 6 Ontwerp | geen, alleen `proefversiebesluit.xml` | | | | |
| 7.1 Initieel | vanaf 2025-06-01 | @11 | @11 | | |
| 7.2 Besluit X | vanaf 2025-07-01 | @12 | @12 | | |
| 7.3 Besluit Y | vanaf 2025-08-01 | @13 | @13 | | |
| 7.4 Mededeling over X | 2025-07-01 tot 2025-07-15 | @12 | @12 | | @14 |
| | 2025-07-15 tot 2025-08-01 | @14 | @14 | | |
| | vanaf 2025-08-01 | @14 | | @13 | |

De tabel toont wat er per levering bij komt of verandert. Laad bij scenario 3 óf 4a óf 4b.

De toestand van een inhaalbesluit heeft geen totdatum. Die komt pas bij de revisie, als het ingehaalde besluit verwerkt is.

`nietVerwerkt` staat bij elke toestand vanaf het besluit waar de mededeling over gaat, tot de nieuwe toestand waarin de mededeling is verwerkt. Bij scenario 7 heeft 2025-06-01 dus geen markering: besluit X gold toen nog niet.

## Hersteld in de doorleveringen

- 1: het tweede `Toestand` noemde beide doelen. De OW-bestanden stonden in de map, maar niet in de manifesten. De levering bevat alleen de tekst van versie 2; versie 1 moet Ozon al kennen.
- 2: de vier zips waren kopieën van stap 1 of leeg. Ze zijn opnieuw gemaakt met de id's en datums van de aanlevering en staan ook uitgepakt. De revisie gebruikte id's en datums van een ander voorbeeld. Als ontvangstdatum van de revisie is 2022-01-10 gekozen.
- 3: `ConsolidatieIdentificatie` had een ander CVDR-nummer dan de toestanden. Besluit 2 had nog geen `consolidaties.xml`. Bekendmakingsdatums volgen nu de readme, twee jaar later omdat de inwerkingtredingen ook in 2025 liggen; anders is 4b niet "te laat".
- 3 en 7: het OW-bestand van het tweede besluit gebruikte de id's van het eerste, en bij 3 ook hetzelfde artikel. Het heeft nu eigen id's.
- 4 en 5: de tweede stap is bekend op 2023-08-18, de datum in de id's, zodat hij na het besluit komt.
- 4: de rectificatie leverde versie 2 onder het id van versie 1.
- 6: er zat een `consolidaties.xml` bij, maar een ontwerp heeft geen toestand.
- 7: de mededeling bevatte artikel 3 uit besluit Y al vóór 2025-08-01. In `manifest-ow.xml` stonden een bestand dat er niet is en een doel dat nergens voorkomt.
- 5 en 7: het doel van de mededeling mist een jaartal (schematron STOP2078). Het is nu `/join/id/proces/gm0363/2023/rechterMededelingVerwerken`.

## Nog niet gelijk: de aanleveringen

- 2: `revisie.xml` en `manifest-ow.xml` van de revisie gebruiken `R_2023080315_2919671`; stap 1 t/m 3 gebruiken `R_2025071016_0503238`.
- 2: het inhaalbesluit heeft `was` = @2, maar moet op @1 voortbouwen, want @2 geldt op 2022-01-15 nog niet.
- 3: `RdG_4a_revisie.xml` en `RdG_4b_rectificatie.xml` gebruiken ook `R_2023080315_2919671` in plaats van `R_2023081813_3541928`. De bijlagen met GIO's 2 en 3 die ze noemen, bestaan niet als bestand en staan niet in de doorlevering.
- 4: GIO-versie 2 uit de rectificatie bestaat niet als bestand.
- 7: `mededeling.xml` wijzigt `R_2023080315_2919671` in plaats van `regelingWaarRechterUitspraakOverDoet`, en `gio-1.xml` van stap 1 heeft sluittags die niet kloppen.
- 2, 6 en 7: de hash in `gio-1.xml` past niet bij `gio-1.gml`. In de doorlevering is hij opnieuw berekend. Bij 3 is dat ook gedaan.
- 5 en 7: het doel van de mededeling zonder jaartal, zie hierboven.

## Controle

Gecontroleerd op 30-12-2026: alle berichten zijn geldig tegen XSD 1.9.0, de OW-bestanden tegen IMOW 2.0.0. De schematron van STOP 1.4.2 meldt alleen STOP0017, 0018, 0020 en 0021 op renvooi in proefversies; dat hoort bij een proefversie met renvooi. Er is niets in Ozon geladen.

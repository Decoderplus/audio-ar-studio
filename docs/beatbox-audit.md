# Beatbox naar drums: audit v3

App: `beatbox.html`. Screenshot van het dashboard: `docs/beatbox-dashboard.png`.

## 1. Technische audit

| # | Bevinding | Ernst | Actie |
|---|---|---|---|
| T1 | Bij een tempowissel tijdens afspelen kon een slag dubbel klinken of wegvallen: wat al was ingepland liep niet gelijk met de nieuwe tempoberekening | Middel | Opgelost: de loop houdt dezelfde positie aan op het punt tot waar al is ingepland |
| T2 | Na de opname bevroor het scherm zonder melding tijdens de analyse (0,6 s op een computer bij 8 maten op 60 BPM, op een iPhone naar schatting 1–2 s) | Laag | Opgelost: melding "Analyseren…" |
| T3 | Canvas op schermen met pixelratio 3 werd bij 8 maten erg groot (geheugen) | Laag | Opgelost: pixelratio begrensd op 2 |
| T4 | Bij elke beweging van een schuifje werden alle knoppenrijen opnieuw opgebouwd | Laag | Opgelost: knoppenrijen worden één keer gebouwd en daarna alleen bijgewerkt |
| T5 | Een kapotte opgeslagen instelling (grid, kit, mixer) kon de app laten crashen | Laag | Opgelost: opgeslagen waarden worden gecontroleerd bij het laden |
| T6 | De drumkits verschilden tot 12 dB in volume (808-hihat veel te zacht, techno-kick te hard) | Middel | Opgelost: elke klank is offline gerenderd en gemeten; nu ongeveer 3 dB verschil |
| T7 | Bij elke opname vraagt de app de microfoon opnieuw aan. Als app op het beginscherm kan iOS dan opnieuw om toestemming vragen | Laag | Bewust zo gelaten: met de microfoon open gaat iOS zachter of via de oorspeaker afspelen |
| T8 | Gaat het scherm uit, dan stopt het afspelen. Scherm-aan houden werkt pas vanaf iOS 16.4 | Laag | Bewust zo gelaten; vermeld bij de tips |
| T9 | Je eigen beatbox-geluiden (de klank "Mijn eigen geluid") zijn na herladen weg; de loop zelf en de geleerde geluiden blijven bewaard | Laag | Later: opslaan in IndexedDB |
| T10 | Niet getest op een echte iPhone met echte stem; alle cijfers komen uit nagemaakte opnames | Hoog (onzeker) | Eerste praktijktest door Gijs |

**Herkenning na de audit** (18 nagemaakte opnames, 6 scenario's): 91% van de slagen gevonden, 99% juist herkend, timing meestal binnen 1–2 ms. De vertraging wordt automatisch gemeten: 44,65 ms gemeten bij werkelijk 45 ms.

## 2. Gebruiksaudit

Uitgangspunt: één hand vrij, gitaar om, telefoon op de standaard, zo min mogelijk handelingen.

| # | Probleem | Wat er nu is |
|---|---|---|
| G1 | Eén lange pagina: opnemen, groove, leren en instellingen door elkaar | Drie tabs: Jam, Leren, Instellingen. Jam is het dashboard |
| G2 | Tempo instellen ging per tik ±1 | Tap-tempo-knop (3–4 keer tikken), plus ±-knoppen met ingedrukt houden |
| G3 | Je kon tijdens het jammen geen spoor uitzetten | Activator-knop per spoor (genummerd vakje zoals in Ableton): tik = spoor aan/uit |
| G4 | De drumklank zat verstopt in een keuzelijst per geluid | Drumkit als drie grote tegels (Rock, 808, Techno). Tikken laat meteen een voorbeeld horen |
| G5 | Geen visuele houvast tijdens het spelen | Positieteller (maat.tel.zestiende), meters per spoor die oplichten bij elke slag, mastermeter |
| G6 | De volumeverhouding tussen kick, snare en hihat lag vast | Mixer met schuif per spoor plus master |
| G7 | Een nieuwe gebruiker vond de leer-stap niet (stond onderaan) | Melding "Eerste keer?" bovenaan Jam, met een knop naar Leren |
| G8 | Noten waren rondjes; hardheid moeilijk te zien | Noten zoals een MIDI-clip: blokje met velocity-streepje, zachte noten lichter |
| G9 | Statusteksten waren lang | Ingekort |

**Bewust niet gedaan** (houdt het eenvoudig): geen meerdere clips/scènes, geen effecten per spoor, geen eigen kits samenstellen.

## 3. Open punten (Later)

- Opnemen terwijl de loop speelt (overdub)
- Exporteren als WAV of MIDI
- Kick plus hihat tegelijk herkennen
- Eigen beatbox-klanken bewaren na herladen

## 4. Eerste praktijktest (v5)

Opname van Gijs, iPhone, Chrome, klik aan op 100 BPM, 2 maten.

| # | Bevinding | Oplossing |
|---|---|---|
| P1 | Gijs speelde zelf rond **89 BPM**, de app stond op 100. Het 16e-raster past op 89 twee keer zo goed als op 100 (0,53 tegen 0,26). De loop was daardoor te kort en de groove liep scheef: hoofdoorzaak van "lijkt totaal niet op" | Nieuwe standaard **Volg mij**: geen klik en geen aftellen. De app haalt het tempo, de 1 (eerste harde slag) en het aantal maten uit je spel. In de modus Vast verschijnt een melding als je tempo afwijkt van de klik |
| P2 | Elke harde slag had 65–130 ms later een naslag die zo'n 20 dB zachter was: het tweede deel van hetzelfde geluid ("oem" van boem, "f" van pf). Die werd als extra kick of snare gespeeld | Naslagfilter: een slag binnen 0,8 zestiende na een slag die 15 dB harder is, telt niet |
| P3 | Twee "slagen" waren 40–48 dB zachter dan de rest (ruis) | Alles wat 30 dB onder de harde slagen zit, valt weg |
| P4 | Twee van de negen leervoorbeelden voor snare klonken als een kick (klankkleur 3 octaven lager) | Afwijkende leervoorbeelden worden weggelaten, ook in een bestaande leerset |
| P5 | De melding "opname is zacht" keek naar de mediaan, inclusief zachte ghost notes | Kijkt nu naar de harde slagen |

**Hoe de kleuren bij hem klopten:** de harde slagen werden goed herkend (kick op de 1, snare op 2 en 4, boom-bap). Of de zachte tussenslagen hihats waren, is zonder zijn eigen beschrijving niet vast te stellen.

**Test Volg mij** (36 nagemaakte opnames: 3 grooves, 72/89/104/128 BPM, 1/2/4 maten): tempo en aantal maten 36 van de 36 goed. Ongeveer 97% van de slagen gevonden en 99% juist herkend. De oude 16 scenario's scoren gelijk aan v4.

## 5. Tweede praktijktest (v6)

Opname in Volg mij, 4 maten, ongeveer 10 seconden.

| # | Bevinding | Oplossing |
|---|---|---|
| Q1 | Het tempo schoof tijdens de opname (start rond 97, later 92 BPM) en per tel ±30 ms. Eén recht raster over 4 maten zat daardoor tot 100 ms naast je slagen | Tempo met een term voor langzaam schuiven, plus per tel bijstellen (dynamisch programmeren, Ellis 2007), begrensd tot dicht bij het raster. Elke slag krijgt zijn plek binnen zijn eigen tel |
| Q2 | Snelle roffels van 4 slagen met ~97 ms ertussen (geen zestienden, eerder triolen) trokken de tempokeuze naar 148 BPM | Tempokeuze op de eerste 10 seconden en het laagste passende tempo. Resultaat: 93 BPM, 11 van de 14 tellen precies op je harde slagen |
| Q3 | Melding "opname is zacht" bij normale opnames | Drempel verlaagd |

**Test** (96 nagemaakte opnames: 4 grooves, 72–128 BPM, 1/2/4 maten, met en zonder schuivend tempo):

| | v5 | v6 |
|---|---|---|
| stabiel tempo | 97% | 96% |
| schuivend tempo (6%) | 74% | 93% |
| nepslagen | 407 | 235 |

**Nog open:** een groove die helemaal in triolen staat, krijgt een tempo van 1,5× en daardoor een verkeerde looplengte. Of de zachte roffelslagen snare of hihat zijn, is zonder beschrijving van Gijs niet vast te stellen.

## 6. Oppoetsen (v7)

Knop **Oppoetsen** naast Ongedaan/Wissen. Elke tik brengt elke slag de helft van de weg naar "raster + jouw eigen gevoel". Ongedaan zet hem een stap terug.

- **Syncopen blijven staan:** een slag gaat naar het dichtstbijzijnde zestiende, nooit naar de tel.
- **Gevoel blijft staan:**
  - een geluid dat je consequent laat of vroeg speelt (laid back) houdt die afwijking;
  - swing op een plek die in elke maat terugkomt ook.
  - Bij weinig herhalingen telt een afwijking maar half mee, want toevallige slordigheid is geen gevoel.
- **Triolen:** het raster wordt gekozen per tel-in-de-maat, over alle maten samen, door per slag te stemmen. Swing wordt zo niet voor een triool aangezien.
- **Twijfelgevallen:** een slag ver van elk rasterpunt blijft staan.
- **Herhalingen:** dezelfde slag in maat 1 en 2 komt dichter bij elkaar te liggen, ook in hardheid.

**Test** (tijdsafwijking ten opzichte van wat bedoeld was, inclusief gevoel; 3× tikken; tussen haakjes slagen die in een ander vak belanden):

| groove | voor | na 3× Oppoetsen | ter vergelijking: 100% op 1/16 |
|---|---|---|---|
| syncopen + swing + laid-back snare, ±20 ms slordig | 11 ms | 8 ms (0) | 22 ms, gevoel weg |
| idem, ±47 ms slordig | 19 ms | 14 ms (0) | 24 ms, gevoel weg |
| triolen, ±20 ms | 11 ms | 3 ms (0) | 39 ms (10) |
| triolen, ±47 ms | 22 ms | 29 ms (1) | 49 ms (13) |

Op de echte opnames schuift 2× Oppoetsen gemiddeld 9 ms (maximaal 30 ms).

Ook opgelost: na Ongedaan verdween het spoor "Jouw opname".

## 7. Vetter (v8)

Knop **Vetter** naast Oppoetsen. Elke tik voegt een laag toe; de derde tik zet alles uit. Ongedaan werkt ook.

| Tik | Laag | Niveau (offline gemeten) |
|---|---|---|
| 1 | Sub onder elke kick, vervormd zodat de boventonen (100–300 Hz) ook op een telefoonspeaker hoorbaar zijn | ~6 dB onder de kick (808: 10 dB, die kick is zelf al diep) |
| 1 | Zachte clap onder elke snare, 7 ms later (breder) | ~12 dB onder de snare |
| 1 | Parallelle compressie: een zwaar samengedrukte kopie van de hele beat, zacht eronder | geeft staarten en ruimte meer gewicht (1–5 kHz ongeveer +4 dB) |
| 2 | Shaker op de lege zestienden (of triolen), met jouw swing; nooit binnen 0,45 rasterstap van een eigen slag, accent op de tellen | ~10 dB onder de hihat |

- De extra lagen volgen de schuif en de aan/uit-knop van het spoor waar ze bij horen.
- De shaker zie je als oranje stipjes onderin het hihat-spoor.
- Het totale volume blijft ongeveer gelijk, omdat de compressor op de master het opvangt: de beat wordt voller, niet harder.

## 8. Vanzelf starten en stoppen (v9)

Vraag: niet meer zelf op ● tikken om te stoppen, en de opname moet precies op de tel eindigen.

- **Start:** na ● luistert de app. De opname telt vanaf je eerste slag (live slagdetectie per 256 samples).
- **Meetellen:** elke 0,5 s haalt de app tempo en tellen uit alles wat er tot dan toe is opgenomen. Dat gebeurt met dezelfde functie als de analyse achteraf (`beatsOf`), zodat live en achteraf niet van elkaar afwijken. Het scherm toont maat.tel en het BPM.
- **Stop:** na het aantal maten uit de Maten-knop (1/2/4/8), 0,3 s na de 1 van de volgende maat.
  - Alleen als twee schattingen achter elkaar hetzelfde einde geven: bij twijfel liever iets te laat dan te vroeg.
  - Handmatig stoppen met ● blijft kunnen; dan bepaalt de app zelf het aantal maten.
- **Invallen:** de loop start op de laatste loopgrens in jouw tempo, min de gemeten vertraging. De drums vallen daardoor meteen in op de plek waar jij bent, zonder gat.
- **Getest:**
  - nep-microfoon 89 BPM: stopt na 2 maten, fase 1,000;
  - echte take 2 met 4 maten: tempo eerst 145, daarna bijgesteld naar 92, en stopt goed;
  - seeded sims ongewijzigd.
- **Zwakke plek:** begin je met triolen-rollen, dan leest de app in de eerste 7 s 3:2 te snel (take 2: 145 in plaats van 93). Bij 2 maten stopt hij dan te vroeg.
  - Een poging om dit op te lossen via de harde slagen brak de syncopen-tests (tresillo lijkt op 2/3 tempo) en is teruggedraaid.
  - Advies: begin de eerste maat simpel (kick-snare), of zet Maten op 4.

## 9. Klankbibliotheek (v10)

- **Waar:** blok "Klanken per geluid" in Jam, onder Drumkit. Per geluid een rij keuzes:
  - de kit-klank;
  - 4 tot 6 eigen klanken;
  - "Jezelf": de klank uit je eigen opname.
- **Kick:** Punch, Boom bap, 808 lang, Knock.
- **Snare:** Crack, Clap, Snap, Boom bap, Brush.
- **Hihat:** Zacht, Shaker, Tik, Lo-fi, Tamboerijn, Half open.
- **Hoe het werkt:**
  - Tikken op een klank kiest hem.
  - Staat de loop stil, dan hoor je de klank twee keer: hard en zacht. Loopt de loop, dan hoor je de nieuwe klank meteen in de groove.
- **Niveaus:** gelijkgetrokken met de kit-klanken. Daarvoor is de energie offline gemeten en is het verschil voor de helft gecorrigeerd. Pieken blijven onder ±1,1, zodat korte klanken niet vervormen.
- **Vetter en de shaker-laag:** volgen de soort klank via `vcat`, dus een bibliotheek-hihat telt nog steeds als hihat.

## 10. 808-sub hoorbaar op iPhone (v11)

- **Probleem:** de 808-boem is een sinus van 50 Hz. Een telefoonspeaker geeft vrijwel niets onder ~200 Hz.
  - Gemeten met een dubbel 250 Hz-hoogdoorlaatfilter als "telefoon": de staart (0,1–0,8 s) kwam ~49 dB zachter door, dus onhoorbaar.
- **Oplossing:** `boom()`. Dezelfde toon gaat ook hard vervormd mee (shp 10, oneven boventonen), gefilterd op 160–900 Hz, op 0,45× het niveau.
  - Je oor vult de grondtoon zelf aan (missing fundamental).
  - Op een koptelefoon blijft de schone sub en komt er wat grit bij, zoals bij moderne 808's.
- **Resultaat:** de staart is op de telefoon ~31 dB luider (808-kit −17 dB, bibliotheek "808 lang" −20 dB ten opzichte van vol bereik).
  - Geldt voor de 808-kit-kick en voor "808 lang" uit de bibliotheek.

## 11. Alles voller op telefoon (v12)

- **Wat:** `phoneFx` op de hele mix, vóór de compressor. Staat standaard aan. Uitzetten kan in de Mixer met "Telefoonspeaker: voller".
  1. **Basboventonen:** de mix onder 150 Hz wordt apart genomen (2× lowpass), ×5 versterkt en vervormd (tanh 3). Daarna gaat alleen 170–800 Hz daarvan erbij, op 0,45×.
  2. **Body:** +3 dB bij 230 Hz (peaking, Q 0,9).
  3. **Begrenzer** als laatste stap (−2 dB, 20:1, 1 ms), zodat de extra boventonen niet kraken.
- **Gemeten** met een dubbel 250 Hz-hoogdoorlaatfilter als "telefoon":
  - kicks +5 tot +17 dB, met de staart vaak +40 dB (de rock-kick was vrijwel onhoorbaar);
  - toms +7 tot +20 dB;
  - snares +0,5 tot +4,6 dB;
  - hihats en claps ongewijzigd (die zitten al in het bereik van de speaker).
- **Bewust zo gelaten:** op een koptelefoon klinkt het met deze stand iets vetter en ruwer. Daarom is er de schakelaar.

# SCMT - Simple Customizable Media Tile

[English](README.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md)

Twee tegels voor Tessera die tonen en bedienen wat een mediaspeler in Home Assistant afspeelt.

## Tegel „SCMT”

De titel in grote letters, de artiest eronder en naar keuze een voortgangsbalk onderaan.

- Terwijl er iets speelt, de titel en de artiest. Gepauzeerd hetzelfde, met de titel gedimd.
- Speelt er niets, „Er wordt niets afgespeeld” (of eigen woorden, of een lege tegel); voordat een speler gekozen is,
  „Kies een speler”.
- Een titel die te breed is voor de tegel krijgt eerst een kleiner lettertype en eindigt dan op puntjes, zoals elk
  label van het scherm. Net zo een te brede artiest en een te breed album.
- Een tik op de tegel speelt af of pauzeert; een tik op de voortgangsbalk springt naar die plek in het nummer (optie
  „Tikken”).

### Opties van deze tegel

De opties die de meesten veranderen staan in de inspector van de tegel bovenaan:

- **Voortgang:** een balk, de tijd, beide of niets. De speler moet daarvoor `media_duration` en `media_position`
  melden; een speler die dat niet doet, toont geen van beide.
- **Afspeelknoppen:** vorige, afspelen/pauze en volgende onder de tekst.
- **Volumeknoppen:** zachter, dempen en harder onder de tekst. Daarmee dempt ook een tik op een volumeweergave. Beide
  rijen knoppen vragen een tegel van twee rijen of meer.
- **Albumhoes:** naast de tekst, als de tegel minstens twee cellen breed is en het scherm afbeeldingen kan tonen (de
  kleine borden kunnen dat niet). Standaard aan.
- **Album:** een regel met het album onder de artiest, als de tegel hoog genoeg is.
- **Temposensor:** een sensor met het tempo van de muziek; is er een gekozen, dan een regel als „138 BPM” onder
  artiest en album (zie „Tempo” hieronder).
- **Tekstgrootte:** klein, middel (standaard) of groot, voor de titel, de artiest en de regels eronder.
- **Volumebalk:** een rechtopstaande balk langs de rechterrand van de tegel; een tik erop zet het volume op die hoogte.
  Vraagt twee kolommen.

De rest staat in drie groepen, ingeklapt tot je ze opent.

**Hoes en tekst**

- **Kant van de hoes:** links (standaard) of rechts van de tekst.
- **Passen van de hoes:** het vierkant vullen en afsnijden wat uitsteekt (standaard), of de hele afbeelding tonen,
  voor hoezen die niet vierkant zijn.
- **Adres van de hoes:** het adres van een afbeelding in Home Assistant, getoond in plaats van de eigen afbeelding van
  de speler, bijvoorbeeld een sjabloonafbeelding met de hoes van de speler (zie „De hoes” hieronder).
- **Positie van de tekst:** in het midden (standaard), boven of onder naast de hoes. Boven of onder sluit de tekst aan
  op de boven- of onderrand van de hoes.
- **Uitlijning van de tekst:** links (standaard) of gecentreerd.

**Voortgang en volume**

- **Tijd:** gespeeld en totaal (`1:23 / 4:56`, standaard), de resterende tijd (`-3:33`), of gespeeld en resterend
  (`1:23 / -3:33`).
- **Hoogte van de voortgangsbalk:** 2 tot 16 pixels.
- **Kleur van de balken:** de vulling van de voortgangsbalk en de volumebalk: de accentkleur van het scherm
  (standaard), groen, amber, rood, blauw, paars, of zoals de tekst. Het zijn de kleuren van de kern, leesbaar in licht
  en donker; eigen kleuren staat Tessera niet toe.
- **Volumeweergave:** het volume rechts in de regel boven de voortgangsbalk, naast de tijd: drie seconden na een
  verandering (standaard), altijd of nooit. Vraagt `volume_level`; een gedempte speler toont „Gedempt”.
- **Grote volumeweergave:** drie seconden na een verandering van het volume het getal en een luidspreker, half
  doorzichtig over de hele tegel. Met de volumeknoppen dempt een tik erop.
- **Volumestap:** hoeveel de volumeknoppen het volume veranderen, 1 tot 25 %. Leeg (standaard): de eigen stap van de
  speler, vaak maar 1 of 2 %. Met een stap zetten de knoppen het volume (`volume_set`), en snelle tikken tellen op.

**Gedrag**

- **Pauzeteken:** zolang de speler gepauzeerd is, een pauzeteken, half doorzichtig over de hele tegel.
- **Kaartkleur bij afspelen:** de kaart van de tegel krijgt bij afspelen een van de kaartkleuren van het scherm (rood,
  oranje, geel, groen, mint, blauw, paars, roze, grijs), en bij pauze of stop weer haar eigen kleur. Standaard uit.
- **Zonder afspelen:** zolang de speler niets speelt, woorden (standaard) of een lege tegel.
- **Woorden zonder afspelen:** eigen woorden in plaats van „Er wordt niets afgespeeld”.
- **Tikken:** wat een tik naast de knoppen en de volumebalk doet: afspelen/pauze en springen op de voortgangsbalk
  (standaard), alleen afspelen/pauze, alleen springen, of niets (voor een tegel die je per ongeluk aanraakt).

## Tegel „SCMT-knop”

Een knop voor dezelfde speler: vorige, afspelen/pauze, volgende, harder of zachter. Kies de knop in de opties van de
tegel en plaats zoveel van deze tegels als je wilt, naast de tegel „SCMT”.

## Instellen

1. Voeg de plugin toe aan je scherm in Tessera (Plugins) en bouw het scherm. SCMT 1.1.0 vraagt Tessera 0.4.98 of
   nieuwer (plugin-API 0.26).
2. Plaats de tegels in de indeling.
3. Kies in de inspecteur van elke tegel de speler. Elke `media_player`-entiteit werkt, bijvoorbeeld die welke
   HASS.Agent maakt van de Windows-mediasessie, of de Spotify-integratie.
4. Zorg dat het scherm Home Assistant-acties mag uitvoeren. Tessera zet dit aan voor een scherm dat het zelf aan
   Home Assistant heeft toegevoegd; vink bij een met de hand toegevoegd scherm **Allow the device to perform Home Assistant actions**
   (in het Nederlands ongeveer „Het apparaat toestaan Home Assistant-acties uit te voeren”) aan in de opties van de
   ESPHome-integratie voor dat apparaat.

Geprobeerd op een Guition ESP32-S3 met een scherm van 4 inch (480 × 480). Andere borden zijn nog niet getest; laat
in een issue weten hoe het op het jouwe werkt.

De knoppen gebruiken de Home Assistant-acties `media_player.media_play_pause`, `media_next_track`,
`media_previous_track`, `volume_up`, `volume_down`, `media_seek`, `volume_mute` en `volume_set`. Een speler die er een
niet ondersteunt, negeert die.

## Tempo

De optie „Temposensor” van de tegel „SCMT” toont het tempo van de muziek als regel onder de artiest (en het album).
Home Assistant kent zelf geen tempo, dus het komt van een sensor, bijvoorbeeld die welke HASS.Agent maakt van
[BPM2SCMT](https://github.com/Schumey/BPM2SCMT), dat meet wat een Windows-pc afspeelt.

Kies in de inspector van de tegel de sensor onder „Temposensor”. Zijn status moet het tempo als getal zijn (`138`);
`unknown` of leeg verbergt de regel. Tessera stuurt de sensor mee met de gegevens van de tegel, dus er hoeft niets
gebouwd te worden, en een andere keuze werkt meteen. Elke tegel heeft zijn eigen; laat leeg voor geen tempo.

De tegel toont het tempo zolang de speler speelt of gepauzeerd is. Na een nieuw nummer wacht hij tot de sensor het
nieuwe tempo heeft (hij was een keer leeg en heeft weer een waarde), hooguit 12 seconden, zodat hij niet het tempo van
het vorige nummer toont.

## De hoes

Standaard is de hoes de afbeelding die Home Assistant zelf voor de speler heeft (zijn `entity_picture`); de plugin haalt
niets van internet.

Een tegel mag alleen afbeeldingen van `/api/image/serve/`, `/api/image_proxy/` of `/local/` tonen, en tekstattributen
worden bij 48 bytes afgekapt. De hoes van sommige spelers (bijvoorbeeld die van HASS.Agent,
`/api/media_player_proxy/...`) wordt daarom geweigerd.

Voor deze spelers is er de optie „Adres van de hoes” samen met een sjabloonafbeelding (template) in Home Assistant.

### De hoes via een sjabloonafbeelding

Een sjabloonafbeelding is een entiteit in Home Assistant die de huidige hoes van de speler bevat. De tegel toont die via
`/api/image_proxy/`, een adres dat de Tessera-app mag ophalen. Er is geen automatisering, geen bestand en geen wijziging
in `configuration.yaml` nodig.

1. Open in Home Assistant **Instellingen → Apparaten & diensten → Helpers → Helper aanmaken → Sjabloon → Afbeelding**.
   Geef hem een naam, bijvoorbeeld „SCMT Cover” (de entiteit heet dan `image.scmt_cover`), en vul als URL in:

```
http://127.0.0.1{{ state_attr('media_player.your_player', 'entity_picture') }}
```

   Vervang `media_player.your_player` door je speler. `http://127.0.0.1` is Home Assistant zoals het zichzelf
   bereikt; het adres van de afbeelding van de speler bevat zijn token al, dus Home Assistant mag het zonder inloggen
   ophalen.
2. Vul in de opties van de tegel als „Adres van de hoes” in:

```
/api/image_proxy/image.scmt_cover?v={v}
```

   De entiteit-ID moet precies overeenkomen met die van de helper (die staat in de instellingen van de helper).

Het adres wordt precies zo gebruikt als het is ingevuld, behalve `{v}`: de plugin vervangt dat door een getal dat bij
elk nummer verandert, zodat het scherm opnieuw vraagt (Home Assistant negeert het deel `?v=...`). Drie seconden na een
nieuw nummer vraagt het nog een keer, voor het geval de afbeelding iets later kwam. Een adres zonder `{v}` verandert
nooit, dus het scherm toont de eerste geladen afbeelding tot het adres verandert.

Open om te controleren de helper in Home Assistant: die toont de huidige hoes. Wie
`http://YOUR_HOME_ASSISTANT/api/image_proxy/image.scmt_cover` in een browser opent, krijgt „401: Unauthorized”; dat is
normaal, want het adres vraagt een token (`?token=...`), dat de Tessera-app zelf meestuurt.

Een bestand in de map `www` (`/local/...`) werkt niet met de huidige Tessera-app (0.4.88): die haalt `/local/` op via de
Supervisor, en die weigert het (403), dus de tegel toont een grijs blok
([MaxGramser/tessera-plugins#6](https://github.com/MaxGramser/tessera-plugins/issues/6)).

## Privacy

De plugin doet geen netwerkverzoeken. Ze leest alleen wat Home Assistant al weet over de gekozen entiteiten (de speler en de temposensor) en roept de
hierboven genoemde mediaspeleracties aan als je op een tegel tikt. De sjabloonafbeelding van de hoes draait in Home
Assistant, niet in de plugin.

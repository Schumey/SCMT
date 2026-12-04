# SCMT - Simple Customizable Media Tile

[English](README.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md)

Zwei Kacheln für Tessera, die anzeigen und steuern, was ein Media Player in Home Assistant gerade spielt.

## Kachel „SCMT“

Der Titel in großer Schrift, darunter der Interpret und unten wahlweise ein Fortschrittsbalken.

- Während etwas läuft, Titel und Interpret. Bei Pause dasselbe, mit gedimmtem Titel.
- Läuft nichts, „Nichts läuft“ (oder eigene Worte, oder eine leere Kachel); bevor ein Player gewählt ist, „Player
  wählen“.
- Ein Titel, der zu breit für die Kachel ist, bekommt erst eine kleinere Schrift und endet dann in Punkten, wie jedes
  Label des Bildschirms. Ebenso ein zu breiter Interpret und ein zu breites Album.
- Ein Tipp auf die Kachel spielt ab oder pausiert; ein Tipp auf den Fortschrittsbalken springt an diese Stelle des
  Titels (Option „Tippen“).

### Optionen dieser Kachel

Die Optionen, die die meisten ändern, stehen im Inspektor der Kachel zuerst:

- **Fortschritt:** ein Balken, die Zeit, beides oder nichts. Der Player muss dafür `media_duration` und
  `media_position` melden; ein Player, der das nicht tut, zeigt keins von beiden.
- **Wiedergabetasten:** Zurück, Play/Pause und Weiter unter dem Text.
- **Lautstärketasten:** Leiser, Stumm und Lauter unter dem Text. Mit ihnen schaltet auch ein Tipp auf eine
  Lautstärkeanzeige stumm. Beide Tastenreihen brauchen eine Kachel ab zwei Zeilen.
- **Albumcover:** neben dem Text, wenn die Kachel mindestens zwei Zellen breit ist und der Bildschirm Bilder zeigen kann
  (die kleinen Boards können das nicht). Standardmäßig an.
- **Album:** eine Zeile mit dem Album unter dem Interpreten, wenn die Kachel hoch genug ist.
- **Tempo-Sensor:** ein Sensor mit dem Tempo der Musik; ist einer gewählt, steht eine Zeile wie „138 BPM“ unter
  Interpret und Album (siehe „Tempo“ unten).
- **Schriftgröße:** klein, mittel (Standard) oder groß, für Titel, Interpret und die Zeilen darunter.
- **Lautstärkeleiste:** eine senkrechte Leiste am rechten Rand der Kachel; ein Tipp darauf stellt die Lautstärke auf
  diese Höhe. Braucht zwei Spalten.

Die übrigen stehen in drei Gruppen, zugeklappt, bis du sie öffnest.

**Cover und Text**

- **Seite des Covers:** links (Standard) oder rechts vom Text.
- **Einpassen des Covers:** das Quadrat füllen und Überstehendes abschneiden (Standard), oder das ganze Bild zeigen,
  für Cover, die nicht quadratisch sind.
- **Cover-Adresse:** die Adresse eines Bildes in Home Assistant, das statt des eigenen Bildes des Players erscheint,
  zum Beispiel ein Template-Bild mit dem Cover des Players (siehe „Das Cover“ unten).
- **Position des Textes:** in der Mitte (Standard), oben oder unten neben dem Cover. Oben oder unten schließt der Text
  mit der Ober- oder Unterkante des Covers ab.
- **Ausrichtung des Textes:** links (Standard) oder mittig.

**Fortschritt und Lautstärke**

- **Zeit:** gespielt und gesamt (`1:23 / 4:56`, Standard), die Restzeit (`-3:33`) oder gespielt und Rest
  (`1:23 / -3:33`).
- **Höhe des Fortschrittsbalkens:** 2 bis 16 Pixel.
- **Farbe der Balken:** die Füllung des Fortschrittsbalkens und der Lautstärkeleiste: die Akzentfarbe des Bildschirms
  (Standard), Grün, Gelb, Rot, Blau, Lila oder wie der Text. Es sind die Farben des Kerns, hell und dunkel gut
  lesbar; eigene Farben erlaubt Tessera nicht.
- **Lautstärkeanzeige:** die Lautstärke rechts in der Zeile über dem Fortschrittsbalken, neben der Zeit: drei Sekunden
  nach einer Änderung (Standard), immer oder nie. Braucht `volume_level`; ein stummer Player zeigt „Stumm“.
- **Große Lautstärkeanzeige:** drei Sekunden nach einer Änderung der Lautstärke die Zahl und ein Lautsprecher, halb
  durchsichtig über der ganzen Kachel. Mit den Lautstärketasten schaltet ein Tipp darauf stumm.
- **Lautstärke-Schritt:** um wie viel die Lautstärketasten die Lautstärke ändern, 1 bis 25 %. Leer (Standard): der
  eigene Schritt des Players, oft nur 1 oder 2 %. Mit einem Schritt setzen die Tasten die Lautstärke (`volume_set`),
  und schnelle Tipps zählen zusammen.

**Verhalten**

- **Pausezeichen:** solange der Player pausiert, ein Pausezeichen, halb durchsichtig über der ganzen Kachel.
- **Kartenfarbe beim Abspielen:** Die Karte der Kachel nimmt beim Abspielen eine der Kartenfarben des Bildschirms an
  (Rot, Orange, Gelb, Grün, Mint, Blau, Lila, Rosa, Grau) und bekommt bei Pause oder Stopp wieder ihre eigene Farbe.
  Standardmäßig aus.
- **Ohne Wiedergabe:** solange der Player nichts spielt, Worte (Standard) oder eine leere Kachel.
- **Worte ohne Wiedergabe:** eigene Worte statt „Nichts läuft“.
- **Tippen:** was ein Tipp abseits der Tasten und der Lautstärkeleiste macht: abspielen oder pausieren und auf dem
  Fortschrittsbalken springen (Standard), nur abspielen oder pausieren, nur springen, oder nichts (für eine Kachel, die
  man aus Versehen berührt).

## Kachel „SCMT-Taste“

Eine Taste für denselben Media Player: zurück, Play/Pause, weiter, lauter oder leiser. Die Taste wählst du in den
Optionen der Kachel, und du kannst beliebig viele dieser Kacheln neben der Kachel „SCMT“ platzieren.

## Einrichtung

1. Das Plugin in Tessera (Plugins) zum Bildschirm hinzufügen und den Bildschirm bauen. SCMT 1.1.0 braucht Tessera
   0.4.98 oder neuer (Plugin-API 0.26).
2. Die Kacheln im Layout platzieren.
3. Im Inspektor jeder Kachel den Media Player wählen. Jede `media_player`-Entity funktioniert, zum Beispiel die, die
   HASS.Agent aus der Windows-Mediensitzung macht, oder die Spotify-Integration.
4. Sicherstellen, dass der Bildschirm Home-Assistant-Aktionen ausführen darf. Tessera schaltet das für einen
   Bildschirm ein, den es selbst zu Home Assistant hinzugefügt hat; bei einem von Hand hinzugefügten Bildschirm in den
   Optionen der ESPHome-Integration für dieses Gerät **Allow the device to perform Home Assistant actions** (auf Deutsch
   sinngemäß „Dem Gerät erlauben, Home-Assistant-Aktionen auszuführen“) anhaken.

Ausprobiert auf einem Guition ESP32-S3 mit 4-Zoll-Bildschirm (480 × 480). Andere Boards sind bisher nicht getestet;
schreib in einem Issue, wie es auf deinem läuft.

Die Tasten nutzen die Home-Assistant-Aktionen `media_player.media_play_pause`, `media_next_track`,
`media_previous_track`, `volume_up`, `volume_down`, `media_seek`, `volume_mute` und `volume_set`. Ein Player, der eine
davon nicht unterstützt, ignoriert sie.

## Tempo

Die Option „Tempo-Sensor“ der Kachel „SCMT“ zeigt das Tempo der Musik als Zeile unter dem Interpreten (und dem Album).
Home Assistant kennt kein eigenes Tempo, deshalb kommt es von einem Sensor, zum Beispiel dem, den HASS.Agent aus
[BPM2SCMT](https://github.com/Schumey/BPM2SCMT) macht; das misst, was ein Windows-PC abspielt.

Im Inspektor der Kachel den Sensor unter „Tempo-Sensor“ wählen. Sein Zustand muss das Tempo als Zahl sein (`138`);
`unknown` oder leer blendet die Zeile aus. Tessera schickt den Sensor mit den Daten der Kachel, deshalb braucht er
keinen Build, und eine andere Wahl wirkt sofort. Jede Kachel hat ihren eigenen; leer lassen für kein Tempo.

Die Kachel zeigt das Tempo, solange der Player spielt oder pausiert ist. Nach einem neuen Titel wartet sie, bis der
Sensor das neue Tempo hat (er war einmal leer und hat wieder einen Wert), höchstens 12 Sekunden, damit sie nicht das
Tempo des vorigen Titels zeigt.

## Das Cover

Standardmäßig ist das Cover das Bild, das Home Assistant selbst für den Media Player hat (sein `entity_picture`); das
Plugin holt nichts aus dem Internet.

Eine Kachel darf nur Bilder von `/api/image/serve/`, `/api/image_proxy/` oder `/local/` zeigen, und Textattribute
werden bei 48 Bytes abgeschnitten. Das Cover mancher Player (zum Beispiel das von HASS.Agent,
`/api/media_player_proxy/...`) wird deshalb abgelehnt.

Für diese Player gibt es die Option „Cover-Adresse“ zusammen mit einem Template-Bild in Home Assistant.

### Cover über ein Template-Bild

Ein Template-Bild ist eine Entität in Home Assistant, die das aktuelle Cover des Players enthält. Die Kachel zeigt es
über `/api/image_proxy/`, eine Adresse, die die Tessera-App holen darf. Dafür braucht es keine Automation, keine Datei
und keine Änderung in der `configuration.yaml`.

1. In Home Assistant **Einstellungen → Geräte & Dienste → Helfer → Helfer erstellen → Template → Bild** öffnen. Einen
   Namen vergeben, zum Beispiel „SCMT Cover“ (die Entität heißt dann `image.scmt_cover`), und als URL eintragen:

```
http://127.0.0.1{{ state_attr('media_player.your_player', 'entity_picture') }}
```

   `media_player.your_player` durch deinen Player ersetzen. `http://127.0.0.1` ist Home Assistant, so wie es sich
   selbst erreicht; die Adresse des Player-Bildes enthält ihr Token schon, Home Assistant darf sie also ohne Anmeldung
   holen.
2. In den Optionen der Kachel als „Cover-Adresse“ eintragen:

```
/api/image_proxy/image.scmt_cover?v={v}
```

   Die Entity-ID muss genau zu der des Helfers passen (sie steht in den Einstellungen des Helfers).

Die Adresse wird genau so verwendet, wie sie eingegeben ist, nur `{v}` ersetzt das Plugin durch eine Zahl, die sich
mit jedem Titel ändert, damit der Bildschirm neu fragt (Home Assistant ignoriert den Teil `?v=...`). Drei Sekunden nach
einem neuen Titel fragt er noch einmal, falls das Bild einen Moment später kam. Eine Adresse ohne `{v}` ändert sich
nie, dann zeigt der Bildschirm das erste geladene Bild, bis sich die Adresse ändert.

Zum Prüfen den Helfer in Home Assistant öffnen: Er zeigt das aktuelle Cover. Wer
`http://YOUR_HOME_ASSISTANT/api/image_proxy/image.scmt_cover` im Browser öffnet, bekommt „401: Unauthorized“. Das ist
normal, denn die Adresse braucht ein Token (`?token=...`), und das schickt die Tessera-App selbst mit.

Eine Datei im Ordner `www` (`/local/...`) funktioniert mit der aktuellen Tessera-App (0.4.88) nicht: Sie holt `/local/`
über den Supervisor, und der lehnt das ab (403), deshalb zeigt die Kachel ein graues Viereck
([MaxGramser/tessera-plugins#6](https://github.com/MaxGramser/tessera-plugins/issues/6)).

## Datenschutz

Das Plugin macht keine Netzwerkanfragen. Es liest nur, was Home Assistant über die gewählten Entities (den Player und den Tempo-Sensor) schon weiß, und ruft
bei einem Tipp auf eine Kachel die oben genannten Media-Player-Aktionen auf. Das Template-Bild für das Cover läuft in
Home Assistant, nicht im Plugin.

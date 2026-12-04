# SCMT – Projektnotizen für Claude

SCMT (Simple Customizable Media Tile) ist ein Plugin für Tessera (Home-Assistant-App „Tessera Screen Manager“, Slug
`ec8ae0ed_esp_screen_manager`): eine Info-Kachel (`now_playing`) und eine Button-Kachel (`media_button`) für einen
`media_player`. Repo: https://github.com/Schumey/SCMT. Manifest: `tessera-plugin.yaml`, Komponente: `components/scmt/`.

Doku gibt es in sechs Sprachen (README/CHANGELOG `.md`, `.de`, `.fr`, `.es`, `.it`, `.nl`): Änderungen in allen
nachziehen, ebenso die Texte in `translations/*.json`.

## Aktueller Stand (2026-10-17)

- Version 0.10.1 ist veröffentlicht (Commit `697fa83…`) und läuft auf dem Bildschirm „Moin!“ (`dsp-desktop`, Guition
  ESP32-S3). Build und OTA haben geklappt, SCMT steht in `/config/esphome/dsp-desktop.plugins.yaml`.
- SCMT ist in Tessera per **Add with a link** eingebunden (Quelle `link`) und steht **nicht** im Plugin-Index von
  MaxGramser/tessera-plugins. Das ist der Grund für das Problem unten.

## Bekanntes Problem: SCMT fehlt nach einem Update in der plugins.yaml

Ursache liegt in Tessera, nicht in SCMT (gefunden durch Lesen von `screen_manager/app/plugins.py` in
MaxGramser/homeassistant_espscreen, Stand `main`):

- `Plugins.apply()` schreibt die plugins.yaml (`self.sidecar(...)`, ca. Z. 1209), **bevor** der Snapshot der neuen
  Version gespeichert wird (`keep_snapshot`, ca. Z. 1215).
- `entry_for()` (ca. Z. 394–403) sucht für Quelle `link` nur im Snapshot und im Index, nicht in `self.links`. Für eine
  neue Version eines Plugins, das nicht im Index steht, gibt es `None` zurück, und `sidecar()` lässt das Plugin
  stillschweigend weg.
- Folge: Der Build läuft ohne SCMT, meldet Erfolg, der Datensatz wird `active`, die Kachel zeigt „Plugin missing“. Ein
  zweiter Build derselben Version klappt, weil der Snapshot dann existiert.

Weitere Fakten aus dem Tessera-Code, falls das Thema wiederkommt:
- Schlägt der **erste** Build eines Plugins fehl, wird es auf `failed` gesetzt und aus der plugins.yaml genommen;
  schlägt ein **Update** fehl, geht Tessera auf die vorige Version zurück.
- Das komplette Build-Log steht im Tab „Firmware & USB“, bis der nächste Build startet. Das Log der App (Supervisor)
  enthält keine Compiler-Ausgabe.
- Das Build-Log vom 2026-10-17 08:22 (Update-Build) war erfolgreich (Compile + OTA); nur Warnungen aus dem
  Tessera-Kern, keine aus SCMT.

## Entscheidungen

- Am SCMT-Code wird für dieses Problem nichts geändert; der Fehler wird bei Tessera gemeldet.
- Cover für Player, deren eigenes Cover abgelehnt wird (HASS.Agent, `/api/media_player_proxy/`): über einen
  Template-Bild-Helfer in Home Assistant (`image.scmt_cover`, URL
  `http://127.0.0.1{{ state_attr('media_player.desktop_ljbgp13', 'entity_picture') }}`) und die „Cover address“
  `/api/image_proxy/image.scmt_cover?v={v}`. Am 2026-10-17 am Display getestet, keine Code-Änderung nötig. Die
  Cover-Automation über `/local/` ist aus README und Repo entfernt: Tessera 0.4.88 holt `/local/` über den Supervisor
  und bekommt 403 (MaxGramser/tessera-plugins#6).

- Tempo (seit 1.1.0): Der BPM-Sensor ist die Kachel-Option `bpm` (`kind: entity`, API 0.15); die App schickt ihn in
  `on_state` unter `data["entities"]["bpm"]`, kein Build nötig. Vorher (0.12.0–1.0.0) war er ein Plugin-Input pro
  Bildschirm mit `homeassistant`-Sensor in `plugin.yaml`; das wurde aufgegeben, weil Tessera beim Hinzufügen jedes
  Input-Feld verlangt (Inputs können nicht optional sein, Discord-Meldung 2026-12-04). Sensor beim Nutzer:
  `sensor.wohnzimmer_heimrechner_bpm` (HASS.Agent liest ihn aus BPM2SCMT, Repo Schumey/BPM2SCMT).
- Optionen (1.1.0, `api: "0.26"`, Tessera ≥ 0.4.98): `now_playing` hat 24 Optionen, das Maximum; acht ohne Gruppe,
  der Rest in den Gruppen `grp_cover_text`, `grp_progress`, `grp_behaviour`. Die in 0.9.0/0.13.0 zusammengelegten
  Auswahlen sind wieder einzelne Optionen. Wichtig für künftige Umbauten: Tessera (`Plugins.values_of()` in
  `screen_manager/app/plugins.py`) schickt nur Optionen, die das aktuelle Manifest kennt, mit dessen Defaults, und
  verwirft Werte vom falschen Typ. Alte Options-IDs im Code mitzulesen bringt also nichts; Umbenennen oder Typwechsel
  setzt die Option auf allen Kacheln zurück (steht dann im CHANGELOG als Update-Hinweis).
- Prüfstand und 1.1.0: Er schickt die `entities` der Kachel-Optionen nicht mit, die Tempo-Zeile ist dort nie zu sehen
  (nur am Display prüfbar). Er rendert nur einen Teil der Beispiele aus `preview.yaml`; für bestimmte Beispiele eine
  Kopie des Plugins mit gekürzter `preview.yaml` und `--board guition` laufen lassen.
- Balkenfarbe (0.13.0): Option `bar_color` für Fortschritts- und Lautstärkebalken, feste Palette (Akzent, Tones
  GOOD/BUSY/ALERT, `theme::MARK_BLUE`/`MARK_PURPLE`, `theme::INK`). Freie Farben gehen nicht: `tools/check.py` von
  tessera-plugins verbietet Farben als Zahl. Platz dafür: die Toggles `album` und `bpm` sind zur Auswahl `album`
  (`none`/`album`/`bpm`/`both`) zusammengelegt; alte Kacheln mit Bool-Werten werden weiter gelesen. `now_playing` hat
  weiter 12 Optionen, das Maximum (in 1.1.0 wieder getrennt, siehe unten).

- Plugin-API-Regeln (0.14.0, nach Max' Review von MaxGramser/tessera-plugins#12): nur Icons aus Tesseras Set
  (Liste in `packages/core.yaml` von homeassistant_espscreen; volume-low/-medium fehlen, volume-plus/-minus sind da),
  keine Wörter oder ASCII-Zeichen als Tasten im Code, Texte in Membern als `tessera::Text`, Labels mit Punkten statt
  Laufschrift (`ui::label`).

## Offene Punkte

- Der plugins.yaml-Fehler ist laut Max auf Tesseras dev behoben (homeassistant_espscreen #260) und kommt mit dem
  nächsten Release. Das Issue muss nicht mehr eingereicht werden. Bis zum Release: nach jedem SCMT-Update prüfen, ob
  SCMT in `dsp-desktop.plugins.yaml` steht, sonst einmal neu bauen.
- PR MaxGramser/tessera-plugins#12 (SCMT in `community/`): Die fünf Review-Punkte sind seit 0.14.0 erledigt. Am
  2026-10-30 hat Max zwei neue Bedingungen gestellt, beide erfüllt in 0.14.2 (am Display getestet): (1) Plugin-API
  0.24 (Tessera 0.4.91) kennt `tessera::action` nur noch mit Feldern als `JsonDocument`; Max' Fix ist Schumey/SCMT#1,
  per Fast-Forward in `main` übernommen. (2) README-Schritt 4 unter „Setup“: Der Bildschirm muss Home-Assistant-Aktionen
  ausführen dürfen. Danach 0.14.3 (Layout) und 1.0.0 (`stage: stable`, kein Beta-Badge mehr). Noch offen: ob
  volume-low/-medium ins Icon-Set kommen. Optional laut Max: `tessera::wish(entity, Wish::PLAYING / Wish::MUTED, …)`
  (API 0.14) für sofortige Anzeige bei Play/Pause und Stumm.
- Prüfstand (`tools/preview.py` aus tessera-plugins, in WSL/Ubuntu): unter Windows direkt in Ubuntu starten
  (`wsl -d Ubuntu --cd <tessera-plugins> -- python3 tools/preview.py ../SCMT --strict`), weil das Windows-Handoff die
  Backslashes im Pfad verliert. Cover bleiben im Prüfstand grau: `bench.py` beantwortet die Bildanfragen der
  Plugin-Kacheln nicht (prüft nur das alte Feld `tiles`, die Firmware fragt neu mit `q`/`n`). Beides für Max in
  tessera-plugins#12 vorformuliert (Stand 2026-10-30). Die CYD-Warnung „Text large 2x1 … outside its area“ gibt es schon seit 0.14.2.
- `cover:<entity>` (Plugin-API 0.17, Tessera dev, geprüft 2026-10-23) könnte `image.scmt_cover` ersetzen: Die App holt
  das Cover über `/api/media_player_proxy/<entity>` mit ihrem Token, wie die eigene Player-Kachel. Aber: Die Firmware
  bildet den Bild-Key einer Plugin-Kachel nur aus Platz und Adresse (`tile_picture::set_parts`), und `cover:` nimmt
  keine Parameter (`picture_question.source`): Bei neuem Titel bleibt wohl das alte Cover stehen. Vor dem Umbau Max
  fragen. API 0.17 geht erst ab dem nächsten Tessera-Release (0.4.90 bietet 0.14).

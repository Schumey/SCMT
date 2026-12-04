# SCMT - Simple Customizable Media Tile

[English](README.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md)

Two tiles for Tessera that show and control what a Home Assistant media player is playing.

## Tile "SCMT"

The title in large letters, the artist below it, and an optional progress bar at the bottom.

- While something plays, the title and the artist. While paused, the same, with the title dimmed.
- When nothing plays, "Nothing playing" (or your own words, or an empty tile); before a player is chosen, "Choose a
  player".
- A title that is too wide for the tile gets a smaller font first, then ends in dots, as every label of the screen.
  So do an artist and an album that are too wide.
- A tap on the tile plays or pauses; a tap on the progress bar jumps to that place in the song (option "Tap").

### Options of this tile

The options most people change stand first in the tile's inspector:

- **Progress:** a bar, the time, both, or nothing. It needs the player to report `media_duration` and
  `media_position`; a player that does not shows neither.
- **Playback buttons:** previous, play/pause and next under the text.
- **Volume buttons:** quieter, mute and louder under the text. With them, a tap on a volume display mutes too. Both rows
  of buttons need a tile of two rows or more.
- **Album cover:** beside the text, when the tile is at least two cells wide and the screen can show pictures (the
  small boards cannot). On by default.
- **Album:** a line with the album under the artist, when the tile is high enough.
- **Tempo sensor:** a sensor with the tempo of the music; when one is chosen, a line such as "138 BPM" under the artist
  and the album (see "Tempo" below).
- **Text size:** small, medium (default) or large, for the title, the artist and the lines under them.
- **Volume bar:** an upright bar along the right edge of the tile; a tap on it sets the volume to that height. Needs two
  columns.

The rest are in three groups, folded until you open them.

**Cover and text**

- **Side of the cover:** at the left (default) or at the right of the text.
- **Fit of the cover:** fill the square and cut off what is over (default), or show the whole picture, for covers that
  are not square.
- **Cover address:** the address of a picture in Home Assistant, shown instead of the player's own picture, for
  example a template image with the player's cover (see "The cover" below).
- **Position of the text:** in the middle (default), at the top or at the bottom beside the cover. At the top or the
  bottom, the text lines up with the cover's upper or lower edge.
- **Alignment of the text:** at the left (default) or centred.

**Progress and volume**

- **Time:** played and total (`1:23 / 4:56`, default), the time left (`-3:33`), or played and left (`1:23 / -3:33`).
- **Height of the progress bar:** 2 to 16 pixels.
- **Colour of the bars:** the fill of the progress bar and the volume bar: the screen's accent (default), green,
  amber, red, blue, purple, or like the text. They are the core's colours, readable in light and dark; Tessera allows
  no colour of your own.
- **Volume display:** the volume at the right end of the line over the progress bar, beside the time: for three
  seconds after it changed (default), always, or never. It needs `volume_level`; a muted player shows "Muted".
- **Big volume display:** for three seconds after the volume changes, the number and a speaker, half see-through over
  the whole tile. With the volume buttons, a tap on it mutes.
- **Volume step:** how much the volume buttons change the volume, 1 to 25 %. Empty (default): the player's own step,
  often only 1 or 2 %. With a step, the buttons set the volume (`volume_set`), and quick taps add up.

**Behaviour**

- **Pause sign:** while the player is paused, a pause sign, half see-through over the whole tile.
- **Card colour while playing:** the tile's card takes one of the screen's card colours (red, orange, yellow, green,
  mint, blue, purple, pink, grey) while the player plays, and goes back to its own colour when it pauses or stops.
  Off by default.
- **Without playback:** while the player plays nothing, words (default) or an empty tile.
- **Words without playback:** your own words instead of "Nothing playing".
- **Tap:** what a tap away from the buttons and the volume bar does: play or pause and jump on the progress bar
  (default), only play or pause, only jump, or nothing (for a tile that is touched by accident).

## Tile "SCMT button"

One button for the same media player: previous, play/pause, next, louder or quieter. Choose the button in the tile's
options and place as many of these tiles as you like, next to the "SCMT" tile.

## Setup

1. Add the plugin to your screen in Tessera (Plugins) and build the screen. SCMT 1.1.0 needs Tessera 0.4.98 or later
   (plugin API 0.26).
2. Place the tiles in the layout.
3. In each tile's inspector, choose the media player. Any `media_player` entity works, for example the one that
   HASS.Agent makes from the Windows media session, or the Spotify integration.
4. Make sure the screen may perform Home Assistant actions. Tessera turns this on for a screen it added to Home
   Assistant; for a screen added by hand, tick **Allow the device to perform Home Assistant actions** in the ESPHome
   integration's options for that device.

Tried on a Guition ESP32-S3 with a 4-inch screen (480 × 480). Other boards are untested so far; tell me in an
issue how it works on yours.

The buttons use the Home Assistant actions `media_player.media_play_pause`, `media_next_track`, `media_previous_track`,
`volume_up`, `volume_down`, `media_seek`, `volume_mute` and `volume_set`. A player that does not support one of them
ignores it.

## Tempo

The option "Tempo sensor" of the "SCMT" tile shows the tempo of the music as a line under the artist (and the album).
Home Assistant knows no tempo of its own, so it comes from a sensor, for example the one HASS.Agent makes from
[BPM2SCMT](https://github.com/Schumey/BPM2SCMT), which measures what a Windows PC plays.

In the tile's inspector, choose the sensor under "Tempo sensor". Its state must be the tempo as a number (`138`);
`unknown` or empty hides the line. Tessera sends the sensor with the tile's data, so it needs no build, and another
choice takes effect at once. Every tile has its own; leave it empty for no tempo.

The tile shows the tempo while the player plays or is paused. After a new track it waits until the sensor has the new
tempo (it was empty once and has a value again), at most 12 seconds, so that it does not show the tempo of the track
before.

## The cover

By default the cover is the picture Home Assistant itself has for the media player (its `entity_picture`); the plugin
fetches nothing from the internet.

A tile may show only pictures from `/api/image/serve/`, `/api/image_proxy/` or `/local/`, and text attributes are cut at
48 bytes. The cover of some players (for example the one of HASS.Agent, `/api/media_player_proxy/...`) is refused for
that reason.

For these players there is the option "Cover address" together with a template image in Home Assistant.

### Cover through a template image

A template image is an entity of Home Assistant that holds the player's current cover. The tile shows it through
`/api/image_proxy/`, an address the Tessera app may fetch. No automation, no file and no change in `configuration.yaml`
are needed.

1. In Home Assistant, open **Settings → Devices & services → Helpers → Create helper → Template → Image**. Give it a
   name, for example "SCMT Cover" (the entity is then `image.scmt_cover`), and enter as the URL:

```
http://127.0.0.1{{ state_attr('media_player.your_player', 'entity_picture') }}
```

   Replace `media_player.your_player` with your player. `http://127.0.0.1` is Home Assistant as it reaches itself;
   the address of the player's picture already holds its token, so Home Assistant may fetch it without a login.
2. In the tile's options, enter as the "Cover address":

```
/api/image_proxy/image.scmt_cover?v={v}
```

   The entity ID must match the helper's exactly (you see it in the helper's settings).

The address is used exactly as typed, except for `{v}`: the plugin replaces it with a number that changes with every
track, so the screen asks again (Home Assistant ignores the `?v=...` part). Three seconds after a new track it asks once
more, in case the picture came a moment late. An address without `{v}` never changes, so the screen shows the first
picture it loaded until the address changes.

To check, open the helper in Home Assistant: it shows the current cover. Opening
`http://YOUR_HOME_ASSISTANT/api/image_proxy/image.scmt_cover` in a browser gives "401: Unauthorized"; that is normal,
because the address needs a token (`?token=...`), which the Tessera app sends by itself.

A file in the `www` folder (`/local/...`) does not work with the current Tessera app (0.4.88): it fetches `/local/`
through the Supervisor, which refuses it (403), so the tile shows a grey block
([MaxGramser/tessera-plugins#6](https://github.com/MaxGramser/tessera-plugins/issues/6)).

## Privacy

The plugin makes no network requests. It only reads what Home Assistant already knows about the chosen entities (the player and the tempo sensor), and
calls the media player actions above on it when you tap a tile. The template image of the cover runs in Home Assistant,
not in the plugin.

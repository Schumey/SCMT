# SCMT - Simple Customizable Media Tile

[English](README.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md)

Due tessere per Tessera che mostrano e controllano ciò che riproduce un lettore multimediale di Home Assistant.

## Tessera «SCMT»

Il titolo a caratteri grandi, l'artista sotto e, a scelta, una barra di avanzamento in basso.

- Mentre qualcosa suona, il titolo e l'artista. In pausa, lo stesso, con il titolo attenuato.
- Quando non suona nulla, «Nessuna riproduzione» (o parole tue, o una tessera vuota); prima di scegliere un lettore,
  «Scegli un lettore».
- Un titolo troppo largo per la tessera riceve prima un carattere più piccolo, poi finisce con dei puntini, come ogni
  etichetta dello schermo. Lo stesso un artista e un album troppo larghi.
- Un tocco sulla tessera riproduce o mette in pausa; un tocco sulla barra di avanzamento salta a quel punto del brano
  (opzione «Tocco»).

### Opzioni di questa tessera

Le opzioni che i più cambiano stanno per prime nell'ispettore della tessera:

- **Avanzamento:** una barra, il tempo, entrambi o niente. Il lettore deve indicare `media_duration` e
  `media_position`; uno che non lo fa non mostra né l'una né l'altro.
- **Tasti di riproduzione:** precedente, play/pausa e successivo sotto il testo.
- **Tasti del volume:** più piano, muto e più forte sotto il testo. Con questi, anche un tocco su un indicatore del
  volume toglie l'audio. Le due file di tasti richiedono una tessera di due righe o più.
- **Copertina:** accanto al testo, se la tessera è larga almeno due celle e lo schermo può mostrare immagini (le schede
  piccole non possono). Attiva di default.
- **Album:** una riga con l'album sotto l'artista, se la tessera è abbastanza alta.
- **Sensore di tempo:** un sensore con il tempo della musica; se ne è scelto uno, una riga come «138 BPM» sotto
  l'artista e l'album (vedi «Tempo» più sotto).
- **Dimensione del testo:** piccola, media (default) o grande, per il titolo, l'artista e le righe sotto.
- **Barra del volume:** una barra verticale lungo il bordo destro della tessera; un tocco su di essa porta il volume a
  quell'altezza. Richiede due colonne.

Le altre stanno in tre gruppi, chiusi finché non li apri.

**Copertina e testo**

- **Lato della copertina:** a sinistra (default) o a destra del testo.
- **Adattamento della copertina:** riempire il quadrato e tagliare ciò che sporge (default), o mostrare l'immagine
  intera, per copertine non quadrate.
- **Indirizzo della copertina:** l'indirizzo di un'immagine in Home Assistant, mostrata al posto dell'immagine del
  lettore, per esempio un'immagine modello con la copertina del lettore (vedi «La copertina» più sotto).
- **Posizione del testo:** al centro (default), in alto o in basso accanto alla copertina. In alto o in basso il testo
  si allinea al bordo superiore o inferiore della copertina.
- **Allineamento del testo:** a sinistra (default) o centrato.

**Avanzamento e volume**

- **Tempo:** trascorso e totale (`1:23 / 4:56`, default), il tempo rimanente (`-3:33`), o trascorso e rimanente
  (`1:23 / -3:33`).
- **Altezza della barra di avanzamento:** da 2 a 16 pixel.
- **Colore delle barre:** il riempimento della barra di avanzamento e della barra del volume: il colore d'accento dello
  schermo (default), verde, ambra, rosso, blu, viola, o come il testo. Sono i colori del nucleo, leggibili in chiaro e
  in scuro; Tessera non permette colori propri.
- **Indicatore del volume:** il volume all'estremità destra della riga sopra la barra di avanzamento, accanto al tempo:
  per tre secondi dopo un cambio (default), sempre o mai. Richiede `volume_level`; un lettore senza audio mostra
  «Muto».
- **Indicatore grande del volume:** per tre secondi dopo un cambio di volume, il numero e un altoparlante,
  semitrasparenti su tutta la tessera. Con i tasti del volume, un tocco su di esso toglie l'audio.
- **Passo del volume:** di quanto i tasti del volume cambiano il volume, da 1 a 25 %. Vuoto (default): il passo del
  lettore stesso, spesso solo 1 o 2 %. Con un passo i tasti impostano il volume (`volume_set`) e i tocchi rapidi si
  sommano.

**Comportamento**

- **Segno di pausa:** finché il lettore è in pausa, un segno di pausa semitrasparente su tutta la tessera.
- **Colore della scheda in riproduzione:** la scheda della tessera prende uno dei colori delle schede dello schermo
  (rosso, arancione, giallo, verde, menta, blu, viola, rosa, grigio) mentre il lettore riproduce, e torna al suo colore
  in pausa o da fermo. Disattivato di default.
- **Senza riproduzione:** finché il lettore non riproduce nulla, parole (default) o una tessera vuota.
- **Parole senza riproduzione:** parole tue invece di «Nessuna riproduzione».
- **Tocco:** cosa fa un tocco fuori dai tasti e dalla barra del volume: play/pausa e salto sulla barra di avanzamento
  (default), solo play/pausa, solo salto, o niente (per una tessera che si tocca per sbaglio).

## Tessera «Tasto SCMT»

Un tasto per lo stesso lettore: precedente, riproduci/pausa, successivo, più forte o più piano. Scegli il tasto nelle
opzioni della tessera e metti tutte le tessere che vuoi, accanto alla tessera «SCMT».

## Configurazione

1. Aggiungi il plugin al tuo schermo in Tessera (Plugins) e compila lo schermo. SCMT 1.1.0 richiede Tessera 0.4.98 o
   successivo (API dei plugin 0.26).
2. Posiziona le tessere nel layout.
3. Nell'ispettore di ogni tessera scegli il lettore. Va bene qualsiasi entità `media_player`, per esempio quella che
   HASS.Agent crea dalla sessione multimediale di Windows, o l'integrazione Spotify.
4. Assicurati che lo schermo possa eseguire azioni di Home Assistant. Tessera lo attiva per uno schermo che ha
   aggiunto lui stesso a Home Assistant; per uno schermo aggiunto a mano, spunta **Allow the device to perform Home Assistant actions**
   (in italiano, più o meno «Consenti al dispositivo di eseguire azioni di Home Assistant») nelle opzioni
   dell'integrazione ESPHome per quel dispositivo.

Provato su una Guition ESP32-S3 con schermo da 4 pollici (480 × 480). Altre schede non sono ancora state provate;
scrivimi in una issue come funziona sulla tua.

I tasti usano le azioni di Home Assistant `media_player.media_play_pause`, `media_next_track`, `media_previous_track`,
`volume_up`, `volume_down`, `media_seek`, `volume_mute` e `volume_set`. Un lettore che non ne supporta una la ignora.

## Tempo

L'opzione «Sensore di tempo» della tessera «SCMT» mostra il tempo della musica come riga sotto l'artista (e l'album).
Home Assistant non conosce un tempo proprio, quindi arriva da un sensore, per esempio quello che HASS.Agent crea da
[BPM2SCMT](https://github.com/Schumey/BPM2SCMT), che misura ciò che riproduce un PC Windows.

Nell'ispettore della tessera, scegli il sensore in «Sensore di tempo». Il suo stato deve essere il tempo come numero
(`138`); `unknown` o vuoto nasconde la riga. Tessera invia il sensore con i dati della tessera, quindi non serve
compilare, e un'altra scelta vale subito. Ogni tessera ha il suo; lascia vuoto per nessun tempo.

La tessera mostra il tempo finché il lettore suona o è in pausa. Dopo un nuovo brano aspetta che il sensore abbia il
nuovo tempo (è stato vuoto una volta e ha di nuovo un valore), al massimo 12 secondi, per non mostrare il tempo del
brano precedente.

## La copertina

Per impostazione predefinita la copertina è l'immagine che Home Assistant stesso ha per il lettore (il suo
`entity_picture`); il plugin non scarica nulla da Internet.

Una tessera può mostrare solo immagini da `/api/image/serve/`, `/api/image_proxy/` o `/local/`, e gli attributi di
testo vengono tagliati a 48 byte. La copertina di alcuni lettori (per esempio quello di HASS.Agent,
`/api/media_player_proxy/...`) viene rifiutata per questo motivo.

Per questi lettori c'è l'opzione «Indirizzo della copertina» insieme a un'immagine modello (template) in Home
Assistant.

### La copertina tramite un'immagine modello

Un'immagine modello è un'entità di Home Assistant che contiene la copertina attuale del lettore. La tessera la mostra
tramite `/api/image_proxy/`, un indirizzo che l'app Tessera può recuperare. Non servono automazioni, file o modifiche a
`configuration.yaml`.

1. In Home Assistant apri **Impostazioni → Dispositivi e servizi → Aiutanti → Crea aiutante → Modello → Immagine**.
   Dagli un nome, per esempio «SCMT Cover» (l'entità sarà `image.scmt_cover`), e inserisci come URL:

```
http://127.0.0.1{{ state_attr('media_player.your_player', 'entity_picture') }}
```

   Sostituisci `media_player.your_player` con il tuo lettore. `http://127.0.0.1` è Home Assistant come raggiunge se
   stesso; l'indirizzo dell'immagine del lettore contiene già il suo token, quindi Home Assistant può recuperarla senza
   accesso.
2. Nelle opzioni della tessera inserisci come «Indirizzo della copertina»:

```
/api/image_proxy/image.scmt_cover?v={v}
```

   L'ID dell'entità deve corrispondere esattamente a quello dell'aiutante (si trova nelle impostazioni dell'aiutante).

L'indirizzo viene usato esattamente come scritto, tranne `{v}`: il plugin lo sostituisce con un numero che cambia a ogni
brano, così lo schermo lo richiede (Home Assistant ignora la parte `?v=...`). Tre secondi dopo un nuovo brano lo
richiede ancora una volta, nel caso l'immagine sia arrivata un po' tardi. Un indirizzo senza `{v}` non cambia mai,
quindi lo schermo mostra la prima immagine caricata finché l'indirizzo non cambia.

Per verificare, apri l'aiutante in Home Assistant: mostra la copertina attuale. Aprire
`http://YOUR_HOME_ASSISTANT/api/image_proxy/image.scmt_cover` in un browser dà «401: Unauthorized»; è normale, perché
l'indirizzo richiede un token (`?token=...`), che l'app Tessera invia da sé.

Un file nella cartella `www` (`/local/...`) non funziona con l'app Tessera attuale (0.4.88): recupera `/local/` tramite
il Supervisor, che lo rifiuta (403), quindi la tessera mostra un blocco grigio
([MaxGramser/tessera-plugins#6](https://github.com/MaxGramser/tessera-plugins/issues/6)).

## Privacy

Il plugin non fa richieste di rete. Legge solo ciò che Home Assistant già sa delle entità scelte (il lettore e il sensore di tempo) e chiama le azioni del
lettore citate sopra quando tocchi una tessera. L'immagine modello della copertina gira in Home Assistant, non nel
plugin.

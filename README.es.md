# SCMT - Simple Customizable Media Tile

[English](README.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md)

Dos tarjetas para Tessera que muestran y controlan lo que reproduce un reproductor multimedia de Home Assistant.

## Tarjeta «SCMT»

El título en letras grandes, el artista debajo y, si quieres, una barra de progreso abajo.

- Mientras algo suena, el título y el artista. En pausa, lo mismo, con el título atenuado.
- Cuando no suena nada, «Nada en reproducción» (o tus propias palabras, o una tarjeta vacía); antes de elegir un
  reproductor, «Elegir reproductor».
- Un título demasiado ancho para la tarjeta recibe primero una letra más pequeña y luego termina en puntos, como toda
  etiqueta de la pantalla. Igual un artista y un álbum demasiado anchos.
- Un toque en la tarjeta reproduce o pausa; un toque en la barra de progreso salta a ese punto de la canción (opción
  «Toque»).

### Opciones de esta tarjeta

Las opciones que la mayoría cambia aparecen primero en el inspector de la tarjeta:

- **Progreso:** una barra, el tiempo, ambos o nada. El reproductor debe indicar `media_duration` y `media_position`;
  uno que no lo hace no muestra ninguno de los dos.
- **Botones de reproducción:** anterior, reproducir/pausa y siguiente bajo el texto.
- **Botones de volumen:** más bajo, silencio y más alto bajo el texto. Con ellos, un toque en un indicador de volumen
  también silencia. Las dos filas de botones necesitan una tarjeta de dos filas o más.
- **Portada:** junto al texto, si la tarjeta tiene al menos dos celdas de ancho y la pantalla puede mostrar imágenes
  (las placas pequeñas no pueden). Activada por defecto.
- **Álbum:** una línea con el álbum bajo el artista, si la tarjeta es lo bastante alta.
- **Sensor de tempo:** un sensor con el tempo de la música; si hay uno elegido, una línea como «138 BPM» bajo el artista
  y el álbum (ver «Tempo» más abajo).
- **Tamaño del texto:** pequeño, mediano (por defecto) o grande, para el título, el artista y las líneas de debajo.
- **Barra de volumen:** una barra vertical a lo largo del borde derecho de la tarjeta; un toque en ella pone el volumen
  a esa altura. Necesita dos columnas.

Las demás están en tres grupos, plegados hasta que los abras.

**Portada y texto**

- **Lado de la portada:** a la izquierda (por defecto) o a la derecha del texto.
- **Ajuste de la portada:** llenar el cuadrado y recortar lo que sobra (por defecto), o mostrar la imagen entera, para
  portadas que no son cuadradas.
- **Dirección de la carátula:** la dirección de una imagen en Home Assistant, mostrada en lugar de la imagen del propio
  reproductor, por ejemplo una imagen de plantilla con la carátula del reproductor (ver «La carátula» más abajo).
- **Posición del texto:** en el centro (por defecto), arriba o abajo junto a la portada. Arriba o abajo, el texto se
  alinea con el borde superior o inferior de la portada.
- **Alineación del texto:** a la izquierda (por defecto) o centrado.

**Progreso y volumen**

- **Tiempo:** reproducido y total (`1:23 / 4:56`, por defecto), el tiempo restante (`-3:33`), o reproducido y
  restante (`1:23 / -3:33`).
- **Altura de la barra de progreso:** de 2 a 16 píxeles.
- **Color de las barras:** el relleno de la barra de progreso y de la barra de volumen: el color de acento de la
  pantalla (por defecto), verde, ámbar, rojo, azul, morado, o como el texto. Son los colores del núcleo, legibles en
  claro y en oscuro; Tessera no permite colores propios.
- **Indicador de volumen:** el volumen en el extremo derecho de la línea sobre la barra de progreso, junto al tiempo:
  durante tres segundos tras un cambio (por defecto), siempre o nunca. Necesita `volume_level`; un reproductor
  silenciado muestra «Silenciado».
- **Indicador grande de volumen:** durante tres segundos tras un cambio de volumen, el número y un altavoz, medio
  transparentes sobre toda la tarjeta. Con los botones de volumen, un toque en él silencia.
- **Paso del volumen:** cuánto cambian el volumen los botones de volumen, de 1 a 25 %. Vacío (por defecto): el paso del
  propio reproductor, a menudo solo 1 o 2 %. Con un paso, los botones fijan el volumen (`volume_set`) y los toques
  rápidos se suman.

**Comportamiento**

- **Signo de pausa:** mientras el reproductor está en pausa, un signo de pausa medio transparente sobre toda la
  tarjeta.
- **Color de la tarjeta al reproducir:** la tarjeta toma uno de los colores de tarjeta de la pantalla (rojo, naranja,
  amarillo, verde, menta, azul, morado, rosa, gris) mientras el reproductor reproduce, y vuelve a su propio color en
  pausa o parada. Desactivado por defecto.
- **Sin reproducción:** mientras el reproductor no reproduce nada, palabras (por defecto) o una tarjeta vacía.
- **Palabras sin reproducción:** tus propias palabras en lugar de «Nada en reproducción».
- **Toque:** lo que hace un toque fuera de los botones y de la barra de volumen: reproducir/pausa y saltar en la barra
  de progreso (por defecto), solo reproducir/pausa, solo saltar, o nada (para una tarjeta que se toca sin querer).

## Tarjeta «Botón SCMT»

Un botón para el mismo reproductor: anterior, reproducir/pausa, siguiente, más alto o más bajo. Elige el botón en las
opciones de la tarjeta y coloca tantas de estas tarjetas como quieras, junto a la tarjeta «SCMT».

## Puesta en marcha

1. Añade el plugin a tu pantalla en Tessera (Plugins) y compila la pantalla. SCMT 1.1.0 necesita Tessera 0.4.98 o
   posterior (API de plugins 0.26).
2. Coloca las tarjetas en el diseño.
3. En el inspector de cada tarjeta, elige el reproductor. Sirve cualquier entidad `media_player`, por ejemplo la que
   HASS.Agent crea a partir de la sesión multimedia de Windows, o la integración de Spotify.
4. Asegúrate de que la pantalla pueda ejecutar acciones de Home Assistant. Tessera lo activa para una pantalla que
   añadió él mismo a Home Assistant; para una pantalla añadida a mano, marca **Allow the device to perform Home Assistant actions**
   (en español, más o menos «Permitir que el dispositivo realice acciones de Home Assistant») en las opciones de la
   integración ESPHome para ese dispositivo.

Probado en una Guition ESP32-S3 con pantalla de 4 pulgadas (480 × 480). Otras placas aún no se han probado; cuéntame
en una incidencia cómo funciona en la tuya.

Los botones usan las acciones de Home Assistant `media_player.media_play_pause`, `media_next_track`,
`media_previous_track`, `volume_up`, `volume_down`, `media_seek`, `volume_mute` y `volume_set`. Un reproductor que no
admita alguna de ellas la ignora.

## Tempo

La opción «Sensor de tempo» de la tarjeta «SCMT» muestra el tempo de la música como línea bajo el artista (y el
álbum). Home Assistant no conoce un tempo propio, así que viene de un sensor, por ejemplo el que HASS.Agent crea a
partir de [BPM2SCMT](https://github.com/Schumey/BPM2SCMT), que mide lo que reproduce un PC con Windows.

En el inspector de la tarjeta, elige el sensor en «Sensor de tempo». Su estado debe ser el tempo como número (`138`);
`unknown` o vacío oculta la línea. Tessera envía el sensor con los datos de la tarjeta, así que no hace falta compilar,
y otra elección surte efecto al momento. Cada tarjeta tiene el suyo; déjalo vacío para no mostrar tempo.

La tarjeta muestra el tempo mientras el reproductor suena o está en pausa. Tras una pista nueva espera a que el sensor
tenga el nuevo tempo (estuvo vacío una vez y vuelve a tener un valor), como mucho 12 segundos, para no mostrar el tempo
de la pista anterior.

## La carátula

Por defecto, la carátula es la imagen que Home Assistant mismo tiene para el reproductor (su `entity_picture`); el
plugin no descarga nada de internet.

Una tarjeta solo puede mostrar imágenes de `/api/image/serve/`, `/api/image_proxy/` o `/local/`, y los atributos de
texto se cortan a los 48 bytes. La carátula de algunos reproductores (por ejemplo la de HASS.Agent,
`/api/media_player_proxy/...`) se rechaza por esa razón.

Para estos reproductores existe la opción «Dirección de la carátula» junto con una imagen de plantilla en Home
Assistant.

### La carátula mediante una imagen de plantilla

Una imagen de plantilla es una entidad de Home Assistant que contiene la carátula actual del reproductor. La tarjeta la
muestra a través de `/api/image_proxy/`, una dirección que la aplicación Tessera puede obtener. No hace falta ninguna
automatización, ningún archivo ni ningún cambio en `configuration.yaml`.

1. En Home Assistant, abre **Ajustes → Dispositivos y servicios → Ayudantes → Crear ayudante → Plantilla → Imagen**.
   Ponle un nombre, por ejemplo «SCMT Cover» (la entidad será `image.scmt_cover`), e introduce como URL:

```
http://127.0.0.1{{ state_attr('media_player.your_player', 'entity_picture') }}
```

   Sustituye `media_player.your_player` por tu reproductor. `http://127.0.0.1` es Home Assistant tal como se
   alcanza a sí mismo; la dirección de la imagen del reproductor ya lleva su token, así que Home Assistant puede
   obtenerla sin iniciar sesión.
2. En las opciones de la tarjeta, introduce como «Dirección de la carátula»:

```
/api/image_proxy/image.scmt_cover?v={v}
```

   El ID de la entidad debe coincidir exactamente con el del ayudante (aparece en los ajustes del ayudante).

La dirección se usa exactamente como se escribe, salvo `{v}`: el plugin lo sustituye por un número que cambia con cada
tema, para que la pantalla vuelva a pedirla (Home Assistant ignora la parte `?v=...`). Tres segundos después de un tema
nuevo la pide una vez más, por si la imagen llegó un poco tarde. Una dirección sin `{v}` no cambia nunca, así que la
pantalla muestra la primera imagen que cargó hasta que cambie la dirección.

Para comprobarlo, abre el ayudante en Home Assistant: muestra la carátula actual. Abrir
`http://YOUR_HOME_ASSISTANT/api/image_proxy/image.scmt_cover` en un navegador da «401: Unauthorized»; es normal, porque
la dirección necesita un token (`?token=...`), que la aplicación Tessera envía por sí misma.

Un archivo en la carpeta `www` (`/local/...`) no funciona con la aplicación Tessera actual (0.4.88): obtiene `/local/` a
través del Supervisor, que lo rechaza (403), así que la tarjeta muestra un bloque gris
([MaxGramser/tessera-plugins#6](https://github.com/MaxGramser/tessera-plugins/issues/6)).

## Privacidad

El plugin no hace peticiones de red. Solo lee lo que Home Assistant ya sabe de las entidades elegidas (el reproductor y el sensor de tempo) y llama a las acciones
del reproductor mencionadas arriba cuando tocas una tarjeta. La imagen de plantilla de la carátula se ejecuta en Home
Assistant, no en el plugin.

# SCMT - Simple Customizable Media Tile

[English](README.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md)

Deux tuiles pour Tessera qui affichent et commandent ce que lit un lecteur multimédia de Home Assistant.

## Tuile « SCMT »

Le titre en grandes lettres, l'artiste en dessous et, au choix, une barre de progression en bas.

- Pendant la lecture, le titre et l'artiste. En pause, la même chose, avec le titre atténué.
- Quand rien ne joue, « Aucune lecture » (ou vos propres mots, ou une tuile vide) ; avant le choix d'un lecteur,
  « Choisir un lecteur ».
- Un titre trop large pour la tuile prend d'abord une police plus petite, puis se termine par des points, comme toute
  étiquette de l'écran. De même pour un artiste et un album trop larges.
- Un appui sur la tuile lance la lecture ou la met en pause ; un appui sur la barre de progression va à cet endroit du
  morceau (option « Appui »).

### Options de cette tuile

Les options que la plupart changent viennent en premier dans l'inspecteur de la tuile :

- **Progression :** une barre, le temps, les deux, ou rien. Le lecteur doit pour cela indiquer `media_duration` et
  `media_position` ; un lecteur qui ne le fait pas n'affiche ni l'un ni l'autre.
- **Touches de lecture :** précédent, lecture/pause et suivant sous le texte.
- **Touches de volume :** moins fort, muet et plus fort sous le texte. Avec elles, un appui sur un affichage du volume
  coupe aussi le son. Les deux rangées de touches demandent une tuile de deux rangées ou plus.
- **Pochette :** à côté du texte, si la tuile fait au moins deux cases de large et que l'écran peut montrer des images
  (les petites cartes ne le peuvent pas). Activée par défaut.
- **Album :** une ligne avec l'album sous l'artiste, si la tuile est assez haute.
- **Capteur de tempo :** un capteur avec le tempo de la musique ; s'il y en a un, une ligne comme « 138 BPM » sous
  l'artiste et l'album (voir « Tempo » plus bas).
- **Taille du texte :** petite, moyenne (par défaut) ou grande, pour le titre, l'artiste et les lignes en dessous.
- **Barre de volume :** une barre verticale le long du bord droit de la tuile ; un appui dessus règle le volume à cette
  hauteur. Demande deux colonnes.

Les autres sont dans trois groupes, repliés jusqu'à ce que vous les ouvriez.

**Pochette et texte**

- **Côté de la pochette :** à gauche (par défaut) ou à droite du texte.
- **Cadrage de la pochette :** remplir le carré et couper ce qui dépasse (par défaut), ou montrer l'image entière,
  pour les pochettes qui ne sont pas carrées.
- **Adresse de la pochette :** l'adresse d'une image dans Home Assistant, montrée à la place de l'image du lecteur,
  par exemple une image de modèle avec la pochette du lecteur (voir « La pochette » plus bas).
- **Position du texte :** au milieu (par défaut), en haut ou en bas à côté de la pochette. En haut ou en bas, le texte
  s'aligne sur le bord supérieur ou inférieur de la pochette.
- **Alignement du texte :** à gauche (par défaut) ou centré.

**Progression et volume**

- **Temps :** écoulé et total (`1:23 / 4:56`, par défaut), le temps restant (`-3:33`), ou écoulé et restant
  (`1:23 / -3:33`).
- **Hauteur de la barre de progression :** de 2 à 16 pixels.
- **Couleur des barres :** le remplissage de la barre de progression et de la barre de volume : la couleur d'accent de
  l'écran (par défaut), vert, ambre, rouge, bleu, violet, ou comme le texte. Ce sont les couleurs du cœur, lisibles en
  clair et en sombre ; Tessera n'autorise pas de couleur à soi.
- **Affichage du volume :** le volume au bout droit de la ligne au-dessus de la barre de progression, à côté du temps :
  pendant trois secondes après un changement (par défaut), toujours, ou jamais. Demande `volume_level` ; un lecteur
  muet affiche « Muet ».
- **Grand affichage du volume :** pendant trois secondes après un changement de volume, le nombre et un haut-parleur, à
  demi transparents sur toute la tuile. Avec les touches de volume, un appui dessus coupe le son.
- **Pas du volume :** de combien les touches de volume changent le volume, de 1 à 25 %. Vide (par défaut) : le pas du
  lecteur lui-même, souvent 1 ou 2 % seulement. Avec un pas, les touches règlent le volume (`volume_set`), et les
  appuis rapides s'additionnent.

**Comportement**

- **Signe de pause :** tant que le lecteur est en pause, un signe de pause à demi transparent sur toute la tuile.
- **Couleur de la carte en lecture :** la carte de la tuile prend une des couleurs de carte de l'écran (rouge, orange,
  jaune, vert, menthe, bleu, violet, rose, gris) pendant la lecture, et reprend sa propre couleur en pause ou à
  l'arrêt. Désactivée par défaut.
- **Sans lecture :** tant que le lecteur ne joue rien, des mots (par défaut) ou une tuile vide.
- **Mots sans lecture :** vos propres mots au lieu de « Aucune lecture ».
- **Appui :** ce que fait un appui en dehors des touches et de la barre de volume : lecture/pause et saut sur la barre
  de progression (par défaut), lecture/pause seulement, saut seulement, ou rien (pour une tuile qu'on touche par
  mégarde).

## Tuile « Bouton SCMT »

Un bouton pour le même lecteur : précédent, lecture/pause, suivant, plus fort ou moins fort. Choisissez le bouton dans
les options de la tuile et placez autant de ces tuiles que vous voulez, à côté de la tuile « SCMT ».

## Mise en place

1. Ajoutez le plugin à votre écran dans Tessera (Plugins) et compilez l'écran. SCMT 1.1.0 demande Tessera 0.4.98 ou
   plus récent (API de plugin 0.26).
2. Placez les tuiles dans la mise en page.
3. Dans l'inspecteur de chaque tuile, choisissez le lecteur. Toute entité `media_player` convient, par exemple celle que
   HASS.Agent crée à partir de la session multimédia de Windows, ou l'intégration Spotify.
4. Vérifiez que l'écran a le droit d'exécuter des actions Home Assistant. Tessera l'active pour un écran qu'il a
   ajouté lui-même à Home Assistant ; pour un écran ajouté à la main, cochez **Allow the device to perform Home Assistant actions**
   (en français, à peu près « Autoriser l'appareil à effectuer des actions Home Assistant ») dans les options de
   l'intégration ESPHome pour cet appareil.

Essayé sur un Guition ESP32-S3 avec un écran de 4 pouces (480 × 480). Les autres cartes ne sont pas encore testées ;
dites-moi dans un ticket comment il fonctionne sur la vôtre.

Les boutons utilisent les actions Home Assistant `media_player.media_play_pause`, `media_next_track`,
`media_previous_track`, `volume_up`, `volume_down`, `media_seek`, `volume_mute` et `volume_set`. Un lecteur qui ne
prend pas l'une d'elles en charge l'ignore.

## Tempo

L'option « Capteur de tempo » de la tuile « SCMT » affiche le tempo de la musique en ligne sous l'artiste (et l'album).
Home Assistant ne connaît pas de tempo par lui-même : il vient donc d'un capteur, par exemple celui que HASS.Agent crée
à partir de [BPM2SCMT](https://github.com/Schumey/BPM2SCMT), qui mesure ce que joue un PC Windows.

Dans l'inspecteur de la tuile, choisissez le capteur sous « Capteur de tempo ». Son état doit être le tempo sous forme
de nombre (`138`) ; `unknown` ou vide masque la ligne. Tessera envoie le capteur avec les données de la tuile : il ne
demande donc aucune compilation, et un autre choix agit tout de suite. Chaque tuile a le sien ; laissez vide pour aucun
tempo.

La tuile affiche le tempo tant que le lecteur joue ou est en pause. Après un nouveau morceau, elle attend que le capteur
ait le nouveau tempo (il a été vide une fois et a de nouveau une valeur), au plus 12 secondes, pour ne pas afficher le
tempo du morceau précédent.

## La pochette

Par défaut, la pochette est l'image que Home Assistant possède lui-même pour le lecteur (son `entity_picture`) ; le
plugin ne charge rien depuis Internet.

Une tuile ne peut afficher que des images venant de `/api/image/serve/`, `/api/image_proxy/` ou `/local/`, et les
attributs texte sont coupés à 48 octets. La pochette de certains lecteurs (par exemple celui de HASS.Agent,
`/api/media_player_proxy/...`) est refusée pour cette raison.

Pour ces lecteurs, il y a l'option « Adresse de la pochette » avec une image de modèle (template) dans Home Assistant.

### La pochette par une image de modèle

Une image de modèle est une entité de Home Assistant qui contient la pochette actuelle du lecteur. La tuile l'affiche
via `/api/image_proxy/`, une adresse que l'application Tessera peut récupérer. Il ne faut ni automatisation, ni
fichier, ni modification de `configuration.yaml`.

1. Dans Home Assistant, ouvrez **Paramètres → Appareils et services → Entrées → Créer une entrée → Modèle → Image**.
   Donnez-lui un nom, par exemple « SCMT Cover » (l'entité est alors `image.scmt_cover`), et saisissez comme URL :

```
http://127.0.0.1{{ state_attr('media_player.your_player', 'entity_picture') }}
```

   Remplacez `media_player.your_player` par votre lecteur. `http://127.0.0.1` est Home Assistant tel qu'il se joint
   lui-même ; l'adresse de l'image du lecteur contient déjà son jeton, donc Home Assistant peut la récupérer sans
   connexion.
2. Dans les options de la tuile, saisissez comme « Adresse de la pochette » :

```
/api/image_proxy/image.scmt_cover?v={v}
```

   L'ID d'entité doit correspondre exactement à celui de l'entrée (il figure dans les paramètres de l'entrée).

L'adresse est utilisée exactement comme saisie, sauf `{v}` : le plugin le remplace par un nombre qui change à chaque
titre, pour que l'écran redemande (Home Assistant ignore la partie `?v=...`). Trois secondes après un nouveau titre, il
redemande une fois, au cas où l'image serait arrivée un peu tard. Une adresse sans `{v}` ne change jamais, donc l'écran
montre la première image chargée jusqu'à ce que l'adresse change.

Pour vérifier, ouvrez l'entrée dans Home Assistant : elle montre la pochette actuelle. Ouvrir
`http://YOUR_HOME_ASSISTANT/api/image_proxy/image.scmt_cover` dans un navigateur donne « 401: Unauthorized » ; c'est
normal, car l'adresse demande un jeton (`?token=...`), que l'application Tessera envoie elle-même.

Un fichier dans le dossier `www` (`/local/...`) ne fonctionne pas avec l'application Tessera actuelle (0.4.88) : elle
récupère `/local/` via le Supervisor, qui le refuse (403), donc la tuile affiche un bloc gris
([MaxGramser/tessera-plugins#6](https://github.com/MaxGramser/tessera-plugins/issues/6)).

## Confidentialité

Le plugin ne fait aucune requête réseau. Il lit seulement ce que Home Assistant sait déjà des entités choisies (le lecteur et le capteur de tempo), et
appelle les actions du lecteur citées plus haut quand vous appuyez sur une tuile. L'image de modèle de la pochette
s'exécute dans Home Assistant, pas dans le plugin.

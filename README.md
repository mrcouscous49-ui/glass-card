# Glass Card

Des cartes **glassmorphism** pour Home Assistant : effet verre dépoli, coins arrondis, toggles façon iOS. Éditeur visuel pour chaque carte, aucune dépendance.

![Dashboard Glass Card](https://raw.githubusercontent.com/mrcouscous49-ui/glass-card/main/images/dashboard.webp)

| Carte | Rôle |
|---|---|
| `glass-card` | Une tuile : interrupteur, lumière, capteur… |
| `glass-grid-card` · `glass-grid-1-card` · `glass-grid-3-card` | Tuiles carrées regroupées (2, 1 ou 3 colonnes), titre optionnel |
| `glass-thermostat-card` | Thermostat natif habillé en verre, avec pastille d'état |
| `glass-light-card` | Lampe : couleur, luminosité et blanc chaud / froid dans une seule carte |
| `glass-clock-card` | Heure, date et fête du jour |
| `glass-media-card` | Lecteur média : pochette floutée, volume façon Apple |
| `glass-weather-card` | Météo façon Apple : maintenant, heure par heure, semaine |
| `glass-members-card` · `glass-members-badge` | Présence des membres de la maison (carte ou badge) |

Va très bien avec [Glass Nav Card](https://github.com/mrcouscous49-ui/glass-nav-card).

## Installation

### Via le Marketplace (recommandé)

Glass Card fait partie du catalogue officiel.

1. **Paramètres → Marketplace** (ou **HACS** sur les versions de Home Assistant antérieures à 2026.11)
2. Cherchez **Glass Card** → **Télécharger**
3. Rechargez la page (Ctrl+F5)

### Via un dépôt personnalisé (si la carte n'apparaît pas dans la recherche)

1. **Paramètres → Marketplace** → ⋮ → **Dépôts personnalisés**
2. URL : `https://github.com/mrcouscous49-ui/glass-card` — Type : **Tableau de bord** (Dashboard)
3. Cherchez **Glass Card** → **Télécharger**, puis rechargez la page (Ctrl+F5)

### Manuelle

1. Copiez `glass-card.js` dans `/config/www/`
2. Paramètres → Tableaux de bord → ⋮ → **Ressources** → Ajouter `/local/glass-card.js` (type *Module JavaScript*)

## Glass Card (une tuile)

| Type d'entité | Affichage | Appui court | Appui long |
|---|---|---|---|
| `switch`, `light`, `fan`, `input_boolean`, `automation`, `siren`, `humidifier` | icône + toggle + nom + état | allume / éteint | fenêtre de détail |
| Tout le reste (`sensor`, `binary_sensor`, `climate`…) | icône + valeur + nom | fenêtre de détail | fenêtre de détail |

Pour une lumière allumée, l'accent prend la vraie couleur de l'ampoule et la luminosité s'affiche (`Allumé · 80 %`).

Pour un capteur (température, humidité, consommation…), la tuile affiche sa valeur en grand à la place de l'interrupteur, seule ou dans une grille au milieu des boutons :

<img src="https://raw.githubusercontent.com/mrcouscous49-ui/glass-card/main/images/sensors.png" alt="Capteur et interrupteurs dans une grille" width="420">

Modifier le dashboard → **Ajouter une carte** → cherchez **Glass Card** → choisissez votre entité.

En YAML :

```yaml
type: custom:glass-card
entity: switch.guirlande
```

```yaml
type: custom:glass-card
entity: sensor.salon_temperature
name: Salon
icon: mdi:thermometer
color: [255, 149, 0]
blur: 20
opacity: 12
```

## Options

| Option | Type | Défaut | Description |
|---|---|---|---|
| `entity` | string | **obligatoire** | L'entité à afficher |
| `name` | string | nom de l'entité | Nom affiché |
| `icon` | string | icône de l'entité | Ex. `mdi:lamp` |
| `square` | booléen | `true` | Tuile carrée, de la même taille que celles des grilles. `false` : rectangle 6 × 2 |
| `icon_on` | string | = `icon` | Icône affichée quand c'est allumé (ex. `mdi:video` / `mdi:video-off`) |
| `color` | `[r, g, b]` | vert iOS `[52, 199, 89]` | Couleur d'accent (toggle et icône actifs) |
| `blur` | nombre (px) | `15` | Intensité du flou derrière la carte |
| `opacity` | nombre (%) | `10` | Opacité du verre |
| `show_state` | booléen | `true` | Affiche l'état sous le nom (interrupteurs) |
| `icon_glow` | booléen | `true` | L'icône s'illumine de la couleur d'accent quand c'est allumé. `false` : l'icône reste blanche, seul l'interrupteur se colore |

## Glass Grid Card : plusieurs interrupteurs dans un bloc

Regroupe plusieurs tuiles dans un seul bloc de verre. Dans l'éditeur visuel, il suffit de choisir les entités.

<img src="https://raw.githubusercontent.com/mrcouscous49-ui/glass-card/main/images/grids.webp" alt="Glass Grid Card" width="360">

```yaml
type: custom:glass-grid-card
columns: 2
icon_glow: false
entities:
  - switch.cellier
  - fan.vmc
  - entity: light.exterieur
    name: Lumière ext.
    icon: mdi:outdoor-lamp
```

Capteurs et interrupteurs peuvent être mélangés dans la même grille :

```yaml
type: custom:glass-grid-card
title: Salon
entities:
  - sensor.salon_temperature
  - sensor.salon_humidite
  - switch.guirlande
  - light.salon
```

Chaque entité peut être un simple id, ou un objet avec `entity`, `name`, `icon`, `icon_on`, `color`, `icon_glow`, `show_state` pour la personnaliser.

| Option | Type | Défaut | Description |
|---|---|---|---|
| `entities` | liste | **obligatoire** | Les entités à afficher |
| `title` | string | aucun | Titre affiché en haut du bloc (pour classer : « Extérieur », « Cuisine »…) |
| `columns` | nombre | `2` | Nombre de tuiles par ligne (1 à 4) |
| `square` | booléen | `true` | Tuiles carrées, bloc ajusté au contenu. `false` : tuiles étirées sur toute la hauteur du bloc |
| `color`, `blur`, `opacity`, `icon_glow` | | comme ci-dessus | Appliqués à tout le bloc |
| `show_state` | booléen | `false` | Affiche l'état sous chaque nom |

Deux variantes sont aussi dans le sélecteur de cartes, mêmes options :

| Carte | Colonnes | Largeur par défaut |
|---|---|---|
| `custom:glass-grid-1-card` | 1 (liste verticale) | 4 / 12 |
| `custom:glass-grid-card` | 2 | 8 / 12 |
| `custom:glass-grid-3-card` | 3 | 12 / 12 |

Les largeurs sont choisies pour que les tuiles aient la même taille d'une carte à l'autre (gardez « taille recommandée » activé dans *Mise en page*).

Dans l'éditeur visuel, chaque entité a son volet dépliable pour changer son **nom**, son **icône** et son **icône quand allumé**.

## Glass Thermostat Card

Le cadran thermostat natif de Home Assistant (consigne, + / −, modes) habillé en verre, avec une **pastille d'état** et un contour qui change de couleur :

| Pastille | Couleur | Quand |
|---|---|---|
| En chauffe | orange | le chauffage tourne |
| Refroidit | bleu | la climatisation tourne |
| Consigne atteinte | vert | température actuelle ≥ consigne |
| En attente | jaune | allumé, sous la consigne, mais pas en chauffe |
| Éteint | gris | mode arrêt ou appareil indisponible |

```yaml
type: custom:glass-thermostat-card
entity: climate.poele
name: Poêle
show_modes: true
```

**Jauge de granulés (facultative).** Si vous avez un capteur de niveau de granulés (en %, ou en kg avec `pellet_max`), ajoutez-le et une jauge verticale apparaît à droite du cadran : verte au-dessus de 40 %, orange jusqu'à 15 %, rouge et clignotante en dessous. Un appui ouvre l'historique du capteur. Dans l'éditeur visuel : activez « Jauge de niveau de granulés » puis choisissez le capteur.

```yaml
type: custom:glass-thermostat-card
entity: climate.poele
pellet_entity: sensor.niveau_granules
```

<p align="center">
  <img src="images/pellet.jpg" alt="Glass Thermostat Card avec jauge de granulés" width="420">
  &nbsp;
  <img src="images/pellet-settings.jpg" alt="Réglages de la jauge de granulés" width="300">
</p>

Chaque bac est différent : les **seuils** (orange / rouge) et les **couleurs** de la jauge se règlent carte par carte.

**Notification quand le bac se vide.** Choisissez un ou plusieurs appareils (« Envoyer une notification à ») et le niveau d'alerte : la carte crée elle-même une **automatisation Home Assistant** (« Glass Card · Granulés bas »). La notification part donc même quand personne n'a le tableau de bord ouvert, une fois à chaque passage sous le seuil. Changer les destinataires ou le seuil dans la carte met l'automatisation à jour ; retirer tous les destinataires la supprime. Réservé aux administrateurs (c'est en ouvrant le tableau de bord avec un compte admin que l'automatisation est créée).

```yaml
type: custom:glass-thermostat-card
entity: climate.poele
pellet_entity: sensor.niveau_granules
pellet_warn: 50
pellet_low: 25
pellet_notify:
  - mobile_app_iphone_arthur
  - mobile_app_iphone_demma
pellet_notify_below: 20
```

| Option | Type | Défaut | Description |
|---|---|---|---|
| `entity` | string | **obligatoire** | Une entité `climate.*` |
| `name` | string | nom de l'entité | Nom affiché |
| `show_modes` | booléen | `true` | Boutons de mode sous le cadran (chauffage, arrêt…) |
| `pellet_entity` | string | aucun | Capteur de niveau de granulés : affiche une jauge à droite du cadran |
| `pellet_max` | nombre | `100` | Valeur du capteur quand le réservoir est plein, si le capteur n'est pas en % (ex. 15 pour un capteur en kg) |
| `show_pellet` | booléen | `true` si `pellet_entity` est rempli | Masquer la jauge sans retirer le capteur |
| `pellet_warn` · `pellet_low` | nombre (%) | `40` · `15` | Seuils de la jauge : orange en dessous du premier, rouge (et clignotante) en dessous du second |
| `pellet_color_ok` · `pellet_color_warn` · `pellet_color_low` | `[r, g, b]` | vert · orange · rouge | Couleurs de la jauge pour chaque niveau |
| `pellet_notify` | liste | aucune | Où envoyer l'alerte : services `notify` (ex. `mobile_app_iphone_arthur`) et/ou `persistent_notification` |
| `pellet_notify_below` | nombre (%) | `20` | Niveau sous lequel la notification part |
| `blur`, `opacity` | | `15`, `10` | Comme pour les autres cartes |

## Glass Light Card

Une lampe en verre avec tous ses réglages dans une seule carte : **roue de couleur**, **luminosité** et **blanc chaud / froid**, plus les préréglages de Zigbee2MQTT (très froid → très chaud).

![Glass Light Card](images/light.png)

```yaml
type: custom:glass-light-card
entity: light.chambre
```

Il suffit de choisir la lampe : la carte s'adapte à ce qu'elle sait faire.

| Lampe | Ce qui s'affiche |
|---|---|
| Couleur (RGB) | roue de couleur, luminosité, chaud / froid |
| Blanc réglable | luminosité, chaud / froid |
| Variateur simple | luminosité |
| Ampoule on / off | interrupteur seul |

- **Roue** : le tour choisit la couleur, la distance au centre l'intensité (centre = blanc).
- **Barres** : on glisse ou on clique. Pendant un glissé, une commande part au plus toutes les 300 ms pour ne pas saturer le réseau Zigbee, et la dernière au relâchement.
- Le mode actif ressort : en couleur, la barre chaud / froid est grisée ; en blanc, c'est la roue. Le préréglage le plus proche de la température actuelle s'allume.
- L'icône prend la couleur de la lumière ; un appui dessus ouvre la fenêtre de détail.

| Option | Type | Défaut | Description |
|---|---|---|---|
| `entity` | string | **obligatoire** | Une entité `light.*` |
| `name` | string | nom de l'entité | Nom affiché |
| `icon` | string | icône de l'entité | Ex. `mdi:lamp` |
| `show_presets` | booléen | `true` | Boutons très froid / froid / neutre / chaud / très chaud |
| `blur`, `opacity` | | `15`, `10` | Comme pour les autres cartes |

## Glass Clock Card

L'heure et la date, chaque élément activable, avec la **fête du jour** (calendrier français intégré, aucun service externe).

```yaml
type: custom:glass-clock-card
show_weekday: true
show_date: true
show_year: false
show_seconds: false
show_saint: true
```

Le format 12 / 24 h et le fuseau horaire suivent le profil de l'utilisateur dans Home Assistant.

## Glass Media Card

<img src="https://raw.githubusercontent.com/mrcouscous49-ui/glass-card/main/images/media.png" alt="Glass Media Card" width="420">

Lecteur média sans dépendance : titre, artiste et volume, barre de volume façon Apple (glisser pour régler), boutons précédent / lecture / suivant et pochette d'album floutée en fond.

Fonctionne avec n'importe quelle entité `media_player` : barre de son (Bose, Sonos…), enceinte AirPlay, Apple TV, Chromecast, Spotify… Choisissez simplement l'entité dans l'éditeur.

```yaml
type: custom:glass-media-card
entity: media_player.salon
```

| Option | Défaut | Description |
|---|---|---|
| `show_volume` | `true` | Barre de volume et bouton muet |
| `show_controls` | `true` | Boutons précédent / lecture / suivant |
| `show_artwork` | `true` | Pochette floutée en fond pendant la lecture |
| `show_power` | `true` | Bouton marche / arrêt |

Les boutons s'adaptent à ce que l'appareil supporte, et sont masqués quand il est éteint. Un appui sur le titre ouvre le détail.

## Glass Weather Card

<img src="https://raw.githubusercontent.com/mrcouscous49-ui/glass-card/main/images/weather.png" alt="Glass Weather Card" width="420">

Météo façon Apple : température actuelle, condition, min / max du jour, détails, prévisions heure par heure et sur plusieurs jours avec barres de températures.

```yaml
type: custom:glass-weather-card
entity: weather.maison
hours: 6
days: 5
```

| Option | Défaut | Description |
|---|---|---|
| `show_details` | `true` | Ressenti, humidité, vent |
| `show_hourly` / `hours` | `true` / `6` | Prévisions par heure |
| `show_daily` / `days` | `true` / `5` | Prévisions par jour |

## Glass Members Card

<img src="https://raw.githubusercontent.com/mrcouscous49-ui/glass-card/main/images/members.png" alt="Glass Members Badge" width="160">

Les membres de la maison : photo de chaque personne, pastille **verte** quand elle est à la maison (grise et photo en noir et blanc sinon), et compteur `présents / total`. Un appui sur un avatar ouvre le détail de la personne.

```yaml
type: custom:glass-members-card
title: Membres
entities:
  - person.alice
  - person.bob
```

| Option | Défaut | Description |
|---|---|---|
| `entities` | **obligatoire** | Les entités `person.*` (ajoutées depuis l'éditeur visuel) |
| `title` | `Membres` | Titre de la carte |
| `show_count` | `true` | Compteur présents / total |
| `blur`, `opacity` | `15`, `10` | Comme pour les autres cartes |

Sans photo de profil, l'initiale du nom s'affiche.

**En badge** (rangée du haut d'une vue sections) : Modifier → **Ajouter un badge** → *Glass Members Badge*, mêmes options.

```yaml
badges:
  - type: custom:glass-members-badge
    entities:
      - person.alice
      - person.bob
```

> Astuce : l'effet verre se voit le mieux sur un dashboard avec une image de fond.

## Licence

MIT

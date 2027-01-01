# 3D Energy House by Lutarym

[English](README.md) · [Deutsch](README.de.md) · **Français** · [日本語](README.ja.md)

![Aperçu de la carte avec des données d’exemple](docs/preview.png)

Vue 3D orientable d’une maison individuelle pour Home Assistant, avec étages, forme du toit, températures des pièces, humidité, température extérieure, variation de température, historique, fenêtres ouvertes, position du soleil, flux d’énergie, jardin et ciel selon l’heure.

L’interface est disponible en allemand, anglais, français et japonais et suit la langue réglée dans Home Assistant.

## Fonctions

- 1 à 5 étages, noms libres, masquables un par un
- Quatre formes de toit : plat, à deux pans, à quatre pans, à un pan
- Image du plan comme modèle, les pièces se tracent dessus à la souris
- Annexes hors du bâtiment principal, par exemple abri voiture ou véranda
- Types de pièces libres, avec suggestions et couleur personnelle
- Température, humidité, les deux ou variation comme affichage
- Température extérieure dans le panneau d’information et sur un panneau devant la maison
- Inscriptions à plat sur le sol des pièces, elles tournent avec la maison
- Historique avec curseur et bouton de lecture
- Cinq styles à choisir dans le menu : maison de poupée, image thermique, hologramme, colonnes et classique
- Étages écartés et rapprochés par un bouton, plus finement avec un curseur
- Ciel selon l’heure avec nuages, coucher de soleil et étoiles
- La nuit, lumière chaude dans les pièces et devant les murs extérieurs
- Jardin avec pelouse, haie et arbres, chemin vers le couloir et allée vers l’abri voiture
- Les fenêtres et portes ouvertes signalent la pièce
- Flèche du nord, lumière selon la position du soleil et lune avec sa phase selon l’heure
- Flux d’énergie : modules PV sur le toit, pompe à chaleur et borne de recharge avec valeurs en direct
- La maison est centrée automatiquement et peut être déplacée à tout moment
- Menu dépliable à gauche, fermé par défaut
- Les réglages du menu restent enregistrés pour votre utilisateur, sur tous les appareils
- La carte utilise toute la hauteur visible, et toute la surface dans la vue panneau
- Éditeur visuel complet avec un grand éditeur de pièces en plein écran

## Installation avec HACS

1. Ouvrir HACS
2. Dépôts personnalisés
3. Saisir l’URL du dépôt, catégorie : Dashboard
4. Installer
5. Recharger le navigateur

## Installation manuelle

1. Copier `house-3d-card.js` et `three.module.min.js` dans `/config/www/`
2. Dans les ressources du tableau de bord, ajouter `/local/house-3d-card.js` avec le type module JavaScript
3. Recharger Home Assistant dans le navigateur

Important : n’intégrez la carte que d’une seule façon. Si elle figure aussi sous `extra_module_url` dans `configuration.yaml`, la première version chargée reste active. La carte le signale dans la console du navigateur avec les deux numéros de version. La version active est indiquée en haut de l’éditeur.

## Utilisation

| Action | Effet |
|---|---|
| Menu en haut à gauche | déplier vue, affichage, légende et liste des pièces |
| Glisser avec le bouton gauche ou un doigt | tourner |
| Glisser avec le bouton droit | déplacer |
| Maj et glisser | déplacer |
| Deux doigts | zoomer et déplacer |
| Bouton Déplacer | glisser déplace au lieu de tourner, pratique sur tablette |
| Molette | zoomer, après un clic dans l’image |
| Ctrl et molette | zoomer, à tout moment |
| Boutons fléchés | tourner pas à pas |
| Auto | rotation continue, marche et arrêt |
| Centrer | recentrer la maison |
| Clic sur une pièce | sélectionner la pièce, détails à droite |
| Curseur en bas | transparence |
| Étages | écarte puis rapproche les étages |
| Écarter les étages dans le menu | soulève étages et toit en continu |
| Style dans le menu | change le style |

La molette ne zoome qu’après un clic dans l’image. Sinon, le défilement de la page resterait bloqué sur la carte dès que le pointeur passe dessus.

Tant que vous n’avez ni déplacé ni zoomé, la maison est recentrée à chaque changement de taille. Les annexes, le panneau de température extérieure, la flèche du nord ainsi que les appareils et étiquettes du flux d’énergie sont pris en compte. Le jardin ne l’est pas.

## Types d’affichage

| Affichage | Coloration | Inscription |
|---|---|---|
| Temp | selon la température | degrés |
| Humidité | selon l’humidité | pourcentage |
| Les deux | selon la température | les deux valeurs |
| Variation | selon l’écart | écart en kelvins |

L’éditeur définit l’affichage valable tant que rien n’a été choisi dans le menu. Il peut être changé à tout moment dans le menu, le choix reste enregistré.

## Réglages du menu

La carte mémorise vos réglages du menu pour votre utilisateur Home Assistant : style, affichage, options sous Vue, « Écarter les étages » et transparence. À la prochaine ouverture, tout est identique, même sur un autre appareil avec le même utilisateur. La rotation et le zoom ne sont pas mémorisés.

- Si vous modifiez « Style à l’ouverture » ou « Affichage à l’ouverture » dans l’éditeur, ou `opacity` en YAML, le réglage de l’éditeur s’applique de nouveau.
- Les cartes ayant le même titre partagent les réglages.
- Dans l’aperçu de l’éditeur, la carte montre la configuration. Là et en mode édition du tableau de bord, elle n’enregistre rien.

## Température extérieure

Dans l’éditeur, indiquez un capteur ou une entité météo sous Température extérieure. La valeur apparaît en haut du panneau d’information et sur un panneau à plat devant la maison, coloré selon l’échelle de température. Ce panneau peut être masqué séparément dans le menu.

Pour les entités `weather`, l’attribut `temperature` est utilisé. Les entités météo n’ont pas de statistiques à long terme ; la température extérieure reste alors vide dans l’historique. Avec un capteur ayant `state_class: measurement`, l’historique fonctionne aussi.

## Variation

Montre pour chaque pièce la variation de température pendant la période choisie : l’écart entre la valeur la plus basse et la plus haute. Par défaut 24 heures, réglable dans l’éditeur, 0 désactive la fonction.

La base est constituée des minimums et maximums horaires des statistiques à long terme et de la mesure actuelle. Dans l’historique, c’est la période précédant le moment choisi qui compte.

| Écart | Couleur |
|---|---|
| jusqu’à 1 K | vert, stable |
| 1 à 2 K | vert clair |
| 2 à 3 K | jaune |
| 3 à 4 K | orange |
| plus de 4 K | rouge, instable |

Ces niveaux sont un choix de cette carte, pas une norme.

## Historique

Si vous indiquez une période en heures dans l’éditeur, une barre avec curseur, bouton de lecture, heure et bouton Maintenant apparaît en bas. La maison montre alors les valeurs du moment choisi.

Repères : 24 correspond à un jour, 168 à une semaine, 720 à un mois, 8760 à un an. Une lecture dure environ 30 secondes au plus ; pour de longues périodes, des heures sont sautées.

La base est constituée des valeurs horaires des statistiques à long terme, obtenues par `recorder/statistics_during_period`. Elles sont conservées durablement, contrairement aux mesures exactes que le Recorder supprime après `purge_keep_days`, 10 jours par défaut.

Conditions :

- Le capteur possède des statistiques à long terme. C’est le cas des capteurs avec `state_class: measurement`.
- Le capteur n’est pas exclu du Recorder.

S’il manque quelque chose, la barre en donne la raison.

## Styles

Le style se change à tout moment dans le menu sous « Style », le choix reste enregistré. Dans l’éditeur, « Style à l’ouverture » définit celui qui s’applique tant que rien n’a été choisi dans le menu.

| Style | Aspect |
|---|---|
| Maison de poupée | De vrais murs, coupés à mi-hauteur comme une maquette. Sols en bois, carrelage dans la salle de bains, la cuisine et la buanderie, béton dans le garage et l’abri voiture. La température forme une lueur colorée au sol, la maison projette des ombres selon le soleil. Par défaut. |
| Image thermique | Comme une caméra thermique : le sol montre le dégradé, avec des transitions douces vers les pièces voisines, l’air chaud monte en voile lumineux. Les pièces sans capteur sont hachurées. La légende montre le dégradé. |
| Hologramme | Arêtes lumineuses, grille au sol et une colonne de lumière par pièce, d’autant plus haute qu’il fait chaud, avec la valeur au-dessus. Un plan de balayage monte et descend lentement. |
| Colonnes | Dalles claires par pièce, la température en colonne colorée avec la valeur au-dessus, d’autant plus haute qu’il fait chaud, avec des ombres. |
| Classique | Le style précédent avec des pièces colorées translucides. L’image du plan n’apparaît qu’ici. |

Les types d’affichage, les couleurs de la légende, la sélection au toucher et le marquage rouge des fenêtres ouvertes valent pour tous les styles. Le curseur de transparence agit surtout sur le toit.

## Écarter les étages

Le bouton « Étages » en haut écarte doucement les étages, le toit se soulève et le nom de chaque étage apparaît à côté. Un second appui les rapproche. La caméra suit tant que vous n’avez pas déplacé ou zoomé vous-même.

Avec plusieurs étages, le menu propose le curseur « Écarter les étages ». Il soulève les étages supérieurs et le toit, jusqu’à 3,5 m de plus par étage. Les pièces en dessous sont ainsi bien visibles et restent sélectionnables.

## Fenêtres et portes ouvertes

Dans l’éditeur, chaque pièce peut recevoir autant de contacts que voulu, par exemple `binary_sensor` de classe fenêtre, porte, porte de garage ou ouverture. Si l’un d’eux signale `on`, donc ouvert, les arêtes de la pièce deviennent rouges. L’inscription indique « Fenêtre ouverte », « Porte ouverte », « Portail ouvert » ou, s’il y en a plusieurs, leur nombre. La liste des pièces montre un point rouge, le panneau d’information les noms des contacts ouverts.

Les contacts n’ont pas de statistiques à long terme. Ils n’apparaissent donc pas dans l’historique.

## Flèche du nord, soleil et lune

Le nord se définit dans l’éditeur de pièces : tirez la flèche en haut à droite du plan vers le nord ou indiquez l’angle en degrés à côté, dans le sens horaire à partir du haut. La carte ne suppose rien. Une fois le nord défini, une flèche du nord est posée au sol à l’avant gauche.

Le soleil lui-même n’est pas dessiné. Sa lumière vient de la direction où il se trouve, calculée d’après l’heure et le lieu réglé dans Home Assistant. Dans l’historique, la lumière suit l’heure choisie. Sans lieu défini, la carte utilise l’entité `sun.sun` dans la vue en direct.

La lune se trouve dans sa direction et montre la phase actuelle, inversée dans l’hémisphère sud. Si elle est au-dessus de l’horizon la nuit, la faible lumière froide vient de sa direction, un peu plus claire à la pleine lune. La lune a besoin du lieu réglé dans Home Assistant.

Sans nord défini, il n’y a ni flèche du nord ni lune, et la lumière vient de l’avant en biais. Le ciel, les nuages, les étoiles et la couleur de la lumière suivent quand même l’heure.

L’option « Soleil, lune et flèche du nord » du menu masque la flèche et la lune et passe à une lumière uniforme venant de l’avant en biais.

## Ciel et lumière

Le ciel change avec la hauteur du soleil entre jour, crépuscule et nuit. Des nuages passent lentement à l’horizon, blancs à midi, roses au coucher du soleil, sombres la nuit. Quand le soleil est bas, sa lumière devient chaude. Au crépuscule, les étoiles apparaissent peu à peu.

Dès le coucher du soleil, les pièces s’éclairent de l’intérieur et de la lumière tombe au sol devant les murs extérieurs du rez-de-chaussée. Le garage, l’abri voiture et le débarras restent sombres. Dans l’image thermique et l’hologramme, les pièces ne s’éclairent pas en plus et le jardin reste atténué, pour faire ressortir les valeurs.

Dans l’historique, le ciel, la lune et la lumière suivent l’heure choisie. Sans lieu et sans `sun.sun`, le ciel reste sombre et neutre, sans nuages ni étoiles.

## Jardin

Autour de la maison se trouve un terrain avec pelouse et haie.

- Un chemin pavé mène à la pièce de type Couloir, à son premier mur extérieur, cherché dans l’ordre bas, droite, gauche, haut du plan. Sans couloir avec mur extérieur, il mène au milieu de la maison, côté bas.
- Si la pompe à chaleur ou la borne se trouve à cet endroit, le chemin se décale le long du mur.
- Une allée mène au petit côté de l’abri voiture ou, à défaut, du garage. Sans l’un ni l’autre, il n’y a pas d’allée.
- Jusqu’à cinq arbres se placent là où il y a de la place. Le coin en bas à droite du plan reste libre, car la vue par défaut regarde la maison de là.
- Le panneau de température extérieure évite le chemin et l’allée.

L’option « Jardin » du menu masque chemin, allée, haie et arbres. Le sol devient alors une surface calme de la couleur du ciel.

## Flux d’énergie

Dans l’éditeur sous « Flux d’énergie », indiquez les capteurs de puissance de l’installation PV, de la pompe à chaleur et de la borne. Chacun est facultatif, seul ce qui est indiqué est affiché.

- Sous « Pans de toit avec modules PV », vous choisissez les pans qui portent les modules. Les boutons montrent les pans de votre toit avec leur orientation, calculée d’après celle de la maison. Plusieurs pans sont possibles, par exemple est et ouest. Un toit à quatre pans propose les quatre, un toit à un pan le sien. Sur un toit plat, les modules sont légèrement inclinés vers le côté choisi, côte à côte pour plusieurs côtés.
- Sans choix, les modules se trouvent sur le pan le plus au sud, au nord dans l’hémisphère sud, et à plat sur un toit plat. Sans nord défini, ils sont sur le pan du bas du plan ; les boutons n’indiquent alors que les côtés.
- Plus l’installation produit, plus les modules brillent, par rapport à la puissance crête indiquée.
- L’unité extérieure de la pompe à chaleur et la borne se trouvent du côté choisi de la maison, selon le plan de l’éditeur. Si une annexe s’y trouve, l’appareil se place devant son mur extérieur. « Auto » place la borne dans l’abri voiture, sinon dans le garage, et à défaut à droite de la maison.
- Au-dessus des modules et de chaque appareil se trouve une petite étiquette avec la valeur actuelle : PV, PAC pour la pompe à chaleur, et Borne. Elle se tourne vers l’observateur et garde sa taille au zoom.
- Des lignes à points mobiles montrent le sens : des modules vers la maison, de la maison vers la pompe à chaleur et la borne. Plus de puissance signifie des points plus rapides. Sous 5 W, le flux s’arrête et l’étiquette devient grise.
- Le panneau d’information contient le cadre « Énergie » avec toutes les valeurs.

L’unité du capteur est prise en compte, par exemple W ou kW. L’historique montre les moyennes horaires si le capteur a des statistiques à long terme. L’option « Flux d’énergie » du menu masque le tout. Si le toit est masqué, les modules et leur ligne disparaissent aussi.

## Éditeur de pièces

Dans l’éditeur sous « Plan, pièces et nord ». Le bouton « Plein écran » en fait un grand espace de travail : le plan remplit l’écran ; le nord, l’étage, la liste des pièces et les données de la pièce choisie se trouvent à droite. Si le navigateur n’autorise pas le plein écran, l’espace remplit la fenêtre de l’éditeur. Échap ou « Quitter le plein écran » permet de revenir.

| Action | Effet |
|---|---|
| Glisser une pièce | déplacer |
| Tirer les poignées des coins et des bords | changer la taille, les dimensions s’affichent au-dessus de la pièce |
| Tracer un rectangle dans une zone libre | nouvelle pièce, annexe si elle est entièrement hors du bâtiment principal |
| Clic dans le vide | annuler la sélection |
| Touches fléchées | déplacer la pièce choisie de 10 cm, avec Maj de 1 m |
| Suppr | supprimer la pièce choisie |
| Ctrl+Z, Annuler | annuler la dernière étape |
| Ctrl+Y ou Ctrl+Maj+Z, Rétablir | rétablir l’étape |
| Aimant | les bords s’accrochent aux pièces voisines et au bord de la maison, une ligne bleue le montre. Ailleurs, une grille de 10 cm s’applique. |
| Reprendre les pièces de | reprend position, taille et type des pièces d’un autre étage, sans noms, couleurs ni capteurs. Si l’étage a déjà des pièces, choisissez Remplacer ou Ajouter. |

Sur Mac, la touche Commande remplace Ctrl. Les touches agissent dès que vous avez cliqué dans le plan. Dans les champs de texte, l’annulation du navigateur reste active.

Les valeurs peuvent aussi être saisies exactement dans les champs de la pièce choisie. Les noms sont facultatifs. Sans nom, la carte affiche « Pièce 1 », « Pièce 2 », etc.

## Ajouter un plan

1. Placer le plan en PNG ou JPG dans `/config/www/`, par exemple `/config/www/grundriss_eg.png`
2. L’indiquer dans l’éditeur pour l’étage concerné : `/local/grundriss_eg.png`
3. Régler la largeur et la profondeur de la maison en mètres. L’image est étirée sur cette surface, elle doit donc montrer le plan sans marge.
4. Tracer les pièces ou les créer avec « + Pièce » et les glisser au bon endroit

## Annexes

« + Annexe » crée une pièce à côté du bâtiment principal, au premier emplacement libre à droite, en bas, à gauche ou en haut. Le cadre en pointillés marque le bâtiment principal. Si une pièce se trouve plus loin, la zone de dessin s’agrandit. Le toit ne couvre que le bâtiment principal.

## Types de pièces

Champ de texte libre avec suggestions. Les pièces sans capteur prennent la couleur de leur type ; chaque pièce peut aussi avoir sa propre couleur. En YAML, les noms allemands entre parenthèses sont également valables.

| Type | Usage |
|---|---|
| Pièce de vie (Wohnraum) | par défaut |
| Couloir (Flur) | circulation |
| Cage d’escalier (Treppenhaus) | escalier |
| Salle de bains (Bad) | pièce d’eau |
| Cuisine (Küche) | cuisine |
| Buanderie (Wirtschaftsraum) | entretien, technique |
| Débarras (Abstellraum) | rangement |
| Garage | garage fermé |
| Abri voiture (Carport) | ouvert, affiché plus translucide |
| Annexe (Anbau) | véranda, annexe |

## Taille dans le tableau de bord

Par défaut, la carte est aussi haute que la zone visible sous l’en-tête.

- Vue panneau : la carte remplit toute la surface du tableau de bord. Réglez pour cela la vue sur le type « Panneau ».
- Vue sections : la carte prend toute la largeur de la section. Si vous fixez un nombre de lignes, elle remplit exactement cette surface.
- Dans l’aperçu de l’éditeur et en mode édition, elle garde une hauteur de 620 pixels.

Si la carte fait moins de 640 pixels de large, le panneau d’information passe sous l’image.

## Configuration en YAML

```yaml
type: custom:house-3d-card
title: Climat intérieur
opacity: 40
display: temp          # temp, hum, both, fluct
style: dollhouse       # dollhouse, thermal, hologram, columns, classic
house:
  width: 12
  depth: 10
roof:
  type: gable          # flat, gable, hip, mono
  height: 3
  overhang: 0.4
  axis: x              # direction du faîte pour gable et mono
outdoor:
  temp_entity: sensor.aussentemperatur
orientation:
  north_arrow: 225     # flèche du nord sur le plan, degrés dans le sens horaire à partir du haut
energy:
  pv_entity: sensor.pv_leistung
  pv_peak: 10          # puissance crête en kWc
  pv_faces: [bottom]   # pans de toit avec modules: top, right, bottom, left
  heatpump_entity: sensor.waermepumpe_leistung
  heatpump_side: right # top, right, bottom, left
  wallbox_entity: sensor.wallbox_leistung
  wallbox_side: auto   # auto, top, right, bottom, left
fluctuation:
  hours: 24
history:
  hours: 168
floors:
  - name: Rez-de-chaussée
    height: 2.6
    floorplan: /local/grundriss_eg.png
    rooms:
      - name: Séjour
        x: 0
        z: 0
        w: 6
        d: 5
        temp_entity: sensor.wohnzimmer_temperatur
        hum_entity: sensor.wohnzimmer_luftfeuchtigkeit
        contacts:
          - binary_sensor.fenster_wohnzimmer
          - binary_sensor.terrassentuer
      - name: Abri voiture
        type: Carport
        x: 12.2
        z: 0
        w: 3
        d: 6
```

### Options

| Option | Valeurs | Par défaut | Signification |
|---|---|---|---|
| `title` | texte | vide | Titre |
| `opacity` | 5 à 100 | 40 | Transparence des pièces en pourcentage |
| `display` | temp, hum, both, fluct | temp | Affichage à l’ouverture |
| `style` | dollhouse, thermal, hologram, columns, classic | dollhouse | Style à l’ouverture : maison de poupée, image thermique, hologramme, colonnes, classique |
| `house.width` | 3 à 40 | 12 | Largeur de la maison en m |
| `house.depth` | 3 à 40 | 10 | Profondeur de la maison en m |
| `roof.type` | flat, gable, hip, mono | gable | Forme du toit |
| `roof.height` | 0.2 à 10 | 3 | Hauteur du toit en m |
| `roof.overhang` | 0 à 2 | 0.4 | Débord du toit en m |
| `roof.axis` | x, z | x | Direction du faîte |
| `outdoor.temp_entity` | entité | vide | Température extérieure |
| `orientation.north_arrow` | 0 à 359 | vide | Direction de la flèche du nord sur le plan en degrés, sens horaire à partir du haut : 0 haut, 90 droite, 180 bas, 270 gauche. Vide : non défini |
| `energy.pv_entity` | entité | vide | Puissance de l’installation PV |
| `energy.pv_peak` | 0.1 à 10000 | 10 | Puissance crête en kWc, détermine la luminosité des modules |
| `energy.pv_faces` | liste de top, right, bottom, left | vide | Pans de toit avec modules, nommés selon le côté du plan vers lequel le pan descend. Vide : automatique |
| `energy.heatpump_entity` | entité | vide | Puissance de la pompe à chaleur |
| `energy.heatpump_side` | top, right, bottom, left | right | Côté sur le plan |
| `energy.wallbox_entity` | entité | vide | Puissance de la borne |
| `energy.wallbox_side` | auto, top, right, bottom, left | auto | Côté sur le plan, auto : abri voiture ou garage |
| `fluctuation.hours` | 0 à 8760 | 24 | Période de la variation, 0 désactive |
| `history.hours` | 0 à 26280 | 0 | Période de l’historique, 0 désactive |
| `floors[].name` | texte | Étage | Nom |
| `floors[].height` | 1.5 à 6 | 2.6 | Hauteur d’étage en m |
| `floors[].floorplan` | chemin | vide | Image du plan |
| `rooms[].name` | texte | vide | vide signifie numérotation |
| `rooms[].type` | texte | Wohnraum | Type de pièce |
| `rooms[].color` | #rrggbb | vide | couleur personnelle |
| `rooms[].x`, `rooms[].z` | nombre | 0 | coin supérieur gauche en m, négatif pour les annexes |
| `rooms[].w`, `rooms[].d` | nombre | 3 | Largeur et profondeur en m |
| `rooms[].temp_entity` | entité | vide | Température |
| `rooms[].hum_entity` | entité | vide | Humidité |
| `rooms[].contacts` | liste d’entités | vide | Contacts de fenêtre et de porte |

Pour les entités `climate`, `current_temperature` et `current_humidity` sont utilisés, pas la consigne.

## Échelles de couleurs

| Température | Couleur |
|---|---|
| jusqu’à 15 °C | bleu |
| 15 à 18 °C | bleu clair |
| 18 à 22 °C | vert |
| 22 à 25 °C | jaune |
| plus de 25 °C | orange |

| Humidité | Couleur |
|---|---|
| jusqu’à 30 % | orange, sec |
| 30 à 40 % | vert clair |
| 40 à 60 % | vert |
| 60 à 70 % | jaune |
| plus de 70 % | bleu, humide |

Les nombres apparaissent au format de votre langue dans Home Assistant.

## Remarques techniques

- Three.js 0.160.0 (licence MIT) est fourni sous `three.module.min.js` à côté de la carte et fonctionne sans internet. En installation manuelle, copiez les deux fichiers dans le même dossier. Si le fichier manque, Three.js est chargé depuis `unpkg.com`, à défaut depuis `cdn.jsdelivr.net`.
- La carte enregistre les réglages du menu dans les données utilisateur de Home Assistant par `frontend/set_user_data`, sous la clé `house_3d_card`, ou `house_3d_card:Titre` pour une carte avec titre.
- Le dessin n’a lieu que si quelque chose change. Exceptions : la rotation continue, un flux d’énergie actif et le plan de balayage de l’hologramme, ce dernier à environ 25 images par seconde. Tout cela s’arrête hors de la zone visible.
- Maison de poupée et colonnes calculent des ombres, aussi pour la haie et les arbres. Sur des appareils très faibles, image thermique, hologramme ou classique sont plus économes.
- La position et la phase de la lune suivent les formules d’Astronomy Answers (aa.quae.nl), également utilisées par la bibliothèque SunCalc.
- Si la carte n’est pas affichée pendant plus de 15 secondes, elle libère les graphismes 3D. Le navigateur n’atteint ainsi pas sa limite de vues 3D simultanées.
- L’éditeur utilise ses propres champs et ne dépend pas d’éléments internes de Home Assistant.
- L’ancien réglage `orientation.north`, l’orientation du bord supérieur du plan, est toujours lu et converti en flèche du nord. L’éditeur fixait autrefois la valeur 0 sans demander ; elle est donc considérée comme non définie.

## Licence

GNU General Public License v3.0 (GPL-3.0), voir [LICENSE](LICENSE). Three.js est sous licence MIT.

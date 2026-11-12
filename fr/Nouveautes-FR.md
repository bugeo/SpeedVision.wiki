🌐 [Italiano](Novita) · [English](Whats-new-EN) · [Deutsch](Neuigkeiten-DE) · [Español](Novedades-ES) · **Français**

# Nouveautés

Les améliorations les plus récentes, de la plus nouvelle à la plus ancienne. Chacune renvoie à la page qui l'explique.

## Novembre 2026

### Boutons en haut des résultats

Limite de vitesse, statistiques, export et vidéo sont désormais quatre boutons sur une ligne en bas des résultats ; le filtre est un bouton au-dessus de la liste. Filtre, limite et statistiques s'ouvrent dans une fenêtre, la liste des passages reste ainsi visible ; Exporter et Générer la vidéo demandent tout de suite où enregistrer. Voir [Résultats et export](Resultats-et-export-FR).

### Point de fuite estimé à partir des voies

Avec au moins 2 voies, un point rouge indique dans l'étalonnage où pourrait se trouver le point de fuite des segments A et B, calculé à partir des bords de la chaussée et des lignes entre les voies (en supposant des voies de même largeur). Ce n'est qu'une aide : vous décidez d'y orienter ou non les segments. S'il tombe hors de l'image, une flèche rouge sur le bord indique de quel côté il se trouve.

### Vidéo des passages

Dans les résultats, « Créer la vidéo des passages… » enregistre une vidéo MP4 avec le trajet de chaque véhicule correct : la vidéo s'arrête à l'entrée et le chronomètre apparaît, repart, puis s'arrête à la sortie avec le temps mesuré et la vitesse. Elle affiche le logo SpeedVision et les véhicules sont toujours pixellisés. Si la vidéo d'origine a du son, on entend les véhicules pendant que la vidéo défile. Voir [Résultats et export](Resultats-et-export-FR).

### Points qui clignotent à l'étape Route

Les points qu'il reste à déplacer clignotent, pour voir tout de suite quoi faire glisser ; ceux déjà déplacés deviennent blancs avec un contour vert. Dans l'analyse des véhicules, les deux boutons de démarrage sont maintenant l'un sous l'autre. Voir [Route](Route-FR).

### Trois onglets dans les résultats : corrects, à corriger, écartés

Les résultats ont un troisième onglet, « Écartés », avec les véhicules suivis par l'analyse sans passage valide entre les lignes A et B : avant, ils n'étaient pas visibles. Ils se gèrent comme ceux à corriger. Plus aucun véhicule n'est supprimé : « Supprimer » déplace un véhicule de « À corriger » vers « Écartés », et le bouton des passages corrects s'appelle maintenant « À corriger ». Voir [Résultats et export](Resultats-et-export-FR).

### Roues trouvées par un réseau de neurones

Le point où la roue avant touche l'asphalte est maintenant trouvé par un petit réseau de neurones, inclus dans le programme et exécuté sur votre ordinateur. Il a été entraîné sur des vidéos synthétiques du simulateur de route 3D et sur de vraies voitures marquées à la main. Sur une vidéo synthétique de test que le réseau n'a pas vue pendant l'entraînement, l'erreur moyenne de vitesse est passée de 1,8 % à 0,3 %, et la roue est trouvée sur presque toutes les images au lieu d'environ la moitié. L'ancienne méthode reste disponible : à choisir dans « Paramètres », « Mesure avec la roue », « Comment trouver les roues ». Voir [Comment la vitesse est calculée](Calcul-de-la-vitesse-FR).

### Passages corrects et non valides

Dans les résultats, les passages sont répartis en deux onglets. « Passages corrects » contient ceux dont la roue avant a été suivie régulièrement près des lignes A et B, là où la vitesse se décide : seuls ceux-ci entrent dans les statistiques, le graphique, l'export et les PDF. Les autres sont dans « Non valides » : on peut les corriger avec « Modifier », directement dans la liste, et les ramener avec « Déplacer vers les passages valides ». Dans les passages corrects, le bouton « Non valide » déplace un passage vers les non valides sans le supprimer. À l'étape « Analyse des véhicules », les compteurs (véhicules suivis, pistes écartées, images sans mouvement sautées) sont maintenant trois cadres avec une icône. Voir [Résultats et export](Resultats-et-export-FR).

### Paramètres et soutien au projet

La langue et le journal sont maintenant dans la fenêtre « Paramètres », ouverte avec le bouton en forme d'engrenage en haut à droite. Au démarrage, sous « Choisir un fichier… », le bouton « Soutenir le développement de cette application » ouvre la page pour m'offrir un café.

### Distance de la carte dans le cadre de la distance

La carte n'est plus une méthode à part : dans le cadre « Distance entre les lignes », le bouton « Relever sur la carte » ouvre la carte et la distance mesurée revient dans la case. Cela fonctionne avec les deux repères mesurés sur le terrain et avec le point de fuite. Il y a trois méthodes, dans cet ordre : sur le terrain, avec le point de fuite, avec une voiture. Voir [Étalonnage](Etalonnage-FR#distance-relevée-sur-la-carte).

### Limitation de vitesse dans les résultats

Les résultats affichent maintenant une limitation de vitesse (50 km/h au départ) : les tranches du graphique au-dessus de la limite sont rouges, les passages plus rapides ont une bordure rouge et la case « Amendes » compte les véhicules au-dessus de la limite. Le filtre est maintenant un cadre replié qui s'ouvre quand on en a besoin. Voir [Résultats et export](Resultats-et-export-FR).

### Mesure à partir de la roue avant

La vitesse est calculée à partir du point où la **roue avant touche l'asphalte**, et non plus à partir du coin du cadre du véhicule.

- Le point se trouve sur le plan de la route, comme les lignes A et B : il n'y a donc pas d'erreur de parallaxe. Le coin du cadre, lui, correspond au pare-chocs, au-dessus du sol.
- C'est toujours le même point du véhicule, alors que le bord du cadre « bouge » pendant le passage du véhicule (on voit d'abord l'avant, puis le flanc). Sur une vraie vidéo, l'écart entre les deux méthodes était de 6 %.
- La roue est trouvée même quand elle est floue. Si elle n'est pas fiable pour un passage, le programme revient au coin du cadre et l'indique dans les résultats.

Détails : [Calcul de la vitesse](Calcul-de-la-vitesse-FR#le-point-de-référence-du-véhicule).

### Rien à installer

Le zip des [versions](https://github.com/bugeo/SpeedVision/releases) contient déjà .NET et FFmpeg : on l'extrait et on lance `SpeedVision.exe`. Voir [Installation](Installation-FR).

### Deux rapports PDF et une pixellisation plus légère

- Chaque export crée `rapport.pdf`, avec les images en clair, et `rapport_anonymise.pdf`, avec les véhicules pixellisés : c'est celui à partager.
- La pixellisation utilise des carrés plus petits : plaques et visages restent illisibles, mais la forme et la couleur du véhicule sont reconnaissables.
- Le nom de la vidéo n'apparaît plus dans le bandeau avec le logo.

Voir [Résultats et export](Resultats-et-export-FR) et [Confidentialité et limites](Confidentialite-et-limites-FR).

### Un guidage plus simple

- **Date et heure de début** dans une case guidée `__/__/____ __:__:__` : on ne tape que les chiffres. Voir [Vidéo](Video-FR#début-de-lenregistrement).
- **Le programme passe tout seul à l'étape suivante** quand vous confirmez la date (ou continuez sans) et quand les lignes entre les voies sont en place : plus de « Continuer » dans ces étapes.
- **Étape Route dans le bon ordre** : d'abord les bords de la chaussée, puis le nombre de voies, puis les lignes entre les voies. Voir [Route](Route-FR).
- **Vidéos d'exemple** : le bouton « Télécharger des vidéos d'exemple », à côté de « Ouvrir une vidéo », ouvre le dossier des vidéos de test.
- La mesure manuelle s'ouvre depuis les résultats, avec « Modifier » ; ce n'est plus une étape de la barre du haut.
- Nouvelle icône du programme ; le logo en haut ouvre le site.

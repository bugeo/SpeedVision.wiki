🌐 [Italiano](Novita) · [English](Whats-new-EN) · [Deutsch](Neuigkeiten-DE) · [Español](Novedades-ES) · **Français**

# Nouveautés

Les améliorations les plus récentes, de la plus nouvelle à la plus ancienne. Chacune renvoie à la page qui l'explique.

## Novembre 2026

### Roues mieux trouvées

La roue avant est maintenant trouvée sur plus de véhicules : voitures sombres, jantes sombres, grands véhicules proches de la caméra. En plus du pneu sombre avec une jante plus claire, le programme regarde le contour du pneu sur l'asphalte et choisit la roue avant sur toute la trajectoire, en suivant celle qui se déplace avec le véhicule. Sur une vidéo de test aux vitesses connues, la roue avant est maintenant utilisée pour les 6 véhicules (4 avant), et une camionnette mesurée à 31 km/h au lieu de 48 donne maintenant 50. Voir [Calcul de la vitesse](Calcul-de-la-vitesse-FR#le-point-de-référence-du-véhicule).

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

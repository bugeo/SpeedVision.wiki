🌐 [Italiano](Come-si-calcola-la-velocita) · [English](How-speed-is-calculated-EN) · [Deutsch](Geschwindigkeitsberechnung-DE) · [Español](Calculo-de-la-velocidad-ES) · **Français**

# Calcul de la vitesse

## Le principe

Vitesse = distance entre les lignes A et B ÷ temps mis pour la parcourir.

La distance vient de l'[étalonnage](Etalonnage-FR), en mètres. Le temps vient de la vidéo, et c'est là que se trouve la partie délicate : à 30 images par seconde, il s'écoule 33 millisecondes entre une image et la suivante, et à 50 km/h une voiture parcourt presque un demi-mètre.

## Temps réels des images

Chaque image a son propre horodatage lu dans le fichier, et non calculé comme « numéro d'image ÷ images par seconde ». Ainsi, les mesures restent correctes même avec les vidéos à fréquence d'images variable des téléphones.

## L'instant du franchissement

Pour chaque ligne :

1. on cherche la paire d'images qui encadre le franchissement : avant, le véhicule est d'un côté de la ligne, après, de l'autre ;
2. à partir de la distance en pixels entre le point de référence et la ligne, avant et après, on déduit à quelle fraction de l'intervalle le franchissement a eu lieu (interpolation) ;
3. avec plusieurs points autour de la ligne, on utilise une droite de régression, qui réduit le bruit des clics ou du cadre.

Si le véhicule apparaît déjà au-delà de la première ligne, l'instant n'est reconstruit en arrière que s'il manque au plus 120 ms ; sinon le passage est écarté.

Les distances en pixels ne servent qu'à interpoler dans le temps : l'échelle en mètres vient toujours de l'étalonnage, la perspective n'introduit donc pas d'erreur dans ce calcul.

## Le point de référence du véhicule

Dans l'analyse automatique, le point préféré est celui où la **roue avant touche l'asphalte**.

- Il se trouve sur le plan de la route, comme les lignes A et B : il n'y a pas d'erreur de parallaxe.
- C'est toujours le même point du véhicule. Le coin du cadre, en revanche, correspond au pare-chocs, au-dessus du sol, et le bord du cadre change pendant le passage du véhicule : on voit d'abord l'avant, puis le flanc. Lors d'essais sur de vraies vidéos, cela décalait la vitesse de quelques pour cent.

SpeedVision trouve les roues dans la partie basse du cadre de chaque véhicule avec l'une de deux méthodes, à choisir dans « Paramètres », « Mesure avec la roue », « Comment trouver les roues » :

- **Réseau de neurones** (par défaut) : un petit réseau de neurones, inclus dans le programme et exécuté sur votre ordinateur, donne directement le point où chaque roue touche l'asphalte. Il a été entraîné sur des images synthétiques, dont les points exacts sont connus, et sur de vraies voitures marquées à la main. Il fonctionne aussi avec des voitures sombres, des ombres, des reflets et des jantes peu visibles. Sur une vidéo synthétique de test que le réseau n'a pas vue pendant l'entraînement, l'erreur moyenne de vitesse est passée de 1,8 % à 0,3 % ; sur une autre, la précision est semblable à la méthode classique, mais deux fois plus de véhicules sont mesurés avec la roue.
- **Cercles du pneu** (méthode classique, celle des versions précédentes) : cherche un disque avec un pneu sombre et une jante plus claire, qui touche le bas du cadre ; le point au sol est le centre plus le rayon.

La méthode s'applique à partir de la prochaine analyse : pour comparer les deux, relancez l'analyse après l'avoir changée. Dans les deux cas, la roue avant n'est utilisée que si elle est trouvée sur la plupart des images et toujours à la même distance de l'avant ; les « roues » mal placées (ombres, roues cachées) sont écartées.

Seuls les véhicules dont la roue a été bien suivie près des lignes A et B figurent parmi les **passages corrects** : autour de chaque ligne, il faut au moins deux images avec la roue de chaque côté (modifiable dans « Paramètres », « Mesure sur la roue »), sans trous, et des positions qui avancent régulièrement. Un saut signifie que sur ces images autre chose a été pris (la roue arrière, une ombre, un marquage) et la vitesse ne serait pas fiable. Les autres véhicules vont dans les **à corriger**, avec ceux mesurés au coin du cadre décrits ci-dessous : ils ne sont pas exportés tant que vous ne les ramenez pas vous-même parmi les corrects (voir [Résultats et export](Resultats-et-export-FR)). Pour les prises de vue d'en haut, les roues ne sont pas visibles et tous les véhicules s'y retrouvent.

Quand la roue n'est pas fiable (véhicule éloigné ou caché par un autre, obscurité, prise de vue de face), le point est le **coin inférieur du cadre** à l'avant du véhicule : le droit pour ceux qui vont de gauche à droite, le gauche pour ceux qui vont de droite à gauche.

Les résultats, le PDF et `info.txt` indiquent pour chaque passage quel point a été utilisé (« roue avant » ou « coin du cadre »). Le point est le même pour l'entrée et pour la sortie.

Dans la mesure manuelle, c'est vous qui choisissez le point : l'important est que ce soit toujours le même.

## L'incertitude

Chaque vitesse est accompagnée d'une incertitude en km/h, qui combine celles des deux instants de franchissement. Elle ne comprend pas l'erreur sur la distance entre les lignes, qui dépend de la méthode d'étalonnage et s'applique de la même manière à tous les passages.

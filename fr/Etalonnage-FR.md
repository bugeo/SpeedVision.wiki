🌐 [Italiano](Calibrazione) · [English](Calibration-EN) · [Deutsch](Kalibrierung-DE) · [Español](Calibracion-ES) · **Français**

# Étalonnage

L'étalonnage indique au programme **où** mesurer (les lignes A et B) et **à quelle distance** elles se trouvent l'une de l'autre (en mètres). C'est de lui que dépend la précision de chaque vitesse : une erreur de 5 % sur la distance devient une erreur de 5 % sur toutes les vitesses.

Choisissez la méthode dans « Comment étalonner ». Le cadre vert indique toujours l'étape suivante.

| Méthode | Ce qu'il faut | Précision |
|---|---|---|
| Deux repères mesurés sur le terrain | aller sur place avec un mètre ruban | la meilleure |
| Deux repères au sol et point de fuite | deux marques au sol à distance connue, perspective marquée | bonne |
| Une voiture que je reconnais | une voiture d'un modèle connu filmée en entier | bonne, environ ±2–5 % |

La distance entre les lignes peut aussi être relevée sur la carte, sans aller sur place : voir [Distance relevée sur la carte](#distance-relevée-sur-la-carte).

## Avec deux repères mesurés sur le terrain

1. Choisissez deux marques bien visibles au sol le long de la route : le début d'un marquage, une plaque d'égout, un joint de l'asphalte.
2. Mesurez sur place, avec un mètre ruban ou une roue de mesure, leur distance dans le sens de circulation.
3. Cliquez sur « Tracer » à côté de « Ligne A » et tracez la ligne sur la première marque, en travers de la route ; faites de même pour la « Ligne B ».
4. Saisissez la distance en mètres.

Faites glisser les extrémités ou toute la ligne pour la corriger. La molette agrandit, le bouton droit déplace la vue. « Inverser A et B » échange les lignes ; « Recommencer » les efface.

## Avec deux repères au sol et point de fuite

Pour les prises de vue en perspective, quand la route s'éloigne de la caméra.

1. Cliquez sur la vidéo le **repère A** : une marque au sol près de la route.
2. Cliquez le **repère B** : une autre marque au sol le long de la route, dont vous avez mesuré la distance depuis A.
3. Déplacez la souris pour choisir le **point de fuite** : les deux droites pointillées qui partent des repères doivent suivre les lignes transversales de la route (passages piétons, joints, bords des trottoirs). Les lignes guides blanches aident à contrôler la perspective. Cliquez. Le point peut aussi se trouver au-dessus de l'image.
4. Saisissez la distance mesurée entre A et B.

« Replacer les points » recommence depuis le début.

## Avec une voiture que je reconnais

Utilisez une voiture de longueur connue comme règle. Il faut avoir fait l'[analyse des véhicules](Analyse-des-vehicules-FR) au préalable.

1. Le programme propose une voiture passée sur la **voie la plus proche**. Cherchez sa marque et son modèle et cliquez sur « C'est celle-ci ». Si vous ne trouvez pas le modèle mais connaissez la longueur, saisissez-la en mètres et cliquez sur « Utiliser cette longueur ». Si vous ne la reconnaissez pas, « Je ne sais pas » passe à la voiture suivante.
2. Les lignes A et B sont posées devant et derrière la voiture, avec le pivot sur ses deux coins inférieurs.
3. Avec plusieurs voies, le programme propose ensuite une voiture de la **voie la plus éloignée**. Elle n'ajoute pas d'autres lignes : à partir de sa taille, il calcule de combien incliner A et B vers le point de fuite, pour que la distance entre les lignes soit la même sur toutes les voies. Vous pouvez aussi cliquer sur « Passer : ça va comme ça ».

Après chaque confirmation apparaît un cadre « Voiture voie 1 » (ou de la voie éloignée) avec la longueur utilisée et le bouton « Modifier ».

La liste des modèles est le fichier `veicoli_riferimento.csv` à côté de `SpeedVision.exe` : vous pouvez l'ouvrir avec Excel et ajouter les voitures manquantes (marque, modèle, génération, années, longueur et empattement en millimètres, type).

L'incertitude de l'échelle, environ ±2–5 %, dépend de la précision du cadre du véhicule et des finitions (pare-chocs, attelages). Cela fonctionne bien avec la caméra perpendiculaire à la route.

## Distance relevée sur la carte

Si vous ne pouvez pas mesurer sur place mais que le lieu est reconnaissable vu d'en haut, cliquez sur « Relever sur la carte » dans le cadre « Distance entre les lignes ». Cela fonctionne avec les deux premières méthodes, une fois les lignes A et B tracées.

1. La carte s'ouvre sur la position GPS enregistrée dans la vidéo ; sinon, cherchez la rue ou le lieu.
2. Agrandissez jusqu'à voir les détails de la route. Avec « Satellite », vous voyez les marquages, les plaques d'égout et les bordures.
3. Cliquez là où la ligne A rencontre le bord de la route, puis là où la ligne B rencontre **le même** bord. Vous pouvez faire glisser les points pour les corriger.
4. Cliquez sur « Utiliser cette distance » : la distance apparaît dans la case, où vous pouvez encore la corriger.

La fenêtre indique la précision des clics au niveau d'agrandissement actuel : agrandissez davantage pour une mesure plus précise. Si vous déplacez les lignes après la mesure, le programme vous demande de remesurer. La carte et la recherche utilisent internet (OpenStreetMap, images Esri) ; la vidéo reste sur le PC. Microsoft Edge WebView2 est nécessaire.

## Enregistrer et réutiliser un étalonnage

« Enregistrer » crée un fichier `.tsacal.json` avec les lignes et la distance. Avec « Charger… », vous le réutilisez pour d'autres vidéos filmées depuis la même position. Si la nouvelle vidéo a des proportions différentes, le programme prévient que les lignes risquent de ne pas correspondre.

Cliquez sur « Continuer » pour calculer les vitesses.

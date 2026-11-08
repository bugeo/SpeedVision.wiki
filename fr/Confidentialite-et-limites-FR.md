🌐 [Italiano](Privacy-e-limiti) · [English](Privacy-and-limits-EN) · [Deutsch](Datenschutz-und-Grenzen-DE) · [Español](Privacidad-y-limites-ES) · **Français**

# Confidentialité et limites

## Vos données restent sur votre PC

L'ouverture de la vidéo, la stabilisation, la reconnaissance des véhicules, les calculs et les exports se font tous sur votre ordinateur. SpeedVision n'utilise internet que pour :

- télécharger une fois le modèle YOLOX depuis GitHub ;
- l'étalonnage avec la carte, qui charge les cartes et les photos satellite (OpenStreetMap, Esri) et la recherche de lieux. Dans ce cas, ce que vous cherchez et la zone que vous regardez sont envoyés, jamais la vidéo.

## Plaques et personnes

Les vidéos de circulation contiennent des données personnelles : plaques d'immatriculation, visages, passagers. En Europe, elles sont protégées par le RGPD.

- Conservez et partagez les images en clair avec prudence.
- Le dossier `images` et `rapport.pdf` sont en clair. Le dossier `images_anonymisees` et `rapport_anonymise.pdf` montrent les mêmes images avec tout le cadre de chaque véhicule suivi pixellisé : la forme du véhicule reste reconnaissable, les plaques et les visages non. Pour les mesures manuelles, une zone de la taille d'une voiture est masquée autour du point indiqué.
- Les véhicules non suivis (par exemple garés), les piétons et les plaques en dehors de ces zones restent visibles : **vérifiez les images avant de les partager**.

Renseignez-vous aussi sur les règles pour filmer la voie publique dans votre pays.

## Les mesures ne sont pas homologuées

SpeedVision est un outil pour connaître la circulation, par exemple pour documenter un problème de vitesse dans votre rue et en parler avec la mairie. **Ce n'est pas un radar** : ses mesures n'ont aucune valeur légale et ne peuvent pas servir à des amendes ou des sanctions.

La précision dépend surtout :

- de la distance entre les lignes, c'est-à-dire de la méthode d'[étalonnage](Etalonnage-FR) ;
- de la position de la caméra (voir [Conseils de tournage](Conseils-de-tournage-FR)) ;
- de la précision des cadres ou des clics sur chaque véhicule.

Chaque vitesse est accompagnée de son incertitude : voir [Calcul de la vitesse](Calcul-de-la-vitesse-FR).

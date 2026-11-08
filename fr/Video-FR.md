🌐 [Italiano](Video) · [English](Video-EN) · [Deutsch](Video-DE) · [Español](Video-ES) · **Français**

# Vidéo

La première étape : ouvrez la vidéo à analyser et vérifiez qu'elle est lue correctement.

## Ouvrir la vidéo

Faites glisser le fichier sur le cadre de droite, ou cliquez sur « Ouvrir une vidéo » ou « Choisir un fichier… ». SpeedVision lit tous les formats que FFmpeg sait lire : MP4, MOV, MKV, AVI…, y compris le HEVC des iPhone et les vidéos à fréquence d'images variable.

Au-dessus de la vidéo s'affichent la résolution, les images par seconde, la durée, la taille et le codec.

Vous n'avez pas de vidéo ? « Télécharger des vidéos d'exemple », à côté de « Ouvrir une vidéo », ouvre dans le navigateur le [dossier des vidéos de test](https://github.com/bugeo/SpeedVision/tree/main/samples) : téléchargez-en une et ouvrez-la.

### Fréquence d'images variable

Beaucoup de téléphones enregistrent avec une fréquence d'images qui change pendant le tournage. Ce n'est pas un problème : SpeedVision lit dans le fichier le temps réel de chaque image, au lieu de le calculer à partir du numéro d'image.

## Se déplacer dans la vidéo

| Action | Touche |
|---|---|
| Image précédente / suivante | ← / → |
| Reculer / avancer de 10 images | Maj+← / Maj+→ |
| Lecture / pause | Espace |
| Début / fin de la vidéo | Début / Fin |
| Agrandir | molette de la souris |
| Déplacer la vue agrandie | glisser avec le bouton droit |

## Stabilisation

Si le trépied vibre (vent, poids lourds), l'image se déplace et les lignes ne restent plus sur les repères au sol. La stabilisation aligne chaque image sur la première, sans modifier les temps des images.

- « Oui, stabiliser » crée une copie stabilisée de la vidéo avec FFmpeg (filtre vidstab). Cela fonctionne avec le FFmpeg inclus dans le zip.
- « Utiliser l'original » revient à la vidéo non stabilisée.
- « Enregistrer une copie… » enregistre la vidéo stabilisée dans le dossier de votre choix.
- « Libérer » supprime les vidéos stabilisées enregistrées, sauf celle en cours d'utilisation.

Une copie déjà stabilisée de la même vidéo est réutilisée immédiatement. Sur les bords, la partie du cadrage perdue par la correction est remplie en répétant les pixels du bord.

## Début de l'enregistrement

Il sert à afficher les heures réelles (par exemple 08:30:12) dans le CSV, le PDF et les images. SpeedVision essaie de le lire dans les métadonnées de la vidéo :

- les vidéos des téléphones le contiennent en général ; certaines enregistrent l'heure de **fin** de l'enregistrement, vérifiez-la donc ;
- s'il manque, saisissez-le à la main : la case a déjà la forme `__/__/____ __:__:__`, il suffit de taper les chiffres du jour, du mois, de l'année, des heures, des minutes et des secondes, et le curseur saute tout seul les barres obliques et les deux-points.

Cliquez sur « Confirmer la date », ou sur « Continuer sans date » (les heures seront alors comptées depuis le début de la vidéo) : le programme passe aussitôt à l'étape [Route](Route-FR).

Pour changer la date plus tard, revenez à l'étape Vidéo : corrigez les chiffres et cliquez de nouveau sur « Confirmer la date » (ou « Continuer sans date » pour la supprimer). Le cadre redevient vert tant que la modification n'est pas enregistrée.

🌐 [Italiano](Domande-frequenti) · [English](FAQ-EN) · [Deutsch](Haeufige-Fragen-DE) · [Español](Preguntas-frecuentes-ES) · **Français**

# Questions fréquentes

## Au démarrage s'affiche « You must install .NET Desktop Runtime »

Cela n'arrive pas avec la version téléchargée depuis [Releases](https://github.com/bugeo/SpeedVision/releases), car elle contient déjà .NET. Si vous avez compilé le programme vous-même, la compilation s'est généralement interrompue en cours de route parce que SpeedVision était ouvert : fermez toutes les fenêtres de SpeedVision (vérifiez aussi le Gestionnaire des tâches) et recompilez.

## « FFmpeg est nécessaire pour lire les vidéos »

Le programme ne trouve pas le dossier `ffmpeg` à côté de `SpeedVision.exe` : en général parce qu'il a été lancé depuis l'intérieur du zip sans l'extraire, ou parce que seul l'exécutable a été copié. Extrayez le zip complet avec « Extraire tout » et lancez `SpeedVision.exe` depuis le dossier extrait. Voir [Installation](Installation-FR#si-le-programme-indique-que-ffmpeg-est-nécessaire).

## La stabilisation n'est pas disponible

Le programme utilise un autre FFmpeg, installé sur le PC, qui ne contient pas le filtre vidstab ou l'encodeur H.264. Cela n'arrive pas avec la version du zip. Si vous utilisez votre propre FFmpeg, installez la version complète avec `winget install --id Gyan.FFmpeg -e`.

## Le message de l'analyse indique « CPU (la carte graphique donnait des résultats non valides) »

Sur certains PC, la carte graphique renvoie des résultats faux sans signaler d'erreur. SpeedVision le vérifie avant chaque analyse et, dans ce cas, utilise le processeur : les résultats sont corrects, seulement plus lents.

## L'analyse est lente

- Activez « Sauter les portions sans mouvement ».
- Utilisez le modèle Équilibré (YOLOX-Tiny) ou Rapide (YOLOX-Nano).
- Avec « Test de vitesse », vous voyez combien de temps il faudra avant de lancer l'analyse complète.

Voir [Analyse des véhicules](Analyse-des-vehicules-FR).

## Les vitesses sont masquées (« – »)

Vous étalonnez avec une voiture et l'étalonnage n'est pas encore terminé : la distance entre les lignes n'est que provisoire. Reconnaissez une voiture à l'étape [Étalonnage](Etalonnage-FR#avec-une-voiture-que-je-reconnais).

## « Aucun véhicule ne franchit les lignes A et B »

L'analyse ou l'étalonnage manquent, ou les véhicules suivis ne franchissent pas les deux lignes. Vérifiez que les lignes se trouvent dans le tronçon où les véhicules sont entièrement visibles.

## La carte ne s'ouvre pas

L'étalonnage avec la carte nécessite Microsoft Edge WebView2 (déjà présent dans Windows 11) et une connexion internet. Si le programme signale que les fichiers de la carte manquent, réinstallez-le.

## Mon modèle de voiture n'est pas dans la liste

Saisissez la longueur de la voiture en mètres et cliquez sur « Utiliser cette longueur ». Vous pouvez aussi l'ajouter au fichier `veicoli_riferimento.csv` à côté de `SpeedVision.exe`, et la proposer à tous avec un [ticket](https://github.com/bugeo/SpeedVision/issues).

## Est-ce que ça fonctionne sur Mac ou Linux ?

Non, SpeedVision est un programme pour Windows.

## Où trouver le journal des erreurs ?

Cliquez sur « Paramètres » en haut à droite puis sur « Ouvrir le journal », ou ouvrez :

```
%LocalAppData%\TrafficSpeedAnalyzer\logs\app.log
```

Joignez-le quand vous ouvrez un [ticket](https://github.com/bugeo/SpeedVision/issues).

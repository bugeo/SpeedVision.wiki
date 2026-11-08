🌐 [Italiano](Installazione) · [English](Installation-EN) · [Deutsch](Installation-DE) · [Español](Instalacion-ES) · **Français**

# Installation

## Ce qu'il faut

- Windows 10 ou 11, 64 bits.
- Rien d'autre à installer : le zip contient le programme avec .NET et FFmpeg, qui sert à lire les vidéos.
- Seulement pour l'étalonnage avec la carte, il faut **Microsoft Edge WebView2**, déjà présent dans Windows 11 et dans les Windows 10 à jour.

Une carte graphique n'est pas nécessaire : s'il y en a une, le programme essaie de l'utiliser pour l'analyse automatique, sinon il utilise le processeur.

## Installer SpeedVision

1. Ouvrez la page [Releases](https://github.com/bugeo/SpeedVision/releases) et téléchargez le zip de la dernière version (`SpeedVision-vX.Y.Z-win-x64.zip`, environ 150 Mo).
2. Clic droit sur le zip, **« Extraire tout »**, puis choisissez un dossier, par exemple `Documents\SpeedVision`. Ne lancez pas le programme depuis l'intérieur du zip sans l'extraire : il ne trouverait pas FFmpeg.
3. Lancez `SpeedVision.exe` depuis le dossier extrait.

Si Windows affiche « Windows a protégé votre ordinateur », cliquez sur « Informations complémentaires » puis sur « Exécuter quand même » : cela arrive avec les programmes téléchargés sur internet qui ne sont pas encore signés numériquement.

Dans le dossier extrait, à côté de `SpeedVision.exe`, vous trouverez :

- `ffmpeg\` : FFmpeg (`ffmpeg.exe` et `ffprobe.exe`), avec sa licence et sa provenance ;
- `Map\` : la page de la carte pour l'étalonnage ;
- `veicoli_riferimento.csv` : la liste des voitures pour l'étalonnage avec un véhicule connu.

Pour mettre à jour SpeedVision, extrayez la nouvelle version à la place de l'ancienne : les réglages et les modèles téléchargés sont conservés.

## Si le programme indique que FFmpeg est nécessaire

Cela n'arrive que si le dossier `ffmpeg` manque à côté de `SpeedVision.exe`, par exemple si vous n'avez copié que l'exécutable. Extrayez de nouveau le zip complet. Vous pouvez aussi installer FFmpeg depuis PowerShell avec `winget install --id Gyan.FFmpeg -e`, ou indiquer son emplacement avec « Indiquer où se trouve ffmpeg.exe… ».

## Le modèle de reconnaissance des véhicules

La première fois que vous utilisez l'[analyse automatique](Analyse-des-vehicules-FR), le programme télécharge le modèle YOLOX choisi, une seule fois, depuis GitHub. Le fichier est vérifié (SHA-256) et enregistré dans :

```
%LocalAppData%\TrafficSpeedAnalyzer\models
```

Sur un PC sans internet, vous pouvez y copier le modèle à la main.

## Langue

L'interface est en italien, anglais, français, allemand et espagnol. Au démarrage, elle suit la langue de Windows ; vous pouvez la changer dans « Paramètres », en haut à droite. Les exports (noms de fichiers, CSV, PDF) sont eux aussi dans la langue choisie.

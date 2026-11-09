🌐 [Italiano](Sviluppo) · [English](Development-EN) · [Deutsch](Entwicklung-DE) · [Español](Desarrollo-ES) · **Français**

# Développement

SpeedVision est écrit en C# avec WPF sur .NET 10. C'est un logiciel libre sous licence [MIT](https://github.com/bugeo/SpeedVision/blob/main/LICENSE) : signalements et propositions sont les bienvenus dans les [Issues](https://github.com/bugeo/SpeedVision/issues), les modifications dans les pull requests.

## Compiler et tester

Il faut le [SDK .NET 10](https://dotnet.microsoft.com/download) et, pour les tests vidéo, FFmpeg.

```
git clone https://github.com/bugeo/SpeedVision.git
cd SpeedVision
dotnet build SpeedVision.sln -c Release
dotnet test SpeedVision.sln -c Release
dotnet run --project src/TrafficSpeedAnalyzer.App -c Release
```

La nouvelle interface multiplateforme (Avalonia), encore en développement, se lance avec `dotnet run --project src/TrafficSpeedAnalyzer.Desktop -c Release` ; ses tests enregistrent une capture de chaque étape dans le dossier `screenshots` à côté des tests.

Sous Windows, `scripts\ci.cmd` compile et exécute les tests en écrivant tout dans `ci-log.txt`. Fermez SpeedVision avant de compiler : les fichiers en cours d'utilisation bloquent la compilation.

- Les tests vidéo génèrent de petites vidéos avec FFmpeg et vérifient que chaque image lue est exactement celle demandée ; sans FFmpeg, ils sont ignorés.
- Les tests de détection téléchargent le modèle YOLOX-S la première fois.

## Structure

```
src/
  TrafficSpeedAnalyzer.Core       calculs : géométrie, étalonnage, franchissements, vitesses,
                                  export CSV et PDF, traductions
  TrafficSpeedAnalyzer.Video      FFmpeg/FFprobe : métadonnées, index des images, lecture exacte,
                                  stabilisation
  TrafficSpeedAnalyzer.Detection  YOLOX avec ONNX Runtime (DirectML sous Windows, CoreML sur Mac), gestion des modèles, chaîne d'analyse
  TrafficSpeedAnalyzer.Presentation  view models (MVVM avec CommunityToolkit.Mvvm), exports, images
                                  avec SkiaSharp : sans WPF, commun à Windows, Mac et Linux
  TrafficSpeedAnalyzer.App        interface WPF (WPF-UI) pour Windows
  TrafficSpeedAnalyzer.Desktop    interface multiplateforme (Avalonia) pour Windows, Mac et Linux : en développement
tests/
  TrafficSpeedAnalyzer.Core.Tests       trajectoires synthétiques à vitesse connue, suivi, PDF, traductions
  TrafficSpeedAnalyzer.Video.Tests      analyse et vidéos générées au contenu connu
  TrafficSpeedAnalyzer.Detection.Tests  modèle réel sur des vidéos à vitesse connue
  TrafficSpeedAnalyzer.Presentation.Tests  view models sans interface : mesure manuelle, questions, images exportées
  TrafficSpeedAnalyzer.Desktop.Tests  vraie fenêtre sans écran : guide pas à pas, lignes tracées à la souris, vitesses attendues, captures
docs/                                   site du projet (GitHub Pages)
```

`Core` ne dépend pas de WPF : les calculs se testent sans interface.

## Compilation automatique et versions

Le workflow `.github/workflows/build.yml` compile et exécute les tests sous Windows à chaque push et à chaque pull request. Il teste aussi sur un Mac à puce Apple (`macos-15`) : il compile FFmpeg avec `scripts/build-ffmpeg-macos.sh` (x264 et vidstab, sources fixées à des commits précis) et exécute les tests de calcul, vidéo, détection et view models. La détection utilise CoreML, accepté seulement s'il trouve les mêmes véhicules que le CPU.

Pour publier une version, créez une étiquette `vX.Y.Z` (par exemple depuis Releases → Draft a new release) : le workflow exécute `scripts/package-release.ps1`, qui prépare le zip autonome pour Windows (exécutable avec .NET inclus et FFmpeg dans le dossier `ffmpeg`, téléchargé depuis une version fixe et vérifié par SHA-256) et le joint à la version. Pour créer le même zip en local, utilisez `scripts\package-release.ps1` (`scripts\publish.ps1`, lui, inclut le FFmpeg installé sur le PC) ; pour changer la version de FFmpeg, modifiez la version et le SHA-256 en tête de `package-release.ps1`.

## Traductions

L'interface est en italien, anglais, français, allemand et espagnol.

- Dans le code, les textes sont en italien : `Loc.T("texte")` pour un texte fixe, `Loc.S($"texte {valeur}")` pour un texte avec des valeurs. En XAML : `{loc:Tr 'texte'}`.
- Les traductions se trouvent dans `src/TrafficSpeedAnalyzer.Core/Localization/strings_xx.json`, avec la phrase italienne comme clé :

```json
"Velocità (km/h)": "Vitesse (km/h)",
"Veicolo {0}": "Véhicule {0}"
```

- Les espaces réservés comme `{0}` et `{1:0.0}` doivent rester identiques dans la traduction.
- Un texte sans traduction s'affiche en italien.

Pour ajouter une langue : créez `strings_xx.json` et ajoutez la langue à la liste `Loc.Languages` dans `Loc.cs`, avec son nom et la culture pour les nombres et les dates.

Le wiki est lui aussi multilingue : les pages en italien sont dans le dossier `wiki`, les traductions dans `wiki/en`, `wiki/de`, `wiki/es` et `wiki/fr`.

## Liste des voitures de référence

`src/TrafficSpeedAnalyzer.Core/Calibration/veicoli_riferimento.csv` contient les voitures pour l'étalonnage avec un véhicule connu : marque, modèle, génération, années, longueur et empattement en millimètres, type. Le fichier est séparé par `;` et lu au démarrage ; les lignes non valides sont ignorées et notées dans le journal. Les ajouts et corrections, avec la source des mesures, sont très utiles.

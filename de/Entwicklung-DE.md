🌐 [Italiano](Sviluppo) · [English](Development-EN) · **Deutsch** · [Español](Desarrollo-ES) · [Français](Developpement-FR)

# Entwicklung

SpeedVision ist in C# mit WPF auf .NET 10 geschrieben. Es ist freie Software unter der [MIT](https://github.com/bugeo/SpeedVision/blob/main/LICENSE)-Lizenz: Meldungen und Vorschläge sind in den [Issues](https://github.com/bugeo/SpeedVision/issues) willkommen, Änderungen als Pull Requests.

## Kompilieren und testen

Du brauchst das [.NET 10 SDK](https://dotnet.microsoft.com/download) und für die Videotests FFmpeg.

```
git clone https://github.com/bugeo/SpeedVision.git
cd SpeedVision
dotnet build SpeedVision.sln -c Release
dotnet test SpeedVision.sln -c Release
dotnet run --project src/TrafficSpeedAnalyzer.App -c Release
```

Die neue plattformübergreifende Oberfläche (Avalonia), noch in Entwicklung, startet mit `dotnet run --project src/TrafficSpeedAnalyzer.Desktop -c Release`; ihre Tests speichern von jedem Schritt einen Screenshot im Ordner `screenshots` neben den Tests.

Unter Windows kompiliert `scripts\ci.cmd` und führt die Tests aus; alles wird in `ci-log.txt` geschrieben. Schließe SpeedVision vor dem Kompilieren: Dateien in Verwendung blockieren die Kompilierung.

- Die Videotests erzeugen mit FFmpeg kleine Clips und prüfen, dass jedes gelesene Bild genau das angeforderte ist; ohne FFmpeg werden sie übersprungen.
- Die Erkennungstests laden beim ersten Mal das Modell YOLOX-S herunter.

## Aufbau

```
src/
  TrafficSpeedAnalyzer.Core       Berechnungen: Geometrie, Kalibrierung, Überquerungen, Geschwindigkeiten,
                                  CSV- und PDF-Export, Übersetzungen
  TrafficSpeedAnalyzer.Video      FFmpeg/FFprobe: Metadaten, Bildindex, exaktes Lesen,
                                  Stabilisierung
  TrafficSpeedAnalyzer.Detection  YOLOX mit ONNX Runtime (DirectML unter Windows, CoreML auf dem Mac), Modellverwaltung, Analyse-Pipeline
  TrafficSpeedAnalyzer.Presentation  View-Models (MVVM mit CommunityToolkit.Mvvm), Exporte, Bilder
                                  mit SkiaSharp: ohne WPF, gemeinsam für Windows, Mac und Linux
  TrafficSpeedAnalyzer.App        WPF-Oberfläche (WPF-UI) für Windows
  TrafficSpeedAnalyzer.Desktop    plattformübergreifende Oberfläche (Avalonia) für Windows, Mac und Linux: in Entwicklung
tests/
  TrafficSpeedAnalyzer.Core.Tests       synthetische Bahnen mit bekannter Geschwindigkeit, Tracker, PDF, Übersetzungen
  TrafficSpeedAnalyzer.Video.Tests      Parsing und erzeugte Videos mit bekanntem Inhalt
  TrafficSpeedAnalyzer.Detection.Tests  echtes Modell auf Videos mit bekannter Geschwindigkeit
  TrafficSpeedAnalyzer.Presentation.Tests  View-Models ohne Oberfläche: manuelle Messung, Rückfragen, exportierte Bilder
  TrafficSpeedAnalyzer.Desktop.Tests  echtes Fenster ohne Bildschirm: Schritt-für-Schritt-Führung, mit der Maus gezeichnete Linien, erwartete Geschwindigkeiten, Screenshots
docs/                                   Website des Projekts (GitHub Pages)
```

`Core` hängt nicht von WPF ab: Die Berechnungen lassen sich ohne Oberfläche testen.

## Automatische Kompilierung und Versionen

Der Workflow `.github/workflows/build.yml` kompiliert und testet bei jedem Push und jedem Pull Request unter Windows. Er testet auch auf einem Mac mit Apple-Chip (`macos-15`): FFmpeg wird mit `scripts/build-ffmpeg-macos.sh` kompiliert (x264 und vidstab, Quellen auf feste Commits gesetzt), dann laufen die Tests für Berechnung, Video, Erkennung und View-Models. Die Erkennung nutzt CoreML, aber nur, wenn es dieselben Fahrzeuge findet wie die CPU.

Um eine Version zu veröffentlichen, erstelle ein Tag `vX.Y.Z` (zum Beispiel über Releases → Draft a new release): Der Workflow führt `scripts/package-release.ps1` aus, das das eigenständige Zip für Windows erstellt (ausführbare Datei mit .NET und FFmpeg im Ordner `ffmpeg`, aus einer festen Version heruntergeladen und mit SHA-256 geprüft) und an die Release anhängt. Um dasselbe Zip lokal zu erstellen, verwende `scripts\package-release.ps1` (`scripts\publish.ps1` enthält dagegen das auf dem PC installierte FFmpeg); um die FFmpeg-Version zu ändern, passe Version und SHA-256 am Anfang von `package-release.ps1` an.

## Übersetzungen

Die Oberfläche gibt es auf Italienisch, Englisch, Französisch, Deutsch und Spanisch.

- Im Code stehen die Texte auf Italienisch: `Loc.T("Text")` für einen festen Text, `Loc.S($"Text {Wert}")` für einen Text mit Werten. Im XAML: `{loc:Tr 'Text'}`.
- Die Übersetzungen liegen in `src/TrafficSpeedAnalyzer.Core/Localization/strings_xx.json`, mit dem italienischen Satz als Schlüssel:

```json
"Velocità (km/h)": "Geschwindigkeit (km/h)",
"Veicolo {0}": "Fahrzeug {0}"
```

- Platzhalter wie `{0}` und `{1:0.0}` müssen in der Übersetzung gleich bleiben.
- Ein Text ohne Übersetzung erscheint auf Italienisch.

Um eine Sprache hinzuzufügen: Erstelle `strings_xx.json` und ergänze die Sprache in der Liste `Loc.Languages` in `Loc.cs`, mit dem Namen und der Kultur für Zahlen und Datumsangaben.

Auch das Wiki ist mehrsprachig: Die italienischen Seiten liegen im Ordner `wiki`, die Übersetzungen in `wiki/en`, `wiki/de`, `wiki/es` und `wiki/fr`.

## Liste der Referenzautos

`src/TrafficSpeedAnalyzer.Core/Calibration/veicoli_riferimento.csv` enthält die Autos für die Kalibrierung mit einem bekannten Fahrzeug: Marke, Modell, Generation, Baujahre, Länge und Radstand in Millimetern, Typ. Die Datei ist mit `;` getrennt und wird beim Start gelesen; ungültige Zeilen werden ignoriert und im Protokoll vermerkt. Ergänzungen und Korrekturen mit Quelle der Maße sind sehr willkommen.

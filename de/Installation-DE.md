🌐 [Italiano](Installazione) · [English](Installation-EN) · **Deutsch** · [Español](Instalacion-ES) · [Français](Installation-FR)

# Installation

## Was du brauchst

- Windows 10 oder 11, 64 Bit.
- Sonst nichts zu installieren: Das Zip enthält das Programm mit .NET und FFmpeg, das zum Lesen der Videos dient.
- Nur für die Kalibrierung mit der Karte brauchst du **Microsoft Edge WebView2**, das in Windows 11 und in aktuellen Windows-10-Versionen bereits enthalten ist.

Eine Grafikkarte ist nicht nötig: Wenn eine vorhanden ist, versucht das Programm, sie für die automatische Analyse zu nutzen, sonst verwendet es den Prozessor.

## SpeedVision installieren

1. Öffne die Seite [Releases](https://github.com/bugeo/SpeedVision/releases) und lade das Zip der neuesten Version herunter (`SpeedVision-vX.Y.Z-win-x64.zip`, etwa 150 MB).
2. Rechtsklick auf das Zip, **«Alle extrahieren»**, und wähle einen Ordner, zum Beispiel `Dokumente\SpeedVision`. Starte das Programm nicht aus dem Zip heraus, ohne es zu entpacken: Es würde FFmpeg nicht finden.
3. Starte `SpeedVision.exe` aus dem entpackten Ordner.

Zeigt Windows «Der Computer wurde durch Windows geschützt», klicke auf «Weitere Informationen» und dann auf «Trotzdem ausführen»: Das passiert bei aus dem Internet heruntergeladenen Programmen, die noch nicht digital signiert sind.

Im entpackten Ordner liegen neben `SpeedVision.exe`:

- `ffmpeg\`: FFmpeg (`ffmpeg.exe` und `ffprobe.exe`), mit Lizenz und Herkunft;
- `Map\`: die Kartenseite für die Kalibrierung;
- `veicoli_riferimento.csv`: die Liste der Autos für die Kalibrierung mit einem bekannten Fahrzeug.

Zum Aktualisieren entpackst du die neue Version über die alte: Einstellungen und heruntergeladene Modelle bleiben erhalten.

## Wenn das Programm «FFmpeg wird benötigt» meldet

Das passiert nur, wenn der Ordner `ffmpeg` neben `SpeedVision.exe` fehlt, zum Beispiel wenn nur die ausführbare Datei kopiert wurde. Entpacke das vollständige Zip erneut. Alternativ kannst du FFmpeg in PowerShell mit `winget install --id Gyan.FFmpeg -e` installieren oder mit «Angeben, wo ffmpeg.exe liegt…» seinen Ort angeben.

## Das Modell für die Fahrzeugerkennung

Beim ersten Einsatz der [automatischen Analyse](Fahrzeuganalyse-DE) lädt das Programm das gewählte YOLOX-Modell herunter, ein einziges Mal, von GitHub. Die Datei wird geprüft (SHA-256) und gespeichert in:

```
%LocalAppData%\TrafficSpeedAnalyzer\models
```

Auf einem PC ohne Internet kannst du das Modell von Hand dorthin kopieren.

## Sprache

Die Oberfläche gibt es auf Italienisch, Englisch, Französisch, Deutsch und Spanisch. Beim Start folgt sie der Sprache von Windows; du kannst sie in den «Einstellungen» oben rechts ändern. Auch die Exporte (Dateinamen, CSV, PDF) sind in der gewählten Sprache.

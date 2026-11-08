🌐 [Italiano](Domande-frequenti) · [English](FAQ-EN) · **Deutsch** · [Español](Preguntas-frecuentes-ES) · [Français](Questions-frequentes-FR)

# Häufige Fragen

## Beim Start erscheint «You must install .NET Desktop Runtime»

Mit der Version von [Releases](https://github.com/bugeo/SpeedVision/releases) passiert das nicht, weil sie .NET bereits enthält. Hast du das Programm selbst kompiliert, wurde die Kompilierung meist abgebrochen, weil SpeedVision geöffnet war: Schließe alle Fenster von SpeedVision (prüfe auch den Task-Manager) und kompiliere neu.

## «Zum Lesen der Videos wird FFmpeg benötigt»

Das Programm findet den Ordner `ffmpeg` neben `SpeedVision.exe` nicht: meist weil es aus dem Zip heraus gestartet wurde, ohne zu entpacken, oder nur die ausführbare Datei kopiert wurde. Entpacke das vollständige Zip mit «Alle extrahieren» und starte `SpeedVision.exe` aus dem entpackten Ordner. Siehe [Installation](Installation-DE#wenn-das-programm-ffmpeg-wird-benötigt-meldet).

## Die Stabilisierung ist nicht verfügbar

Das Programm verwendet ein anderes, auf dem PC installiertes FFmpeg, das den Filter vidstab oder den H.264-Encoder nicht enthält. Mit der Version aus dem Zip passiert das nicht. Wenn du ein eigenes FFmpeg verwendest, installiere die vollständige Version mit `winget install --id Gyan.FFmpeg -e`.

## Die Meldung der Analyse sagt «CPU (die Grafikkarte lieferte ungültige Ergebnisse)»

Auf manchen PCs liefert die Grafikkarte falsche Ergebnisse, ohne einen Fehler zu melden. SpeedVision prüft das vor jeder Analyse und verwendet in diesem Fall den Prozessor: Die Ergebnisse sind korrekt, nur langsamer.

## Die Analyse ist langsam

- Aktiviere «Abschnitte ohne Bewegung überspringen».
- Verwende das Modell Ausgewogen (YOLOX-Tiny) oder Schnell (YOLOX-Nano).
- Mit «Geschwindigkeitstest» siehst du vor dem Start der vollständigen Analyse, wie lange sie dauern wird.

Siehe [Fahrzeuganalyse](Fahrzeuganalyse-DE).

## Die Geschwindigkeiten sind verborgen («–»)

Du kalibrierst mit einem Auto und die Kalibrierung ist noch nicht vollständig: Der Abstand zwischen den Linien ist nur vorläufig. Erkenne ein Auto im Schritt [Kalibrierung](Kalibrierung-DE#mit-einem-auto-das-ich-erkenne).

## «Kein Fahrzeug überquert die Linien A und B»

Analyse oder Kalibrierung fehlen, oder die verfolgten Fahrzeuge überqueren nicht beide Linien. Prüfe, ob die Linien in dem Abschnitt liegen, in dem die Fahrzeuge vollständig zu sehen sind.

## Die Karte öffnet sich nicht

Die Kalibrierung mit der Karte braucht Microsoft Edge WebView2 (in Windows 11 bereits enthalten) und eine Internetverbindung. Meldet das Programm, dass die Kartendateien fehlen, installiere es neu.

## Mein Automodell ist nicht in der Liste

Gib die Länge des Autos in Metern ein und drücke «Diese Länge verwenden». Du kannst es auch in die Datei `veicoli_riferimento.csv` neben `SpeedVision.exe` eintragen und es mit einem [Issue](https://github.com/bugeo/SpeedVision/issues) für alle vorschlagen.

## Läuft es auf Mac oder Linux?

Nein, SpeedVision ist ein Windows-Programm.

## Wo finde ich das Fehlerprotokoll?

Drücke oben rechts «Einstellungen» und dann «Protokoll öffnen» oder öffne:

```
%LocalAppData%\TrafficSpeedAnalyzer\logs\app.log
```

Hänge es an, wenn du ein [Issue](https://github.com/bugeo/SpeedVision/issues) eröffnest.

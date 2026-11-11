🌐 [Italiano](Analisi-veicoli) · [English](Vehicle-analysis-EN) · **Deutsch** · [Español](Analisis-de-vehiculos-ES) · [Français](Analyse-des-vehicules-FR)

# Fahrzeuganalyse

Drücke «Alles analysieren»: Das Programm findet die Fahrzeuge in jedem Bild und verfolgt sie durch das Video. Die Geschwindigkeiten werden noch nicht berechnet: Dafür braucht es die Linien A und B, die du in der [Kalibrierung](Kalibrierung-DE) setzt.

## So funktioniert es

- Die Erkennung nutzt die **YOLOX**-Modelle (Megvii) mit ONNX Runtime, auf deinem PC.
- Ein Tracker (ByteTrack) verbindet die Rahmen desselben Fahrzeugs von einem Bild zum nächsten.
- In jedem Rahmen sucht das Programm die Räder: Der Punkt, an dem das Vorderrad den Asphalt berührt, ist der genaueste Bezugspunkt für die Messung (siehe [So wird die Geschwindigkeit berechnet](Geschwindigkeitsberechnung-DE#der-bezugspunkt-am-fahrzeug)).
- Zu kurze Spuren, Spuren außerhalb der Straße und vom Bildrand abgeschnittene Rahmen werden verworfen.

## Modell

Modell, Beschleunigung und Optionen wählst du im Fenster «Einstellungen» oben rechts; während der Analyse lassen sie sich nicht ändern. Das voreingestellte Modell ist YOLOX-S.

| Modell | Wann verwenden |
|---|---|
| Präzise (YOLOX-S) | empfohlen |
| Ausgewogen (YOLOX-Tiny) | langsame PCs |
| Schnell (YOLOX-Nano) | sehr langsame PCs; mehr Fahrzeuge werden übersehen |

Beim ersten Mal drückst du «Modell herunterladen»: Es wird nur einmal von GitHub heruntergeladen. Videos werden nicht gesendet.

## Beschleunigung

Hat der PC eine kompatible Grafikkarte, versucht SpeedVision, sie zu nutzen (DirectML). Vorher prüft es an einem Testbild, ob sie dieselben Ergebnisse liefert wie der Prozessor: Auf manchen PCs liefert die Grafikkarte falsche Ergebnisse, ohne einen Fehler zu melden. Dann verwendet es den Prozessor und schreibt das in die Abschlussmeldung.

«Geschwindigkeitstest» misst, wie viele Millisekunden pro Bild auf diesem PC nötig sind, und schätzt die Dauer der vollständigen Analyse.

## Optionen

- **Abschnitte ohne Bewegung überspringen**: Das Modell läuft nicht, solange die Straße leer ist. Das macht die Analyse langer Videos viel schneller.
- **Mindestkonfidenz zum Verfolgen eines Fahrzeugs**: Höher bedeutet weniger falsche Fahrzeuge, aber einige übersehene. Der empfohlene Wert ist 0,50.

## Starten und abbrechen

- «Alles analysieren» analysiert das Video von Anfang an.
- «Ab dem aktuellen Bild» beginnt beim angezeigten Bild und läuft bis zum Ende.
- «Abbrechen» stoppt die Analyse; die bis dahin gefundenen Fahrzeuge bleiben erhalten.

Startest du die Analyse erneut, wenn schon automatische Ergebnisse vorliegen, fragt das Programm, was zu tun ist: «Ja» löscht die bisherigen automatischen Durchfahrten, «Nein» behält sie und fügt die neuen hinzu.

Am Ende meldet eine Nachricht die verfolgten Fahrzeuge, die benötigte Zeit, die Analysegeschwindigkeit in Bildern pro Sekunde und die verworfenen Spuren.

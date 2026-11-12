🌐 [Italiano](Novita) · [English](Whats-new-EN) · **Deutsch** · [Español](Novedades-ES) · [Français](Nouveautes-FR)

# Neuigkeiten

Die neuesten Verbesserungen, die neueste zuerst. Zu jeder gibt es einen Link auf die Seite, die sie erklärt.

## November 2026

### Schaltflächen oben in den Ergebnissen

Tempolimit, Statistik, Export und Video sind jetzt vier Schaltflächen in einer Reihe unten in den Ergebnissen; der Filter ist eine Schaltfläche über der Liste. Filter, Limit und Statistik öffnen sich in einem Fenster, sodass die Liste der Durchfahrten sichtbar bleibt; Export und Video erstellen fragen sofort, wo gespeichert werden soll. Siehe [Ergebnisse und Export](Ergebnisse-und-Export-DE).

### Aus den Fahrstreifen geschätzter Fluchtpunkt

Bei mindestens 2 Fahrstreifen zeigt in der Kalibrierung ein roter Punkt, wo der Fluchtpunkt der Segmente A und B liegen könnte, berechnet aus den Fahrbahnrändern und den Linien zwischen den Fahrstreifen (bei gleich breiten Fahrstreifen). Er ist nur eine Hilfe: Du entscheidest, ob du die Segmente darauf ausrichtest. Liegt er außerhalb des Bildes, zeigt ein roter Pfeil am Rand, in welcher Richtung er liegt.

### Video der Durchfahrten

In den Ergebnissen speichert «Video der Durchfahrten erstellen…» ein MP4-Video mit der Fahrt jedes korrekten Fahrzeugs: Das Video hält bei der Einfahrt an und die Stoppuhr erscheint, läuft weiter und hält bei der Ausfahrt mit der gemessenen Zeit und der Geschwindigkeit an. Es zeigt das SpeedVision-Logo, und die Fahrzeuge sind immer verpixelt. Hat das Originalvideo Ton, hört man die Fahrzeuge, während das Video läuft. Siehe [Ergebnisse und Export](Ergebnisse-und-Export-DE).

### Blinkende Punkte im Schritt Straße

Die Punkte, die du noch verschieben musst, blinken, damit du sofort siehst, was zu ziehen ist; bereits verschobene werden weiß mit grünem Rand. In der Fahrzeuganalyse stehen die beiden Start-Schaltflächen jetzt untereinander. Siehe [Straße](Strasse-DE).

### Drei Reiter in den Ergebnissen: korrekt, zu korrigieren, verworfen

In den Ergebnissen gibt es einen dritten Reiter, «Verworfen», mit den von der Analyse verfolgten Fahrzeugen ohne gültige Durchfahrt zwischen den Linien A und B: Bisher waren sie nicht zu sehen. Sie werden wie die zu korrigierenden behandelt. Kein Fahrzeug wird mehr gelöscht: «Löschen» verschiebt ein Fahrzeug von «Zu korrigieren» zu «Verworfen», und die Schaltfläche der korrekten Durchfahrten heißt jetzt «Zu korrigieren». Siehe [Ergebnisse und Export](Ergebnisse-und-Export-DE).

### Räder mit einem neuronalen Netz gefunden

Den Punkt, an dem das Vorderrad den Asphalt berührt, findet jetzt ein kleines neuronales Netz, im Programm enthalten und auf deinem Computer ausgeführt. Es wurde mit synthetischen Videos des 3D-Straßensimulators und mit von Hand markierten echten Autos trainiert. In einem synthetischen Testvideo, das das Netz beim Training nicht gesehen hat, sank der mittlere Geschwindigkeitsfehler von 1,8 % auf 0,3 %, und das Rad wird in fast allen Bildern gefunden statt in etwa der Hälfte. Die bisherige Methode bleibt verfügbar: unter «Einstellungen», «Messung mit dem Rad», «Wie die Räder gefunden werden». Siehe [Wie die Geschwindigkeit berechnet wird](Geschwindigkeitsberechnung-DE).

### Korrekte und ungültige Durchfahrten

In den Ergebnissen sind die Durchfahrten auf zwei Reiter verteilt. Unter «Korrekte Durchfahrten» stehen die, deren Vorderrad nahe den Linien A und B gleichmäßig verfolgt wurde, dort, wo sich die Geschwindigkeit entscheidet: Nur diese gehen in Statistik, Diagramm, Export und PDF ein. Die anderen stehen unter «Ungültig»: Man kann sie mit «Bearbeiten» direkt in der Liste korrigieren und mit «Zu gültigen Durchfahrten verschieben» zurückholen. Bei den korrekten Durchfahrten verschiebt die Schaltfläche «Ungültig» eine Durchfahrt zu den ungültigen, ohne sie zu löschen. Im Schritt «Fahrzeuganalyse» sind die Zähler (verfolgte Fahrzeuge, verworfene Spuren, übersprungene Standbilder) jetzt drei Felder mit Symbol. Siehe [Ergebnisse und Export](Ergebnisse-und-Export-DE).

### Einstellungen und Unterstützung des Projekts

Sprache und Protokoll sind jetzt im Fenster «Einstellungen», das du mit dem Zahnrad oben rechts öffnest. Beim Start öffnet die Schaltfläche «Die Entwicklung dieser Anwendung unterstützen» unter «Datei wählen…» die Seite, auf der du mir einen Kaffee spendieren kannst.

### Entfernung von der Karte im Entfernungsbereich

Die Karte ist keine eigene Methode mehr: Im Bereich «Entfernung zwischen den Linien» öffnet die Schaltfläche «Auf der Karte ermitteln» die Karte, und die gemessene Entfernung kommt ins Feld zurück. Das geht mit den zwei vor Ort gemessenen Referenzen und mit dem Fluchtpunkt. Es gibt drei Methoden, in dieser Reihenfolge: vor Ort, mit Fluchtpunkt, mit einem Auto. Siehe [Kalibrierung](Kalibrierung-DE#entfernung-auf-der-karte-ermitteln).

### Tempolimit in den Ergebnissen

In den Ergebnissen gibt es jetzt ein Tempolimit (anfangs 50 km/h): Die Diagrammbereiche über dem Limit sind rot, schnellere Durchfahrten haben einen roten Rand und die Kachel «Bußgelder» zählt die Fahrzeuge über dem Limit. Der Filter ist jetzt ein zugeklappter Bereich, der sich bei Bedarf öffnet. Siehe [Ergebnisse und Export](Ergebnisse-und-Export-DE).

### Messung am Vorderrad

Die Geschwindigkeit wird an dem Punkt berechnet, an dem das **Vorderrad den Asphalt berührt**, nicht mehr an der Ecke des Fahrzeugrahmens.

- Der Punkt liegt wie die Linien A und B auf der Fahrbahnebene, also gibt es keinen Parallaxenfehler. Die Ecke des Rahmens ist dagegen die Stoßstange, die über dem Boden liegt.
- Es ist immer derselbe Punkt des Fahrzeugs, während der Rand des Rahmens «wackelt», während das Fahrzeug vorbeifährt (erst sieht man die Front, dann die Seite). In einem echten Video lagen die beiden Methoden 6 % auseinander.
- Das Rad wird auch gefunden, wenn es bewegungsunscharf ist. Ist es bei einer Durchfahrt nicht zuverlässig, greift das Programm auf die Ecke des Rahmens zurück und zeigt das in den Ergebnissen an.

Details: [So wird die Geschwindigkeit berechnet](Geschwindigkeitsberechnung-DE#der-bezugspunkt-am-fahrzeug).

### Nichts zu installieren

Das Zip der [Releases](https://github.com/bugeo/SpeedVision/releases) enthält bereits .NET und FFmpeg: entpacken und `SpeedVision.exe` starten. Siehe [Installation](Installation-DE).

### Zwei PDF-Berichte und leichtere Verpixelung

- Bei jedem Export entstehen `bericht.pdf` mit unverpixelten Bildern und `bericht_anonymisiert.pdf` mit verpixelten Fahrzeugen: Dieser ist zum Weitergeben gedacht.
- Die Verpixelung verwendet kleinere Quadrate: Kennzeichen und Gesichter bleiben unlesbar, aber Form und Farbe des Fahrzeugs sind erkennbar.
- Der Name des Videos erscheint nicht mehr im Streifen mit dem Logo.

Siehe [Ergebnisse und Export](Ergebnisse-und-Export-DE) und [Datenschutz und Grenzen](Datenschutz-und-Grenzen-DE).

### Einfachere Führung

- **Datum und Uhrzeit des Aufnahmebeginns** in einem geführten Feld `__/__/____ __:__:__`: Du tippst nur die Ziffern. Siehe [Video](Video-DE#aufnahmebeginn).
- **Das Programm geht selbst zum nächsten Schritt**, wenn du das Datum bestätigst (oder ohne Datum fortfährst) und wenn die Linien zwischen den Spuren passen: kein «Weiter» mehr in diesen Schritten.
- **Schritt Straße in der richtigen Reihenfolge**: erst die Fahrbahnränder, dann die Anzahl der Spuren, dann die Linien zwischen den Spuren. Siehe [Straße](Strasse-DE).
- **Beispielvideos**: Die Schaltfläche «Beispielvideos herunterladen» neben «Video öffnen» öffnet den Ordner mit den Testvideos.
- Die manuelle Messung öffnest du aus den Ergebnissen mit «Bearbeiten»; sie ist kein Schritt der oberen Leiste mehr.
- Neues Programmsymbol; das Logo oben öffnet die Website.

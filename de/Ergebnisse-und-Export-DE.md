🌐 [Italiano](Risultati-ed-esportazione) · [English](Results-and-export-EN) · **Deutsch** · [Español](Resultados-y-exportacion-ES) · [Français](Resultats-et-export-FR)

# Ergebnisse und Export

## Die Ergebnisseite

Unten im Bereich gibt es vier Schaltflächen in einer Reihe: **Limit** (zeigt das aktuelle Limit, zum Beispiel «Limit: 50 km/h») und **Statistik** öffnen sich in einem Fenster; **Export** und **Video erstellen** fragen sofort, wo gespeichert werden soll. Die Schaltfläche **Filter** steht über der Liste der Durchfahrten, öffnet sich ebenfalls in einem Fenster und ist hervorgehoben, wenn der Filter aktiv ist.

Von oben nach unten findest du:

1. **Filter**, anfangs zugeklappt: Er öffnet sich mit einem Klick. Er filtert nach Geschwindigkeit («Geschwindigkeit über»), Fahrzeugtyp (Autos, Motorräder, Busse, Lkw, manuelle Messungen), Fahrtrichtung, Spur und Messpunkt («Vorderrad» oder «Ecke des Rahmens», nur bei automatischen Messungen). Wenn er etwas ausblendet, wird der Titel zu «Filter (aktiv)». Statistik, Diagramm und Export umfassen nur die angezeigten Durchfahrten.
2. **Tempolimit**, 50 km/h, wenn du es nicht änderst (das Programm merkt sich den letzten Wert).
3. **Durchschnitt, Minimum und Maximum** der angezeigten Durchfahrten und **Bußgelder**: wie viele Fahrzeuge das Limit überschritten haben. Die Zahl ist rot, wenn es mindestens eines gibt.
4. **Diagramm** mit der Anzahl der Durchfahrten in Bereichen von 5 km/h, von 0 bis 100 km/h; die Bereiche über dem Limit sind **rot**. Eine Spalte «100+» erscheint nur bei Bedarf.
5. Die Schaltfläche für den **Export**.
6. Die **Liste** aller Durchfahrten; die über dem Limit haben einen **roten Rand**, die am Vorderrad gemessenen ein **Radsymbol** neben der Nummer. Die Pfeile über der Liste sortieren sie von der ersten zur letzten Durchfahrt (Standard), von der letzten zur ersten oder nach Geschwindigkeit, aufsteigend oder absteigend.

«Bußgelder» zählt die Fahrzeuge über dem Limit, aber die Messungen von SpeedVision sind nicht geeicht und dürfen nicht für Strafen verwendet werden (siehe [Datenschutz und Grenzen](Datenschutz-und-Grenzen-DE)).

Wählst du eine Durchfahrt aus, erscheinen ihre Schaltflächen:

- «Einfahrt» und «Ausfahrt» zeigen die Bilder, in denen die Linien überquert werden (bei einem verworfenen Fahrzeug ohne Durchfahrt das erste und letzte Bild, in dem es verfolgt wird);
- «Bearbeiten» korrigiert die Punkte direkt in der Liste, mit «Bearbeitung abbrechen» und «Bearbeitung speichern»: Gespeichert bleibt das Fahrzeug in seinem Reiter, bis du es verschiebst;
- die anderen Schaltflächen verschieben das Fahrzeug zwischen den Reitern (unten). Kein Fahrzeug wird gelöscht.

Die Fahrzeuge sind auf drei Reiter verteilt:

- **Korrekt**: die zuverlässigen Messungen; nur sie gehen in Statistik, Diagramm, CSV-Export und PDF ein. «Zu korrigieren» verschiebt eine Durchfahrt in den nächsten Reiter.
- **Zu korrigieren**: automatische Messungen, bei denen das Vorderrad nahe den Linien A und B nicht gut verfolgt wurde (siehe [So wird die Geschwindigkeit berechnet](Geschwindigkeitsberechnung-DE#der-bezugspunkt-am-fahrzeug)), und die, die du aus den korrekten genommen hast. «Zu gültigen Durchfahrten verschieben» holt sie zu den korrekten zurück, «Löschen» verschiebt sie zu den verworfenen.
- **Verworfen**: von der Analyse verfolgte Fahrzeuge ohne gültige Durchfahrt zwischen den Linien (zum Beispiel überqueren sie nicht beide, oder nach einer Änderung der Kalibrierung nicht mehr), und die aus «Zu korrigieren» gelöschten. Statt der Geschwindigkeit steht der Grund da. Sie werden mit «Bearbeiten» korrigiert und, wenn sie eine gültige Durchfahrt haben, mit «Zu gültigen Durchfahrten verschieben» zu den korrekten zurückgeholt.

Ist die Kalibrierung mit einem Auto noch nicht vollständig, bleiben die Geschwindigkeiten verborgen: Der Abstand zwischen den Linien ist nur vorläufig.

## Exportieren

Drücke **Export** und wähle einen Ordner. Ist ein Filter aktiv, werden nur die angezeigten Durchfahrten exportiert (der Tooltip der Schaltfläche sagt, wie viele).

Es entsteht ein Ordner `<Videoname>_misure_<Datum und Uhrzeit>` mit:

| Datei | Inhalt |
|---|---|
| `durchfahrten.csv` | eine Durchfahrt pro Zeile: Id, Richtung, Spur (bei mehreren Spuren), Ein- und Ausfahrtszeit, benötigte Zeit, Geschwindigkeit |
| `bericht.pdf` | Zusammenfassung mit Statistik und Diagramm, dann eine Seite pro Fahrzeug mit den Daten und den unverpixelten Bildern |
| `bericht_anonymisiert.pdf` | derselbe Bericht mit verpixelten Fahrzeugen, zum Weitergeben |
| `bilder/` | Einfahrts- und Ausfahrtsbild jedes Fahrzeugs, in voller Auflösung, mit eingeblendeten Linien und Uhrzeit |
| `bilder_anonymisiert/` | dieselben Bilder mit verpixelten Fahrzeugen |
| `calibrazione.tsacal.json` | die verwendete Kalibrierung, wiederverwendbar |
| `info.txt` | Video, Kalibrierung, Methode, Filter und Hinweise |

Datei- und Ordnernamen, CSV-Spaltenköpfe und PDF-Texte folgen der Sprache der Oberfläche. Das CSV verwendet Trennzeichen und Dezimalzeichen der Sprache: auf Deutsch `;` und das Komma, so öffnet es sich direkt in Excel.

### Das Video der Durchfahrten

**Video erstellen** öffnet zuerst ein Fenster für die Adresse der Straße und das Datum (vorgeschlagen wird das beim Import des Videos erkannte): Sie erscheinen unten im Video, links die Straße und rechts das Datum; lass sie leer, um sie nicht anzuzeigen. Dann speichert es ein MP4-Video (bis 1920×1080) mit den korrekten Durchfahrten nacheinander, in der echten Geschwindigkeit des Videos. Für jedes Fahrzeug:

1. das Video beginnt 3 Sekunden, bevor das Fahrzeug die erste Linie berührt;
2. wenn es sie berührt, klingelt eine Glocke, das Video hält an und die Stoppuhr erscheint bei null;
3. das Video läuft weiter und die Stoppuhr läuft;
4. wenn es die zweite Linie berührt, klingelt die Glocke erneut und das Video hält an: Die Stoppuhr bleibt auf der gemessenen Zeit stehen;
5. nach 2 Sekunden ein Piepton, und die Geschwindigkeit erscheint für 3 Sekunden.

Ein grüner Rahmen folgt dem gemessenen Fahrzeug. Oben stehen das SpeedVision-Logo, die Fahrzeugnummer und drei Felder: **Entfernung A–B** (immer, in Metern mit 2 Nachkommastellen), **Zeit** (ab der Einfahrt) und **Geschwindigkeit** (2 Sekunden nach der Ausfahrt). Hat das Originalvideo Ton, läuft der Originalton (das Geräusch der Fahrzeuge), während das Video läuft; in den Pausen ist es still. Im selben Fenster gibt es **Autos und Personen unkenntlich machen**, beim Öffnen eingeschaltet: Die Fahrzeuge sind verpixelt und das Video kann geteilt werden; schalte es nur für den internen Gebrauch aus. Es enthält dieselben Durchfahrten wie die CSV, Filter inbegriffen.

### Die PDF-Berichte

- **Erste Seite**: Logo, Video, Exportdatum, Aufnahmebeginn, Abstand zwischen den Linien, Kalibriermethode, Filter, Anzahl der Durchfahrten, Durchschnitt, Minimum, Maximum und Diagramm.
- **Eine Seite pro Fahrzeug**: Geschwindigkeit, Richtung, Spur, Uhrzeiten, benötigte Zeit, Unsicherheit, Art der Erkennung und die Einfahrts- und Ausfahrtsbilder.

Es gibt zwei Berichte, identisch bis auf die Bilder: `bericht.pdf` zeigt sie unverpixelt, `bericht_anonymisiert.pdf` mit verpixelten Fahrzeugen. Zum Weitergeben verwende den anonymisierten.

«Exportordner öffnen» öffnet den Ordner im Datei-Explorer.

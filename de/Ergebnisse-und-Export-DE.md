🌐 [Italiano](Risultati-ed-esportazione) · [English](Results-and-export-EN) · **Deutsch** · [Español](Resultados-y-exportacion-ES) · [Français](Resultats-et-export-FR)

# Ergebnisse und Export

## Die Ergebnisseite

Von oben nach unten findest du:

1. **Filter**, anfangs zugeklappt: Er öffnet sich mit einem Klick. Er filtert nach Geschwindigkeit («Geschwindigkeit über»), Fahrzeugtyp (Autos, Motorräder, Busse, Lkw, manuelle Messungen), Fahrtrichtung, Spur und Messpunkt («Vorderrad» oder «Ecke des Rahmens», nur bei automatischen Messungen). Wenn er etwas ausblendet, wird der Titel zu «Filter (aktiv)». Statistik, Diagramm und Export umfassen nur die angezeigten Durchfahrten.
2. **Tempolimit**, 50 km/h, wenn du es nicht änderst (das Programm merkt sich den letzten Wert).
3. **Durchschnitt, Minimum und Maximum** der angezeigten Durchfahrten und **Bußgelder**: wie viele Fahrzeuge das Limit überschritten haben. Die Zahl ist rot, wenn es mindestens eines gibt.
4. **Diagramm** mit der Anzahl der Durchfahrten in Bereichen von 5 km/h, von 0 bis 100 km/h; die Bereiche über dem Limit sind **rot**. Eine Spalte «100+» erscheint nur bei Bedarf.
5. Die Schaltfläche für den **Export**.
6. Die **Liste** aller Durchfahrten; die über dem Limit haben einen **roten Rand**, die am Vorderrad gemessenen ein **Radsymbol** neben der Nummer. Die Pfeile über der Liste sortieren sie von der ersten zur letzten Durchfahrt (Standard), von der letzten zur ersten oder nach Geschwindigkeit, aufsteigend oder absteigend.

«Bußgelder» zählt die Fahrzeuge über dem Limit, aber die Messungen von SpeedVision sind nicht geeicht und dürfen nicht für Strafen verwendet werden (siehe [Datenschutz und Grenzen](Datenschutz-und-Grenzen-DE)).

Wählst du eine Durchfahrt aus, erscheinen ihre Schaltflächen:

- «Zur Einfahrt» und «Zur Ausfahrt» zeigen die Bilder, in denen die Linien überquert werden;
- «Bearbeiten» öffnet sie in der [manuellen Messung](Manuelle-Messung-DE);
- «Löschen» entfernt sie.

Änderst du die Kalibrierung, sind manche Messungen eventuell nicht mehr gültig (zum Beispiel ein Fahrzeug, das nicht mehr beide Linien überquert): Sie werden ausgeschlossen und ein Hinweis erscheint. Du kannst die Kalibrierung wiederherstellen oder alle mit «Ungültige Messungen löschen» entfernen.

Ist die Kalibrierung mit einem Auto noch nicht vollständig, bleiben die Geschwindigkeiten verborgen: Der Abstand zwischen den Linien ist nur vorläufig.

## Exportieren

Drücke «CSV, PDF und Bilder exportieren…» und wähle einen Ordner. Ist ein Filter aktiv, wird die Schaltfläche zu «Die N gefilterten Durchfahrten exportieren…».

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

### Die PDF-Berichte

- **Erste Seite**: Logo, Video, Exportdatum, Aufnahmebeginn, Abstand zwischen den Linien, Kalibriermethode, Filter, Anzahl der Durchfahrten, Durchschnitt, Minimum, Maximum und Diagramm.
- **Eine Seite pro Fahrzeug**: Geschwindigkeit, Richtung, Spur, Uhrzeiten, benötigte Zeit, Unsicherheit, Art der Erkennung und die Einfahrts- und Ausfahrtsbilder.

Es gibt zwei Berichte, identisch bis auf die Bilder: `bericht.pdf` zeigt sie unverpixelt, `bericht_anonymisiert.pdf` mit verpixelten Fahrzeugen. Zum Weitergeben verwende den anonymisierten.

«Exportordner öffnen» öffnet den Ordner im Datei-Explorer.

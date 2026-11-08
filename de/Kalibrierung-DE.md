🌐 [Italiano](Calibrazione) · [English](Calibration-EN) · **Deutsch** · [Español](Calibracion-ES) · [Français](Etalonnage-FR)

# Kalibrierung

Die Kalibrierung sagt dem Programm, **wo** gemessen wird (die Linien A und B) und **wie weit** sie auseinanderliegen (in Metern). Von ihr hängt die Genauigkeit jeder Geschwindigkeit ab: Ein Fehler von 5 % beim Abstand wird zu einem Fehler von 5 % bei allen Geschwindigkeiten.

Wähle die Methode unter «Wie kalibrieren». Der grüne Bereich zeigt immer den nächsten Schritt.

| Methode | Was du brauchst | Genauigkeit |
|---|---|---|
| Zwei vor Ort gemessene Referenzen | mit einem Maßband vor Ort gehen | die beste |
| Zwei Bodenmarken und Fluchtpunkt | zwei Markierungen am Boden mit bekanntem Abstand, deutliche Perspektive | gut |
| Ein Auto, das ich erkenne | ein Auto eines bekannten Modells, vollständig aufgenommen | gut, etwa ±2–5 % |

Der Abstand zwischen den Linien lässt sich auch auf der Karte ermitteln, ohne vor Ort zu gehen: siehe [Entfernung auf der Karte ermitteln](#entfernung-auf-der-karte-ermitteln).

## Mit zwei vor Ort gemessenen Referenzen

1. Wähle zwei gut sichtbare Markierungen am Boden entlang der Straße: den Anfang eines Markierungsstreifens, einen Kanaldeckel, eine Fuge im Asphalt.
2. Miss vor Ort mit einem Maßband oder Messrad ihren Abstand entlang der Fahrtrichtung.
3. Drücke «Zeichnen» neben «Linie A» und ziehe die Linie quer über die Straße auf die erste Markierung; mach dasselbe für «Linie B».
4. Gib den Abstand in Metern ein.

Ziehe die Enden oder die ganze Linie, um sie zu korrigieren. Mit dem Mausrad vergrößerst du, mit der rechten Maustaste verschiebst du die Ansicht. «A und B tauschen» vertauscht die Linien; «Neu beginnen» löscht sie.

## Mit zwei Bodenmarken und Fluchtpunkt

Für perspektivische Aufnahmen, wenn die Straße von der Kamera wegführt.

1. Klicke im Video auf **Marke A**: ein Zeichen am Boden nahe der Straße.
2. Klicke auf **Marke B**: ein weiteres Zeichen am Boden entlang der Straße, dessen Abstand zu A du gemessen hast.
3. Bewege die Maus, um den **Fluchtpunkt** zu wählen: Die beiden gestrichelten Geraden, die von den Marken ausgehen, müssen den Querlinien der Straße folgen (Zebrastreifen, Fugen, Bordsteinkanten). Die weißen Hilfslinien helfen, die Perspektive zu prüfen. Klicke. Der Punkt darf auch oberhalb des Bildes liegen.
4. Gib den gemessenen Abstand zwischen A und B ein.

«Punkte neu setzen» beginnt von vorn.

## Mit einem Auto, das ich erkenne

Verwende ein Auto bekannter Länge als Maßstab. Die [Fahrzeuganalyse](Fahrzeuganalyse-DE) muss schon gemacht sein.

1. Das Programm schlägt ein Auto vor, das auf der **nächsten Spur** vorbeigefahren ist. Suche Marke und Modell und drücke «Das ist es». Findest du das Modell nicht, kennst aber die Länge, gib sie in Metern ein und drücke «Diese Länge verwenden». Erkennst du es nicht, geht «Weiß nicht» zum nächsten Auto.
2. Die Linien A und B werden vor und hinter das Auto gelegt, mit dem Drehpunkt an seinen beiden unteren Ecken.
3. Bei mehreren Spuren schlägt das Programm dann ein Auto auf der **entferntesten Spur** vor. Es fügt keine weiteren Linien hinzu: Aus seiner Größe ermittelt es, wie stark A und B zum Fluchtpunkt geneigt werden müssen, damit der Abstand zwischen den Linien auf allen Spuren gleich ist. Du kannst auch «Überspringen: passt so» drücken.

Nach jeder Bestätigung erscheint ein Bereich «Auto Spur 1» (oder der entfernten Spur) mit der verwendeten Länge und der Schaltfläche «Bearbeiten».

Die Modellliste ist die Datei `veicoli_riferimento.csv` neben `SpeedVision.exe`: Du kannst sie mit Excel öffnen und fehlende Autos ergänzen (Marke, Modell, Generation, Baujahre, Länge und Radstand in Millimetern, Typ).

Die Unsicherheit des Maßstabs, etwa ±2–5 %, hängt von der Genauigkeit des Fahrzeugrahmens und von der Ausstattung ab (Stoßstangen, Anhängerkupplungen). Es funktioniert gut, wenn die Kamera senkrecht zur Straße steht.

## Entfernung auf der Karte ermitteln

Wenn du nicht vor Ort messen kannst, der Ort aber von oben erkennbar ist, drücke im Bereich «Entfernung zwischen den Linien» auf «Auf der Karte ermitteln». Das funktioniert mit den ersten beiden Methoden, sobald die Linien A und B gezeichnet sind.

1. Die Karte öffnet sich an der im Video gespeicherten GPS-Position; sonst suche die Straße oder den Ort.
2. Vergrößere, bis du die Details der Straße siehst. Mit «Satellit» siehst du Markierungen, Kanaldeckel und Bordsteine.
3. Klicke dort, wo Linie A den Straßenrand trifft, dann dort, wo Linie B **denselben** Rand trifft. Du kannst die Punkte zum Korrigieren ziehen.
4. Drücke «Diese Entfernung verwenden»: Die Entfernung erscheint im Feld, wo du sie noch korrigieren kannst.

Das Fenster zeigt die Genauigkeit der Klicks bei der aktuellen Vergrößerung: Vergrößere weiter für eine genauere Messung. Verschiebst du die Linien nach der Messung, bittet dich das Programm, neu zu messen. Karte und Suche nutzen das Internet (OpenStreetMap, Esri-Bilder); das Video bleibt auf dem PC. Microsoft Edge WebView2 wird benötigt.

## Eine Kalibrierung speichern und wiederverwenden

«Speichern» erstellt eine Datei `.tsacal.json` mit den Linien und dem Abstand. Mit «Laden…» verwendest du sie für andere Videos, die von derselben Position aufgenommen wurden. Hat das neue Video andere Proportionen, warnt das Programm, dass die Linien eventuell nicht passen.

Drücke «Weiter», um die Geschwindigkeiten zu berechnen.

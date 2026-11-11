🌐 [Italiano](Come-si-calcola-la-velocita) · [English](How-speed-is-calculated-EN) · **Deutsch** · [Español](Calculo-de-la-velocidad-ES) · [Français](Calcul-de-la-vitesse-FR)

# So wird die Geschwindigkeit berechnet

## Das Prinzip

Geschwindigkeit = Abstand zwischen den Linien A und B ÷ Zeit, die für diese Strecke gebraucht wird.

Der Abstand kommt aus der [Kalibrierung](Kalibrierung-DE), in Metern. Die Zeit kommt aus dem Video, und hier liegt der heikle Teil: Bei 30 Bildern pro Sekunde vergehen zwischen zwei Bildern 33 Millisekunden, und bei 50 km/h legt ein Auto in dieser Zeit fast einen halben Meter zurück.

## Echte Bildzeiten

Jedes Bild hat seinen eigenen Zeitstempel, der aus der Datei gelesen und nicht als «Bildnummer ÷ Bilder pro Sekunde» berechnet wird. So bleiben die Messungen auch bei Handyvideos mit variabler Bildrate korrekt.

## Der Zeitpunkt der Überquerung

Für jede Linie:

1. wird das Bildpaar gesucht, zwischen dem die Überquerung liegt: vorher ist das Fahrzeug auf der einen Seite der Linie, danach auf der anderen;
2. aus dem Abstand des Bezugspunkts zur Linie in Pixeln, vorher und nachher, wird ermittelt, an welcher Stelle des Intervalls die Überquerung stattfand (Interpolation);
3. bei mehreren Punkten um die Linie wird eine Regressionsgerade verwendet, die das Rauschen der Klicks oder des Rahmens verringert.

Erscheint das Fahrzeug schon jenseits der ersten Linie, wird der Zeitpunkt nur dann rückwärts rekonstruiert, wenn höchstens 120 ms fehlen; sonst wird die Durchfahrt verworfen.

Die Abstände in Pixeln dienen nur zur zeitlichen Interpolation: Der Maßstab in Metern kommt immer aus der Kalibrierung, daher verursacht die Perspektive bei dieser Berechnung keine Fehler.

## Der Bezugspunkt am Fahrzeug

Bei der automatischen Analyse ist der bevorzugte Punkt der, an dem das **Vorderrad den Asphalt berührt**.

- Er liegt wie die Linien A und B auf der Fahrbahnebene: Es gibt keinen Parallaxenfehler.
- Es ist immer derselbe Punkt des Fahrzeugs. Die Ecke des Rahmens ist dagegen die Stoßstange, die über dem Boden liegt, und der Rand des Rahmens ändert sich, während das Fahrzeug vorbeifährt: erst sieht man die Front, dann die Seite. In Tests mit echten Videos verschob das die Geschwindigkeit um einige Prozent.

SpeedVision findet die Räder im unteren Teil des Rahmens jedes Fahrzeugs mit einer von zwei Methoden, auszuwählen unter «Einstellungen», «Messung mit dem Rad», «Wie die Räder gefunden werden»:

- **Neuronales Netz** (Standard): ein kleines neuronales Netz, im Programm enthalten und auf deinem Computer ausgeführt, liefert direkt den Punkt, an dem jedes Rad den Asphalt berührt. Es wurde mit synthetischen Bildern, deren genaue Punkte bekannt sind, und mit von Hand markierten echten Autos trainiert. Es funktioniert auch bei dunklen Autos, Schatten, Spiegelungen und kaum sichtbaren Felgen. In einem synthetischen Testvideo, das das Netz beim Training nicht gesehen hat, sank der mittlere Geschwindigkeitsfehler von 1,8 % auf 0,3 %; in einem anderen ist die Genauigkeit ähnlich wie bei der klassischen Methode, aber doppelt so viele Fahrzeuge werden mit dem Rad gemessen.
- **Reifenkreise** (klassische Methode, die der früheren Versionen): sucht eine Scheibe mit dunklem Reifen und hellerer Felge, die den unteren Rand des Rahmens berührt; der Bodenpunkt ist der Mittelpunkt plus der Radius.

Die Methode gilt ab der nächsten Analyse: Um beide zu vergleichen, die Analyse nach dem Wechsel erneut ausführen. In beiden Fällen wird das Vorderrad nur verwendet, wenn es in den meisten Bildern und immer im selben Abstand zur Front gefunden wird; «Räder» an falscher Stelle (Schatten, verdeckte Räder) werden verworfen.

Zu den **korrekten Durchfahrten** kommen nur Fahrzeuge mit gut verfolgtem Rad nahe den Linien A und B: Um jede Linie herum braucht es auf jeder Seite mindestens zwei Bilder mit dem Rad (änderbar in «Einstellungen» unter «Messung am Rad»), ohne Lücken, und Positionen, die gleichmäßig vorrücken. Ein Sprung bedeutet, dass in diesen Bildern etwas anderes erfasst wurde (das Hinterrad, ein Schatten, eine Markierung) und die Geschwindigkeit nicht zuverlässig wäre. Die anderen Fahrzeuge kommen zu den **zu korrigierenden**, zusammen mit den unten beschriebenen, an der Rahmenecke gemessenen: Sie werden nicht exportiert, bis du sie selbst zu den korrekten zurückholst (siehe [Ergebnisse und Export](Ergebnisse-und-Export-DE)). Bei Aufnahmen von oben sind die Räder nicht sichtbar und alle Fahrzeuge landen dort.

Ist das Rad nicht zuverlässig (Fahrzeug weit weg oder von einem anderen verdeckt, Dunkelheit, Aufnahme von vorn), ist der Punkt die **untere Ecke des Rahmens** an der Front des Fahrzeugs: die rechte für Fahrzeuge von links nach rechts, die linke für Fahrzeuge von rechts nach links.

In den Ergebnissen, im PDF und in `info.txt` steht für jede Durchfahrt, welcher Punkt verwendet wurde («Vorderrad» oder «Ecke des Rahmens»). Der Punkt ist für Einfahrt und Ausfahrt derselbe.

Bei der manuellen Messung wählst du den Punkt selbst: Wichtig ist, dass es immer derselbe ist.

## Die Unsicherheit

Jede Geschwindigkeit hat eine Unsicherheit in km/h, die die der beiden Überquerungszeitpunkte kombiniert. Sie enthält nicht den Fehler beim Abstand zwischen den Linien, der von der Kalibriermethode abhängt und für alle Durchfahrten gleichermaßen gilt.

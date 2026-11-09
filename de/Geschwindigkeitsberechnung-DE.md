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

SpeedVision sucht die Räder im unteren Teil des Rahmens jedes Fahrzeugs: eine Scheibe mit dunklem Reifen und hellerer Felge, die den unteren Rand des Rahmens berührt. Der Mittelpunkt wird mit Subpixel-Genauigkeit gefunden, auch wenn das Rad bewegungsunscharf ist. Das Vorderrad wird nur verwendet, wenn es in den meisten Bildern und immer im selben Abstand zur Front gefunden wird; «Räder» an falscher Stelle (Schatten, verdeckte Räder) werden verworfen.

Standardmäßig zeigen die Ergebnisse **nur Fahrzeuge mit gut verfolgtem Rad** nahe den Linien A und B: Um jede Linie herum braucht es auf jeder Seite mindestens zwei Bilder mit dem Rad (änderbar in «Einstellungen» unter «Messung am Rad»), ohne Lücken, und Positionen, die gleichmäßig vorrücken. Ein Sprung bedeutet, dass in diesen Bildern etwas anderes erfasst wurde (das Hinterrad, ein Schatten, eine Markierung) und die Geschwindigkeit nicht zuverlässig wäre. Die anderen Fahrzeuge werden nicht angezeigt, ein Hinweis nennt ihre Zahl; schaltet man «Nur Fahrzeuge mit gut verfolgtem Rad» aus, erscheinen auch sie, gemessen wie unten beschrieben. Bei Aufnahmen von oben sind die Räder nicht sichtbar: Dort muss der Schalter aus sein.

Ist das Rad nicht zuverlässig (Fahrzeug weit weg oder von einem anderen verdeckt, Dunkelheit, Aufnahme von vorn), ist der Punkt die **untere Ecke des Rahmens** an der Front des Fahrzeugs: die rechte für Fahrzeuge von links nach rechts, die linke für Fahrzeuge von rechts nach links.

In den Ergebnissen, im PDF und in `info.txt` steht für jede Durchfahrt, welcher Punkt verwendet wurde («Vorderrad» oder «Ecke des Rahmens»). Der Punkt ist für Einfahrt und Ausfahrt derselbe.

Bei der manuellen Messung wählst du den Punkt selbst: Wichtig ist, dass es immer derselbe ist.

## Die Unsicherheit

Jede Geschwindigkeit hat eine Unsicherheit in km/h, die die der beiden Überquerungszeitpunkte kombiniert. Sie enthält nicht den Fehler beim Abstand zwischen den Linien, der von der Kalibriermethode abhängt und für alle Durchfahrten gleichermaßen gilt.

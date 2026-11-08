🌐 [Italiano](Privacy-e-limiti) · [English](Privacy-and-limits-EN) · **Deutsch** · [Español](Privacidad-y-limites-ES) · [Français](Confidentialite-et-limites-FR)

# Datenschutz und Grenzen

## Deine Daten bleiben auf dem PC

Öffnen des Videos, Stabilisierung, Fahrzeugerkennung, Berechnungen und Exporte geschehen alle auf deinem Computer. SpeedVision nutzt das Internet nur, um:

- einmalig das YOLOX-Modell von GitHub herunterzuladen;
- mit der Karte zu kalibrieren, die Karten und Satellitenbilder (OpenStreetMap, Esri) lädt und Orte sucht. Dabei wird gesendet, was du suchst und welchen Bereich du ansiehst, nie das Video.

## Kennzeichen und Personen

Verkehrsvideos enthalten personenbezogene Daten: Kennzeichen, Gesichter, Insassen. In Europa sind sie durch die DSGVO geschützt.

- Bewahre unverpixelte Bilder sorgfältig auf und gib sie nur vorsichtig weiter.
- Der Ordner `bilder` und `bericht.pdf` sind unverpixelt. Der Ordner `bilder_anonymisiert` und `bericht_anonymisiert.pdf` zeigen dieselben Bilder, wobei der ganze Rahmen jedes verfolgten Fahrzeugs verpixelt ist: Die Form des Fahrzeugs bleibt erkennbar, Kennzeichen und Gesichter nicht. Bei manuellen Messungen wird eine Fläche in der Größe eines Autos um den angegebenen Punkt verdeckt.
- Nicht verfolgte Fahrzeuge (zum Beispiel geparkte), Fußgänger und Kennzeichen außerhalb dieser Bereiche bleiben sichtbar: **Prüfe die Bilder, bevor du sie weitergibst**.

Informiere dich auch über die Regeln für Aufnahmen im öffentlichen Straßenraum in deinem Land.

## Die Messungen sind nicht geeicht

SpeedVision ist ein Werkzeug, um den Verkehr kennenzulernen, zum Beispiel um ein Geschwindigkeitsproblem in deiner Straße zu dokumentieren und mit der Gemeinde darüber zu sprechen. **Es ist kein Blitzer**: Seine Messungen haben keinen rechtlichen Wert und dürfen nicht für Bußgelder oder Strafen verwendet werden.

Die Genauigkeit hängt vor allem ab von:

- dem Abstand zwischen den Linien, also der Methode der [Kalibrierung](Kalibrierung-DE);
- der Position der Kamera (siehe [Tipps für die Aufnahme](Tipps-fuer-die-Aufnahme-DE));
- der Genauigkeit der Rahmen oder der Klicks auf jedes Fahrzeug.

Jede Geschwindigkeit wird mit ihrer Unsicherheit angegeben: siehe [So wird die Geschwindigkeit berechnet](Geschwindigkeitsberechnung-DE).

🌐 [Italiano](Video) · [English](Video-EN) · **Deutsch** · [Español](Video-ES) · [Français](Video-FR)

# Video

Der erste Schritt: Öffne das zu analysierende Video und prüfe, ob es richtig gelesen wird.

## Video öffnen

Ziehe die Datei auf den Bereich rechts oder drücke «Video öffnen» oder «Datei wählen…». SpeedVision liest alle Formate, die FFmpeg lesen kann: MP4, MOV, MKV, AVI…, auch HEVC vom iPhone und Videos mit variabler Bildrate.

Über dem Video erscheinen Auflösung, Bilder pro Sekunde, Dauer, Größe und Codec.

Kein eigenes Video zur Hand? «Beispielvideos herunterladen» neben «Video öffnen» öffnet im Browser den [Ordner mit den Testvideos](https://github.com/bugeo/SpeedVision/tree/main/samples): Lade eins herunter und öffne es.

### Variable Bildrate

Viele Handys nehmen mit einer Bildrate auf, die sich während der Aufnahme ändert. Das ist kein Problem: SpeedVision liest die echte Zeit jedes Bildes aus der Datei, statt sie aus der Bildnummer zu berechnen.

## Im Video navigieren

| Aktion | Taste |
|---|---|
| Vorheriges / nächstes Bild | ← / → |
| 10 Bilder zurück / vor | Umschalt+← / Umschalt+→ |
| Abspielen / Pause | Leertaste |
| Anfang / Ende des Videos | Pos1 / Ende |
| Vergrößern | Mausrad |
| Vergrößerte Ansicht verschieben | mit der rechten Maustaste ziehen |

## Stabilisierung

Wenn das Stativ wackelt (Wind, schwere Fahrzeuge), verschiebt sich das Bild und die Linien bleiben nicht auf den Markierungen am Boden. Die Stabilisierung richtet jedes Bild am ersten aus, ohne die Zeiten der Bilder zu verändern.

- «Ja, stabilisieren» erstellt mit FFmpeg (Filter vidstab) eine stabilisierte Kopie des Videos. Das funktioniert mit dem im Zip enthaltenen FFmpeg.
- «Original verwenden» kehrt zum nicht stabilisierten Video zurück.
- «Kopie speichern…» speichert das stabilisierte Video in einem Ordner deiner Wahl.
- «Freigeben» löscht die gespeicherten stabilisierten Videos außer dem verwendeten.

Eine bereits stabilisierte Kopie desselben Videos wird sofort wiederverwendet. An den Rändern wird der durch die Korrektur verlorene Bildteil mit den wiederholten Randpixeln gefüllt.

## Aufnahmebeginn

Er dient dazu, die echten Uhrzeiten (zum Beispiel 08:30:12) im CSV, im PDF und in den Bildern anzuzeigen. SpeedVision versucht, ihn aus den Metadaten des Videos zu lesen:

- Handyvideos enthalten ihn meist; manche speichern die Uhrzeit vom **Ende** der Aufnahme, prüfe ihn also;
- fehlt er, gib ihn von Hand ein: Das Feld hat schon die Form `__/__/____ __:__:__`, du tippst nur die Ziffern für Tag, Monat, Jahr, Stunden, Minuten und Sekunden, und der Cursor überspringt Schrägstriche und Doppelpunkte von selbst.

Drücke «Datum bestätigen» oder «Ohne Datum fortfahren» (die Zeiten werden dann ab dem Beginn des Videos gezählt): Das Programm geht sofort zum Schritt [Straße](Strasse-DE).

Um das Datum später zu ändern, kehre zum Schritt Video zurück: Korrigiere die Ziffern und drücke erneut «Datum bestätigen» (oder «Ohne Datum fortfahren», um es zu entfernen). Der Bereich leuchtet wieder grün, bis die Änderung gespeichert ist.

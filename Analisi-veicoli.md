🌐 **Italiano** · [English](Vehicle-analysis-EN) · [Deutsch](Fahrzeuganalyse-DE) · [Español](Analisis-de-vehiculos-ES) · [Français](Analyse-des-vehicules-FR)

# Analisi veicoli

Premi «Analizza tutto»: il programma trova i veicoli in ogni fotogramma e li segue lungo il video. Le velocità non si calcolano ancora: servono le linee A e B, che metterai nella [Calibrazione](Calibrazione).

## Come funziona

- Il riconoscimento usa i modelli **YOLOX** (Megvii) con ONNX Runtime, sul tuo PC.
- Un tracker (ByteTrack) collega i riquadri dello stesso veicolo da un fotogramma all'altro.
- In ogni riquadro il programma cerca le ruote: il punto in cui la ruota anteriore tocca l'asfalto è il riferimento più preciso per la misura (vedi [Come si calcola la velocità](Come-si-calcola-la-velocita#il-punto-di-riferimento-del-veicolo)).
- Vengono scartate le tracce troppo brevi, quelle fuori dalla strada e i riquadri tagliati dal bordo dell'immagine.

## Modello

Modello, accelerazione e opzioni si scelgono nella finestra «Impostazioni», in alto a destra; durante l'analisi non si possono cambiare. Il modello di partenza è YOLOX-S.

| Modello | Quando usarlo |
|---|---|
| Preciso (YOLOX-S) | consigliato |
| Bilanciato (YOLOX-Tiny) | PC lenti |
| Veloce (YOLOX-Nano) | PC molto lenti; più veicoli persi |

Al primo uso premi «Scarica il modello»: si scarica una volta sola da GitHub. I video non vengono inviati.

## Accelerazione

Se il PC ha una scheda grafica compatibile, SpeedVision prova a usarla (DirectML). Prima controlla che dia gli stessi risultati del processore su un'immagine di prova: su alcuni PC la scheda grafica restituisce risultati sbagliati senza segnalare errori. In quel caso usa il processore e lo scrive nel messaggio finale.

«Prova velocità» misura quanti millisecondi servono per fotogramma su questo PC e stima la durata dell'analisi completa.

## Opzioni

- **Salta i tratti senza movimento**: il modello non viene eseguito mentre la strada è vuota. Rende l'analisi molto più veloce sui video lunghi.
- **Confidenza minima per seguire un veicolo**: più alta significa meno falsi veicoli ma qualche veicolo perso. Il valore consigliato è 0,50.

## Avviare e interrompere

- «Analizza tutto» analizza il video dall'inizio.
- «Dal fotogramma corrente» parte dal fotogramma mostrato e arriva alla fine.
- «Interrompi» ferma l'analisi; i veicoli trovati fino a quel momento restano.

Se rilanci l'analisi quando ci sono già risultati automatici, il programma chiede cosa fare: «Sì» elimina i passaggi automatici precedenti, «No» li conserva e aggiunge i nuovi.

Alla fine un messaggio riporta i veicoli tracciati, il tempo impiegato, la velocità dell'analisi in fotogrammi al secondo e le tracce scartate.

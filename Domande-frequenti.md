# Domande frequenti

## All'avvio compare «You must install .NET Desktop Runtime»

Se usi la versione scaricata da [Releases](https://github.com/bugeo/SpeedVision/releases) non dovrebbe succedere, perché include già .NET. Se hai compilato tu il programma, di solito la compilazione si è interrotta a metà perché SpeedVision era aperto: chiudi tutte le finestre di SpeedVision (controlla anche in Gestione attività) e ricompila.

## «Serve FFmpeg per leggere i video»

FFmpeg non è installato o il programma non lo trova. Installalo con:

```
winget install --id Gyan.FFmpeg -e
```

poi premi «Riprova». In alternativa usa «Indica dove si trova ffmpeg.exe…». Vedi [Installazione](Installazione#installare-ffmpeg).

## La stabilizzazione non è disponibile

L'FFmpeg installato non include il filtro vidstab o il codificatore H.264. Installa la versione completa con il comando qui sopra.

## Il messaggio dell'analisi dice «CPU (la scheda grafica dava risultati non validi)»

Su alcuni PC la scheda grafica restituisce risultati sbagliati senza segnalare errori. SpeedVision lo controlla prima di ogni analisi e in quel caso usa il processore: i risultati sono corretti, solo più lenti.

## L'analisi è lenta

- Attiva «Salta i tratti senza movimento».
- Usa il modello Bilanciato (YOLOX-Tiny) o Veloce (YOLOX-Nano).
- Con «Prova velocità» vedi quanto tempo servirà prima di avviare l'analisi completa.

Vedi [Analisi veicoli](Analisi-veicoli).

## Le velocità sono nascoste («–»)

Stai calibrando con un'auto e la calibrazione non è ancora completa: la distanza tra le linee è solo provvisoria. Riconosci un'auto nel passo [Calibrazione](Calibrazione#con-unauto-che-riconosco).

## «Nessun veicolo attraversa le linee A e B»

Mancano l'analisi o la calibrazione, oppure i veicoli tracciati non attraversano entrambe le linee. Controlla che le linee siano dentro il tratto in cui i veicoli sono visibili per intero.

## La mappa non si apre

La calibrazione con la mappa richiede Microsoft Edge WebView2 (già presente in Windows 11) e una connessione a internet. Se il programma segnala che mancano i file della mappa, reinstallalo.

## Il mio modello di auto non è nell'elenco

Scrivi la lunghezza dell'auto in metri e premi «Usa questa lunghezza». Puoi anche aggiungerla al file `Calibration\veicoli_riferimento.csv` accanto al programma, e proporla a tutti con una [segnalazione](https://github.com/bugeo/SpeedVision/issues).

## Funziona su Mac o Linux?

No, SpeedVision è un programma per Windows.

## Dove trovo il registro degli errori?

Premi «Registro» in alto a destra, oppure apri:

```
%LocalAppData%\TrafficSpeedAnalyzer\logs\app.log
```

Allegalo quando apri una [segnalazione](https://github.com/bugeo/SpeedVision/issues).

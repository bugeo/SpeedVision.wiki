🌐 **Italiano** · [English](Calibration-EN) · [Deutsch](Kalibrierung-DE) · [Español](Calibracion-ES) · [Français](Etalonnage-FR)

# Calibrazione

La calibrazione dice al programma **dove** misurare (le linee A e B) e **quanto** sono distanti (in metri). È il dato da cui dipende la precisione di ogni velocità: un errore del 5% sulla distanza diventa un errore del 5% su tutte le velocità.

Scegli il metodo in «Come calibrare». Il riquadro verde indica sempre il prossimo passo.

| Metodo | Serve | Precisione |
|---|---|---|
| Due riferimenti misurati sul campo | andare sul posto con un metro | la migliore |
| Due riferimenti a terra e punto di fuga | due segni a terra di distanza nota, prospettiva marcata | buona |
| Un'auto che riconosco | un'auto di modello noto ripresa per intero | buona, circa ±2–5% |

La distanza tra le linee si può anche rilevare sulla mappa, senza andare sul posto: vedi [Distanza rilevata sulla mappa](#distanza-rilevata-sulla-mappa).

## Con due riferimenti misurati sul campo

1. Scegli due segni a terra ben visibili lungo la strada: l'inizio di una striscia, un tombino, un giunto dell'asfalto.
2. Misura sul posto, con un metro o una rotella, la loro distanza lungo la direzione di marcia.
3. Premi «Disegna» accanto a «Linea A» e traccia la linea sul primo segno, di traverso alla strada; fai lo stesso per la «Linea B».
4. Scrivi la distanza in metri.

Trascina gli estremi o la linea intera per correggerla. Con la rotellina ingrandisci, con il tasto destro sposti la vista. «Scambia A e B» inverte le linee; «Ricomincia» le cancella.

## Con due riferimenti a terra e punto di fuga

Per le riprese in prospettiva, quando la strada si allontana dalla telecamera.

1. Clicca sul video il **riferimento A**: un segno a terra vicino alla strada.
2. Clicca il **riferimento B**: un altro segno a terra lungo la strada, di cui hai misurato la distanza da A.
3. Muovi il mouse per scegliere il **punto di fuga**: le due rette tratteggiate che partono dai riferimenti devono seguire le linee trasversali della strada (strisce pedonali, giunti, bordi dei marciapiedi). Le linee guida bianche aiutano a controllare la prospettiva. Clicca. Il punto può stare anche sopra l'immagine.
4. Scrivi la distanza misurata tra A e B.

«Rimetti i punti» ricomincia da capo.

## Con un'auto che riconosco

Usa un'auto di lunghezza nota come metro. Serve aver già fatto l'[analisi dei veicoli](Analisi-veicoli).

1. Il programma propone un'auto passata nella **corsia più vicina**. Cerca marca e modello e premi «È questa». Se non trovi il modello ma conosci la lunghezza, scrivila in metri e premi «Usa questa lunghezza». Se non la riconosci, «Non lo so» passa all'auto successiva.
2. Le linee A e B vengono posate davanti e dietro l'auto, con il perno sui suoi due spigoli bassi.
3. Con più corsie, il programma propone poi un'auto nella **corsia più lontana**. Non aggiunge altre linee: dalla sua grandezza capisce quanto inclinare A e B verso il punto di fuga, così la distanza tra le linee è la stessa su tutte le corsie. Puoi anche premere «Salta: va bene così».

Dopo ogni conferma compare un riquadro «Auto corsia 1» (o della corsia lontana) con la lunghezza usata e il pulsante «Modifica».

L'elenco dei modelli è il file `veicoli_riferimento.csv` accanto a `SpeedVision.exe`: lo puoi aprire con Excel e aggiungere le auto che mancano (marca, modello, generazione, anni, lunghezza e passo in millimetri, tipo).

L'incertezza della scala, circa ±2–5%, dipende dalla precisione del riquadro del veicolo e dagli allestimenti (paraurti, ganci). Funziona bene con la telecamera perpendicolare alla strada.

## Distanza rilevata sulla mappa

Se non puoi misurare sul posto ma il luogo si riconosce dall'alto, nel riquadro «Distanza tra le linee» premi «Rileva su mappa». Funziona con i primi due metodi, dopo aver disegnato le linee A e B.

1. La mappa si apre sulla posizione registrata nel video; altrimenti cerca la via o il luogo.
2. Ingrandisci finché vedi i dettagli della strada. Con «Satellite» vedi strisce, tombini e cordoli.
3. Clicca dove la linea A incontra il bordo della strada, poi dove la linea B incontra **lo stesso** bordo. Puoi trascinare i punti per correggerli.
4. Premi «Usa questa distanza»: la distanza compare nella casella, dove puoi ancora correggerla.

La finestra indica la precisione dei clic al livello di ingrandimento attuale: ingrandisci di più per una misura più precisa. Se sposti le linee dopo la misura, il programma ti chiede di rimisurare. La mappa e la ricerca usano internet (OpenStreetMap, immagini Esri); il video resta sul PC. Serve Microsoft Edge WebView2.

## Salvare e riusare una calibrazione

«Salva» crea un file `.tsacal.json` con le linee e la distanza. Con «Carica…» lo riusi per altri video girati dalla stessa posizione. Se il nuovo video ha proporzioni diverse, il programma avvisa che le linee potrebbero non corrispondere.

Premi «Procedi» per calcolare le velocità.

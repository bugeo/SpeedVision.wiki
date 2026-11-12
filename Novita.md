🌐 **Italiano** · [English](Whats-new-EN) · [Deutsch](Neuigkeiten-DE) · [Español](Novedades-ES) · [Français](Nouveautes-FR)

# Novità

Le migliorie più recenti, dalla più nuova. Per ognuna c'è il link alla pagina che la spiega.

## Novembre 2026

### Pulsanti in cima ai risultati

Limite di velocità, statistiche, esportazione e video ora sono quattro pulsanti in fondo ai risultati, su una riga; il filtro è un pulsante sopra l'elenco. Filtro, limite e statistiche si aprono in una finestra, così l'elenco dei passaggi resta in vista; Esporta e Genera video chiedono subito dove salvare. Vedi [Risultati ed esportazione](Risultati-ed-esportazione).

### Punto di fuga stimato dalle corsie

Con almeno 2 corsie, nella calibrazione un pallino rosso mostra dove potrebbe essere il punto di fuga dei segmenti A e B, calcolato dai bordi della strada e dalle linee tra le corsie (supponendo le corsie larghe uguali). È solo un aiuto: decidi tu se orientare i segmenti verso di esso. Se cade fuori dall'immagine, una freccia rossa sul bordo indica da che parte si trova.

### Video dei passaggi

Nei risultati, «Crea il video dei passaggi…» salva un video MP4 con il tragitto di ogni veicolo corretto: il video si ferma all'ingresso e compare il cronometro, riparte, si ferma all'uscita con il tempo misurato e la velocità. C'è il logo SpeedVision e i veicoli sono sempre pixellati. Se il video originale ha l'audio, si sente il rumore dei veicoli mentre il video scorre. Vedi [Risultati ed esportazione](Risultati-ed-esportazione).

### Pallini che lampeggiano nel passo Strada

I pallini ancora da spostare lampeggiano, così si vede subito cosa trascinare; quelli già spostati diventano bianchi con il contorno verde. Nell'analisi dei veicoli, «Analizza tutto» e «Dal fotogramma corrente» sono uno sotto l'altro. Vedi [Strada](Strada).

### Tre linguette nei risultati: corretti, da correggere, scartati

Nei risultati c'è una terza linguetta, «Scartati», con i veicoli seguiti dall'analisi che non hanno un passaggio valido tra le linee A e B: prima non si vedevano. Si correggono come quelli da correggere. Nessun veicolo viene più cancellato: «Elimina» sposta un veicolo da «Da correggere» a «Scartati», e il pulsante dei passaggi corretti ora si chiama «Da correggere». Vedi [Risultati ed esportazione](Risultati-ed-esportazione).

### Ruote trovate con una rete neurale

Il punto in cui la ruota anteriore tocca l'asfalto ora lo trova una piccola rete neurale, inclusa nel programma ed eseguita sul tuo computer. È stata addestrata su video sintetici del Simulatore strada 3D e su auto vere segnate a mano. Su un video sintetico di prova che la rete non ha visto in allenamento l'errore medio sulla velocità è sceso dall'1,8% allo 0,3%, e la ruota è trovata in quasi tutti i fotogrammi invece che in circa la metà. Il metodo precedente resta disponibile: si sceglie in «Impostazioni», «Misura con la ruota», «Come trovare le ruote». Vedi [Come si calcola la velocità](Come-si-calcola-la-velocita).

### Passaggi corretti e non validi

Nei risultati i passaggi sono divisi in due linguette. In «Passaggi corretti» ci sono quelli in cui la ruota anteriore è stata seguita con regolarità vicino alle linee A e B, dove si decide la velocità: solo questi entrano in statistiche, grafico, esportazione e PDF. Gli altri sono in «Non validi»: si possono correggere con «Modifica», direttamente nell'elenco, e riportare tra i corretti con «Sposta in passaggi validi». Nei passaggi corretti il pulsante «Non valido» sposta un passaggio tra i non validi, senza cancellarlo. Nel passo «Analisi veicoli» i contatori (veicoli tracciati, tracce scartate, fotogrammi fermi saltati) sono ora tre riquadri con un'icona. Vedi [Risultati ed esportazione](Risultati-ed-esportazione).

### Impostazioni e sostegno al progetto

Lingua e registro sono ora nella finestra «Impostazioni», con il pulsante a forma di ingranaggio in alto a destra. All'avvio, sotto «Scegli un file…», il pulsante «Supporta lo sviluppo di questa applicazione» apre la pagina per offrire un caffè.

### Distanza dalla mappa nel riquadro della distanza

La mappa non è più un metodo a parte: nel riquadro «Distanza tra le linee» il pulsante «Rileva su mappa» apre la mappa, e la distanza misurata torna nella casella. Si usa con i due riferimenti misurati sul campo e con il punto di fuga. I metodi sono tre, in quest'ordine: sul campo, con il punto di fuga, con un'auto. Vedi [Calibrazione](Calibrazione#distanza-rilevata-sulla-mappa).

### Limite di velocità nei risultati

Nei risultati c'è il limite di velocità (50 km/h di partenza): le fasce del grafico sopra il limite sono rosse, i passaggi più veloci hanno il bordo rosso e il riquadro «Multe» conta i veicoli oltre il limite. Il filtro ora è un riquadro chiuso, che si apre quando serve. Vedi [Risultati ed esportazione](Risultati-ed-esportazione).

### Misura dalla ruota anteriore

La velocità si calcola dal punto in cui la **ruota anteriore tocca l'asfalto**, non più dallo spigolo del riquadro del veicolo.

- Il punto sta sul piano della strada come le linee A e B, quindi niente errori di parallasse. Lo spigolo del riquadro invece è il paraurti, sollevato da terra.
- È sempre lo stesso punto del veicolo, mentre il bordo del riquadro «balla» mentre il veicolo passa (prima si vede il muso, poi la fiancata). Su un video reale la differenza tra i due metodi era del 6%.
- La ruota è trovata anche quando è mossa. Se in un passaggio non è affidabile, il programma torna allo spigolo del riquadro e lo indica nei risultati.

Dettagli: [Come si calcola la velocità](Come-si-calcola-la-velocita#il-punto-di-riferimento-del-veicolo).

### Niente da installare

Lo zip delle [release](https://github.com/bugeo/SpeedVision/releases) contiene già .NET e FFmpeg: si estrae e si avvia `SpeedVision.exe`. Vedi [Installazione](Installazione).

### Due rapporti PDF e pixellatura più leggera

- A ogni esportazione si creano `rapporto.pdf`, con le immagini in chiaro, e `rapporto_anonimizzato.pdf`, con i veicoli pixellati: è quello da condividere.
- La pixellatura usa quadratini più piccoli: targhe e volti restano illeggibili, ma si riconoscono forma e colore del veicolo.
- Il nome del video non compare più nella fascia con il logo.

Vedi [Risultati ed esportazione](Risultati-ed-esportazione) e [Privacy e limiti](Privacy-e-limiti).

### Guida più semplice

- **Data e ora di inizio** in una casella guidata `__/__/____ __:__:__`: si scrivono solo le cifre. Vedi [Video](Video#inizio-della-registrazione).
- **Si passa da soli al passo successivo** quando si conferma la data (o si prosegue senza) e quando le linee tra le corsie sono a posto: niente più «Procedi» in quei passi.
- **Passo Strada nell'ordine giusto**: prima i bordi della carreggiata, poi il numero di corsie, poi le linee tra le corsie. Vedi [Strada](Strada).
- **Video di esempio**: il pulsante «Scarica video di esempio», accanto ad «Apri video», apre la cartella dei video di prova.
- La misura manuale si apre dai risultati, con «Modifica»; non è più un passo della barra in alto.
- Nuova icona del programma; il logo in alto apre il sito.

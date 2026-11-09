🌐 **Italiano** · [English](Whats-new-EN) · [Deutsch](Neuigkeiten-DE) · [Español](Novedades-ES) · [Français](Nouveautes-FR)

# Novità

Le migliorie più recenti, dalla più nuova. Per ognuna c'è il link alla pagina che la spiega.

## Novembre 2026

### Ruote trovate meglio

La ruota anteriore ora è trovata su più veicoli: auto scure, cerchi scuri, veicoli grandi vicini alla camera. Oltre allo pneumatico scuro con il cerchio chiaro, il programma guarda il contorno dello pneumatico sull'asfalto e sceglie la ruota anteriore sull'intera traccia, seguendo quella che si muove con il veicolo. In un video di prova con velocità note la ruota anteriore è ora usata per tutti e 6 i veicoli (prima 4), e un furgone prima misurato a 31 km/h invece di 48 ora risulta a 50. Vedi [Come si calcola la velocità](Come-si-calcola-la-velocita#il-punto-di-riferimento-del-veicolo).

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

🌐 **Italiano** · [English](Privacy-and-limits-EN) · [Deutsch](Datenschutz-und-Grenzen-DE) · [Español](Privacidad-y-limites-ES) · [Français](Confidentialite-et-limites-FR)

# Privacy e limiti

## I tuoi dati restano sul PC

Apertura del video, stabilizzazione, riconoscimento dei veicoli, calcoli ed esportazioni avvengono tutti sul tuo computer. SpeedVision usa internet solo per:

- scaricare una volta il modello YOLOX da GitHub;
- la calibrazione con la mappa, che carica mappe e foto satellitari (OpenStreetMap, Esri) e la ricerca dei luoghi. In quel caso viene inviato ciò che cerchi e la zona che guardi, mai il video.

## Targhe e persone

I video di traffico contengono dati personali: targhe, volti, persone a bordo. In Europa sono tutelati dal GDPR.

- Le immagini in chiaro vanno conservate e condivise con cautela.
- La cartella `immagini` e `rapporto.pdf` sono in chiaro. La cartella `immagini_anonimizzate` e `rapporto_anonimizzato.pdf` mostrano gli stessi fotogrammi con pixellato l'intero riquadro di ogni veicolo tracciato: la forma del veicolo resta riconoscibile, targhe e volti no. Per le misure manuali si copre un'area della grandezza di un'auto attorno al punto indicato.
- Veicoli non tracciati (per esempio parcheggiati), pedoni e targhe fuori da queste zone restano visibili: **controlla le immagini prima di condividerle**.

Informati anche sulle regole per riprendere la via pubblica nel tuo paese.

## Le misure non sono omologate

SpeedVision è uno strumento per conoscere il traffico, per esempio per documentare un problema di velocità nella tua via e parlarne con il Comune. **Non è un autovelox**: le sue misure non hanno valore legale e non possono essere usate per multe o sanzioni.

La precisione dipende soprattutto da:

- la distanza tra le linee, cioè il metodo di [calibrazione](Calibrazione);
- la posizione della telecamera (vedi [Consigli per la ripresa](Consigli-per-la-ripresa));
- la precisione dei riquadri o dei clic su ogni veicolo.

Ogni velocità è accompagnata dalla sua incertezza: vedi [Come si calcola la velocità](Come-si-calcola-la-velocita).

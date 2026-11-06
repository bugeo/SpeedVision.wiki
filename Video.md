# Video

Il primo passo: apri il video da analizzare e controlla che sia letto correttamente.

## Aprire il video

Trascina il file sul riquadro a destra, oppure premi «Apri video» o «Scegli un file…». SpeedVision legge tutti i formati che FFmpeg sa leggere: MP4, MOV, MKV, AVI…, anche l'HEVC degli iPhone e i video a frame rate variabile.

Sopra il video compaiono risoluzione, fotogrammi al secondo, durata, dimensione e codifica.

### Frame rate variabile

Molti telefoni registrano con un frame rate che cambia durante la ripresa. Non è un problema: SpeedVision legge il tempo reale di ciascun fotogramma dal file, invece di calcolarlo dal numero del fotogramma.

## Muoversi nel video

| Azione | Tasto |
|---|---|
| Fotogramma precedente / successivo | ← / → |
| Indietro / avanti di 10 fotogrammi | Maiusc+← / Maiusc+→ |
| Riproduci / pausa | Spazio |
| Inizio / fine del video | Home / Fine |
| Ingrandire | rotellina del mouse |
| Spostare la vista ingrandita | tasto destro trascinando |

## Stabilizzazione

Se il treppiede vibra (vento, mezzi pesanti) l'immagine si sposta e le linee non restano sui riferimenti a terra. La stabilizzazione allinea ogni fotogramma al primo, senza cambiare i tempi dei fotogrammi.

- «Sì, stabilizza» crea una copia stabilizzata del video, usando FFmpeg (filtro vidstab). Richiede la versione completa di FFmpeg, quella installata con `winget install --id Gyan.FFmpeg -e`.
- «Usa l'originale» torna al video non stabilizzato.
- «Salva copia…» salva il video stabilizzato in una cartella a tua scelta.
- «Libera» elimina i video stabilizzati salvati, tranne quello in uso.

Una copia già stabilizzata dello stesso video viene riusata subito. Ai bordi, la parte di inquadratura persa dalla correzione è riempita ripetendo i pixel del bordo.

## Inizio della registrazione

Serve per avere gli orari reali (per esempio 08:30:12) nel CSV, nel PDF e nelle immagini. SpeedVision prova a leggerlo dai metadati del video:

- i video dei telefoni di solito lo contengono; alcuni salvano l'ora di **fine** registrazione, quindi verificalo;
- se manca, puoi scriverlo a mano nel formato `gg/mm/aaaa hh:mm:ss`.

Premi «Conferma la data», oppure «Prosegui senza data»: in quel caso gli orari sono il tempo dall'inizio del video.

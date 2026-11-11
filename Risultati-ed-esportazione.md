🌐 **Italiano** · [English](Results-and-export-EN) · [Deutsch](Ergebnisse-und-Export-DE) · [Español](Resultados-y-exportacion-ES) · [Français](Resultats-et-export-FR)

# Risultati ed esportazione

## La pagina dei risultati

Dall'alto in basso trovi:

1. **Filtro**, chiuso all'inizio: si apre con un clic. Filtra per velocità («Velocità superiore a»), tipo di veicolo (auto, moto, autobus, camion, misure manuali), verso di marcia, corsia e punto di misura («Ruota anteriore» o «Spigolo del riquadro», solo per le misure automatiche). Quando nasconde qualcosa il titolo diventa «Filtro (attivo)». Statistiche, grafico ed esportazione comprendono solo i passaggi mostrati.
2. **Limite di velocità**, 50 km/h se non lo cambi (il programma ricorda l'ultimo valore).
3. **Media, minima e massima** dei passaggi mostrati, e **Multe**: quanti veicoli hanno superato il limite. Il numero è rosso se ce n'è almeno uno.
4. **Grafico** con il numero di passaggi per fasce di 5 km/h, da 0 a 100 km/h; le fasce sopra il limite sono **rosse**. Una colonna «100+» compare solo se serve.
5. Il pulsante di **esportazione**.
6. L'**elenco** di tutti i passaggi; quelli oltre il limite hanno il **bordo rosso**, quelli misurati sulla ruota anteriore hanno l'**icona di una ruota** accanto al numero. Le frecce sopra l'elenco lo ordinano dal primo all'ultimo passaggio (all'inizio), dall'ultimo al primo, per velocità crescente o decrescente.

«Multe» conta i veicoli oltre il limite, ma le misure di SpeedVision non sono omologate e non possono essere usate per sanzioni (vedi [Privacy e limiti](Privacy-e-limiti)).

Selezionando un passaggio compaiono i suoi pulsanti:

- «Ingresso» e «Uscita» mostrano i fotogrammi dell'attraversamento delle linee (per un veicolo scartato senza passaggio, il primo e l'ultimo fotogramma in cui è seguito);
- «Modifica» ne corregge i punti direttamente nell'elenco, con «Annulla modifica» e «Salva modifica»: salvato, il veicolo resta nella sua linguetta finché non lo sposti tu;
- gli altri pulsanti spostano il veicolo tra le linguette (sotto). Nessun veicolo viene cancellato.

I veicoli sono divisi in tre linguette:

- **Corretti**: le misure affidabili; solo queste entrano nelle statistiche, nel grafico, nell'esportazione CSV e nei PDF. «Da correggere» sposta un passaggio nella linguetta seguente.
- **Da correggere**: le misure automatiche in cui la ruota anteriore non è stata seguita bene vicino alle linee A e B (vedi [Come si calcola la velocità](Come-si-calcola-la-velocita#il-punto-di-riferimento-del-veicolo)) e quelle che hai tolto dai corretti. «Sposta in passaggi validi» le riporta tra i corretti, «Elimina» le sposta tra gli scartati.
- **Scartati**: i veicoli seguiti dall'analisi che non hanno un passaggio valido tra le linee (per esempio non le attraversano entrambe, o non le attraversano più dopo un cambio di calibrazione), e quelli eliminati da «Da correggere». Al posto della velocità c'è il motivo. Si correggono con «Modifica» e, se hanno un passaggio valido, si riportano tra i corretti con «Sposta in passaggi validi».

Se la calibrazione con un'auto non è ancora completa, le velocità restano nascoste: la distanza tra le linee è solo provvisoria.

## Esportare

Premi «Esporta CSV, PDF e immagini…» e scegli una cartella. Se è attivo un filtro, il pulsante diventa «Esporta i N passaggi filtrati…».

Viene creata una cartella `<nome del video>_misure_<data e ora>` con:

| File | Contenuto |
|---|---|
| `passaggi.csv` | un passaggio per riga: Id, verso, corsia (con più corsie), orario di ingresso e di uscita, tempo impiegato, velocità |
| `rapporto.pdf` | riepilogo con statistiche e grafico, poi una pagina per veicolo con i dati e le immagini in chiaro |
| `rapporto_anonimizzato.pdf` | lo stesso rapporto con i veicoli pixellati, da usare per condividere |
| `immagini/` | fotogramma di ingresso e di uscita di ogni veicolo, a piena risoluzione, con linee e orario sovrimpresso |
| `immagini_anonimizzate/` | le stesse immagini con i veicoli pixellati |
| `calibrazione.tsacal.json` | la calibrazione usata, riutilizzabile |
| `info.txt` | video, calibrazione, metodo, filtro e avvertenze |

Nomi di file e cartelle, intestazioni del CSV e testi del PDF seguono la lingua dell'interfaccia. Il CSV usa separatore e decimali della lingua: in italiano `;` e la virgola, così si apre direttamente in Excel.

### I rapporti PDF

- **Prima pagina**: logo, video, data di esportazione, inizio della registrazione, distanza tra le linee, metodo di calibrazione, filtro, numero di passaggi, media, minima, massima e grafico.
- **Una pagina per veicolo**: velocità, verso, corsia, orari, tempo impiegato, incertezza, tipo di rilevamento e le immagini di ingresso e di uscita.

I rapporti sono due, identici tranne le immagini: `rapporto.pdf` le ha in chiaro, `rapporto_anonimizzato.pdf` con i veicoli pixellati. Per condividere usa quello anonimizzato.

«Apri la cartella esportata» apre la cartella in Esplora file.

# Come si calcola la velocità

## Il principio

Velocità = distanza tra le linee A e B ÷ tempo impiegato a percorrerla.

La distanza viene dalla [calibrazione](Calibrazione), in metri. Il tempo viene dal video, e qui sta la parte delicata: a 30 fotogrammi al secondo tra un fotogramma e l'altro passano 33 millisecondi, e a 50 km/h un'auto percorre quasi mezzo metro.

## Tempi reali dei fotogrammi

Ogni fotogramma ha il suo timestamp letto dal file, non calcolato come «numero del fotogramma ÷ fotogrammi al secondo». Così le misure restano corrette anche con i video a frame rate variabile dei telefoni.

## L'istante di attraversamento

Per ciascuna linea:

1. si trova la coppia di fotogrammi a cavallo dell'attraversamento: prima il veicolo è da una parte della linea, dopo dall'altra;
2. dalla distanza in pixel del punto di riferimento dalla linea, prima e dopo, si ricava in quale frazione dell'intervallo è avvenuto l'attraversamento (interpolazione);
3. con più punti attorno alla linea si usa una retta di regressione, che riduce il rumore dei clic o del riquadro.

Se il veicolo compare già oltre la prima linea, l'istante viene ricostruito all'indietro solo se mancano al massimo 120 ms; altrimenti il passaggio viene scartato.

Le distanze in pixel servono solo a interpolare nel tempo: la scala in metri viene sempre dalla calibrazione, quindi la prospettiva non introduce errori in questo calcolo.

## Il punto di riferimento del veicolo

Nell'analisi automatica il punto è uno **spigolo in basso del riquadro**, quello sul davanti del veicolo: il destro per chi va da sinistra a destra, il sinistro per chi va da destra a sinistra. È lo spigolo che taglia per primo le linee, e si usa lo stesso per l'ingresso e per l'uscita.

Nella misura manuale il punto lo scegli tu: conta che sia sempre lo stesso.

## L'incertezza

Ogni velocità riporta un'incertezza in km/h, che combina quelle dei due istanti di attraversamento. Non comprende l'errore sulla distanza tra le linee, che dipende dal metodo di calibrazione e vale allo stesso modo per tutti i passaggi.

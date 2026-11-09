🌐 **Italiano** · [English](How-speed-is-calculated-EN) · [Deutsch](Geschwindigkeitsberechnung-DE) · [Español](Calculo-de-la-velocidad-ES) · [Français](Calcul-de-la-vitesse-FR)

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

Nell'analisi automatica il punto preferito è quello in cui la **ruota anteriore tocca l'asfalto**.

- Sta sul piano della strada, come le linee A e B: non c'è errore di parallasse.
- È sempre lo stesso punto del veicolo. Lo spigolo del riquadro invece è il paraurti, sollevato da terra, e il bordo del riquadro cambia mentre il veicolo passa: prima si vede il muso, poi la fiancata. Nelle prove su video reali questo spostava la velocità di alcuni punti percentuali.

SpeedVision cerca le ruote nella parte bassa del riquadro di ogni veicolo: un disco con lo pneumatico scuro e il cerchio più chiaro, che tocca il fondo del riquadro. Il centro è trovato con precisione inferiore al pixel anche quando la ruota è mossa. La ruota anteriore si usa solo se è trovata nella maggior parte dei fotogrammi e sempre alla stessa distanza dal muso; le «ruote» fuori posto (ombre, ruote coperte) vengono scartate.

Nei risultati, di partenza, compaiono **solo i veicoli con la ruota seguita bene** vicino alle linee A e B: attorno a ciascuna linea servono almeno due fotogrammi con la ruota per parte (si cambia in «Impostazioni», «Misura con la ruota»), senza buchi, e posizioni che avanzano in modo regolare. Un salto vuol dire che in quei fotogrammi è stata presa un'altra cosa (la ruota posteriore, un'ombra, una striscia) e la velocità non sarebbe affidabile. Gli altri veicoli non sono mostrati e un avviso dice quanti sono; spegnendo l'interruttore «Solo veicoli con la ruota seguita bene» compaiono anche loro, misurati come descritto sotto. Nelle riprese dall'alto le ruote non si vedono: lì l'interruttore va spento.

Quando la ruota non è affidabile (veicolo lontano o coperto da un altro, buio, ripresa di fronte), il punto è lo **spigolo in basso del riquadro** sul davanti del veicolo: il destro per chi va da sinistra a destra, il sinistro per chi va da destra a sinistra.

Nei risultati, nel PDF e in `info.txt` è indicato per ogni passaggio quale punto è stato usato («ruota anteriore» o «spigolo del riquadro»). Il punto è lo stesso per l'ingresso e per l'uscita.

Nella misura manuale il punto lo scegli tu: conta che sia sempre lo stesso.

## L'incertezza

Ogni velocità riporta un'incertezza in km/h, che combina quelle dei due istanti di attraversamento. Non comprende l'errore sulla distanza tra le linee, che dipende dal metodo di calibrazione e vale allo stesso modo per tutti i passaggi.

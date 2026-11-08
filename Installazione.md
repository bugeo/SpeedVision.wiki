🌐 **Italiano** · [English](Installation-EN) · [Deutsch](Installation-DE) · [Español](Instalacion-ES) · [Français](Installation-FR)

# Installazione

## Cosa serve

- Windows 10 o 11 a 64 bit.
- Nient'altro da installare: lo zip contiene il programma con .NET e FFmpeg, che serve per leggere i video.
- Per la sola calibrazione con la mappa serve **Microsoft Edge WebView2**, già presente in Windows 11 e nei Windows 10 aggiornati.

Non serve una scheda grafica: se c'è, il programma prova a usarla per l'analisi automatica, altrimenti usa il processore.

## Installare SpeedVision

1. Apri la pagina [Releases](https://github.com/bugeo/SpeedVision/releases) e scarica lo zip dell'ultima versione (`SpeedVision-vX.Y.Z-win-x64.zip`, circa 150 MB).
2. Clic destro sullo zip, **«Estrai tutto»**, e scegli una cartella, per esempio `Documenti\SpeedVision`. Non avviare il programma da dentro lo zip senza estrarlo: non troverebbe FFmpeg.
3. Avvia `SpeedVision.exe` dalla cartella estratta.

Se Windows mostra «Windows ha protetto il PC», premi «Ulteriori informazioni» e poi «Esegui comunque»: succede ai programmi scaricati da internet che non sono ancora firmati digitalmente.

Nella cartella estratta, accanto a `SpeedVision.exe`, ci sono:

- `ffmpeg\`: FFmpeg (`ffmpeg.exe` e `ffprobe.exe`), con licenza e provenienza;
- `Map\`: la pagina della mappa per la calibrazione;
- `veicoli_riferimento.csv`: l'elenco delle auto per la calibrazione con un veicolo noto.

Per aggiornare SpeedVision estrai la nuova versione al posto della vecchia: impostazioni e modelli scaricati restano.

## Se il programma dice «Serve FFmpeg»

Succede solo se manca la cartella `ffmpeg` accanto a `SpeedVision.exe`, per esempio se hai copiato solo l'eseguibile. Estrai di nuovo lo zip completo. In alternativa puoi installare FFmpeg da PowerShell con `winget install --id Gyan.FFmpeg -e`, oppure indicare dove si trova con «Indica dove si trova ffmpeg.exe…».

## Il modello per il riconoscimento dei veicoli

La prima volta che usi l'[analisi automatica](Analisi-veicoli) il programma scarica il modello YOLOX scelto, una sola volta, da GitHub. Il file viene controllato (SHA-256) e salvato in:

```
%LocalAppData%\TrafficSpeedAnalyzer\models
```

Su un PC senza internet puoi copiare lì il modello a mano.

## Lingua

L'interfaccia è in italiano, inglese, francese, tedesco e spagnolo. All'avvio segue la lingua di Windows; puoi cambiarla da «Impostazioni», in alto a destra. Anche le esportazioni (nomi dei file, CSV, PDF) sono nella lingua scelta.

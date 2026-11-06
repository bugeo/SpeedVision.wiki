# Installazione

## Cosa serve

- Windows 10 o 11 a 64 bit.
- **FFmpeg**, gratuito: SpeedVision lo usa per leggere i video e il tempo esatto di ogni fotogramma.
- **Microsoft Edge WebView2**, solo per la calibrazione con la mappa. In Windows 11 è già presente.

Non serve una scheda grafica: se c'è, il programma prova a usarla per l'analisi automatica, altrimenti usa il processore.

## Installare SpeedVision

1. Apri la pagina [Releases](https://github.com/bugeo/SpeedVision/releases) e scarica lo zip dell'ultima versione (`SpeedVision-vX.Y.Z-win-x64.zip`).
2. Estrai lo zip in una cartella a tua scelta, per esempio `Documenti\SpeedVision`.
3. Avvia `SpeedVision.exe`.

La versione nello zip è autonoma: non richiede di installare .NET.

## Installare FFmpeg

Apri PowerShell o il Terminale e scrivi:

```
winget install --id Gyan.FFmpeg -e
```

Poi chiudi e riapri SpeedVision. Se FFmpeg manca, il programma lo segnala all'apertura e mostra lo stesso comando, con il pulsante «Copia».

In alternativa puoi copiare `ffmpeg.exe` e `ffprobe.exe` in una cartella `ffmpeg` accanto a `SpeedVision.exe`, oppure indicare dove si trova `ffmpeg.exe` con «Indica dove si trova ffmpeg.exe…».

## Il modello per il riconoscimento dei veicoli

La prima volta che usi l'[analisi automatica](Analisi-veicoli) il programma scarica il modello YOLOX scelto, una sola volta, da GitHub. Il file viene controllato (SHA-256) e salvato in:

```
%LocalAppData%\TrafficSpeedAnalyzer\models
```

Su un PC senza internet puoi copiare lì il modello a mano.

## Lingua

L'interfaccia è in italiano, inglese, francese, tedesco e spagnolo. All'avvio segue la lingua di Windows; puoi cambiarla dal menu in alto a destra. Anche le esportazioni (nomi dei file, CSV, PDF) sono nella lingua scelta.

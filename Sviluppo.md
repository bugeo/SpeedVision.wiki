# Sviluppo

SpeedVision è scritto in C# con WPF su .NET 10. È software libero con licenza [MIT](https://github.com/bugeo/SpeedVision/blob/main/LICENSE): segnalazioni e proposte sono benvenute nelle [Issues](https://github.com/bugeo/SpeedVision/issues), le modifiche nelle pull request.

## Compilare e provare

Serve l'[SDK .NET 10](https://dotnet.microsoft.com/download) e, per i test video, FFmpeg.

```
git clone https://github.com/bugeo/SpeedVision.git
cd SpeedVision
dotnet build SpeedVision.sln -c Release
dotnet test SpeedVision.sln -c Release
dotnet run --project src/TrafficSpeedAnalyzer.App -c Release
```

Sotto Windows, `scripts\ci.cmd` compila ed esegue i test scrivendo tutto in `ci-log.txt`. Chiudi SpeedVision prima di compilare: i file in uso bloccano la compilazione.

- I test video generano piccoli filmati con FFmpeg e controllano che ogni fotogramma letto sia esattamente quello richiesto; senza FFmpeg vengono saltati.
- I test di rilevamento scaricano il modello YOLOX-S la prima volta.

## Struttura

```
src/
  TrafficSpeedAnalyzer.Core       calcoli: geometria, calibrazione, attraversamenti, velocità,
                                  esportazione CSV e PDF, traduzioni
  TrafficSpeedAnalyzer.Video      FFmpeg/FFprobe: metadati, indice dei fotogrammi, lettura esatta,
                                  stabilizzazione
  TrafficSpeedAnalyzer.Detection  YOLOX con ONNX Runtime, gestione dei modelli, pipeline di analisi
  TrafficSpeedAnalyzer.App        interfaccia WPF (WPF-UI), MVVM con CommunityToolkit.Mvvm
tests/
  TrafficSpeedAnalyzer.Core.Tests       traiettorie sintetiche a velocità nota, tracker, PDF, traduzioni
  TrafficSpeedAnalyzer.Video.Tests      parsing e video generati con contenuto noto
  TrafficSpeedAnalyzer.Detection.Tests  modello reale su video a velocità nota
docs/                                   sito del progetto (GitHub Pages)
```

`Core` non dipende da WPF: i calcoli si provano senza interfaccia.

## Compilazione automatica e versioni

Il workflow `.github/workflows/build.yml` compila ed esegue i test su Windows a ogni invio e a ogni pull request.

Per pubblicare una versione crea un'etichetta `vX.Y.Z` (per esempio da Releases → Draft a new release): il workflow esegue `scripts/package-release.ps1`, che prepara lo zip autonomo per Windows (eseguibile con .NET incluso e FFmpeg nella cartella `ffmpeg`, scaricato da una versione fissa e verificato con SHA-256) e lo allega alla release. Per creare lo stesso zip in locale usa `scripts\package-release.ps1` (`scripts\publish.ps1` invece include l'FFmpeg installato sul PC); per cambiare la versione di FFmpeg modifica versione e SHA-256 in testa a `package-release.ps1`.

## Traduzioni

L'interfaccia è in italiano, inglese, francese, tedesco e spagnolo.

- Nel codice i testi sono in italiano: `Loc.T("testo")` per un testo fisso, `Loc.S($"testo {valore}")` per un testo con valori. Nello XAML: `{loc:Tr 'testo'}`.
- Le traduzioni sono in `src/TrafficSpeedAnalyzer.Core/Localization/strings_xx.json`, con la frase italiana come chiave:

```json
"Velocità (km/h)": "Speed (km/h)",
"Veicolo {0}": "Vehicle {0}"
```

- I segnaposto `{0}`, `{1:0.0}` devono restare uguali nella traduzione.
- Un testo senza traduzione appare in italiano.

Per aggiungere una lingua: crea `strings_xx.json` e aggiungi la lingua all'elenco `Loc.Languages` in `Loc.cs`, con il nome e la cultura per numeri e date.

## Elenco delle auto di riferimento

`src/TrafficSpeedAnalyzer.Core/Calibration/veicoli_riferimento.csv` contiene le auto per la calibrazione con un veicolo noto: marca, modello, generazione, anni, lunghezza e passo in millimetri, tipo. Il file è separato da `;` ed è letto all'avvio; le righe non valide vengono ignorate e annotate nel registro. Aggiunte e correzioni, con la fonte delle misure, sono molto utili.

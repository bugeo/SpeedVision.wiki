🌐 **Italiano** · [English](Development-EN) · [Deutsch](Entwicklung-DE) · [Español](Desarrollo-ES) · [Français](Developpement-FR)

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

La nuova interfaccia multipiattaforma (Avalonia), ancora in sviluppo, si avvia con `dotnet run --project src/TrafficSpeedAnalyzer.Desktop -c Release`; i suoi test salvano una schermata per ogni passo nella cartella `screenshots` accanto ai test.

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
  TrafficSpeedAnalyzer.Detection  YOLOX con ONNX Runtime (DirectML su Windows, CoreML su Mac), gestione dei modelli, pipeline di analisi
  TrafficSpeedAnalyzer.Presentation  view model (MVVM con CommunityToolkit.Mvvm), esportazioni, immagini
                                  con SkiaSharp: senza WPF, comune a Windows, Mac e Linux
  TrafficSpeedAnalyzer.App        interfaccia WPF (WPF-UI) per Windows
  TrafficSpeedAnalyzer.Desktop    interfaccia multipiattaforma (Avalonia) per Windows, Mac e Linux: in sviluppo
tests/
  TrafficSpeedAnalyzer.Core.Tests       traiettorie sintetiche a velocità nota, tracker, PDF, traduzioni
  TrafficSpeedAnalyzer.Video.Tests      parsing e video generati con contenuto noto
  TrafficSpeedAnalyzer.Detection.Tests  modello reale su video a velocità nota
  TrafficSpeedAnalyzer.Presentation.Tests  view model senza interfaccia: misura manuale, domande, immagini esportate
  TrafficSpeedAnalyzer.Desktop.Tests  finestra vera senza schermo: guida passo passo, linee disegnate col mouse, velocità attese, schermate
docs/                                   sito del progetto (GitHub Pages)
```

`Core` non dipende da WPF: i calcoli si provano senza interfaccia.

## Compilazione automatica e versioni

Il workflow `.github/workflows/build.yml` compila ed esegue i test su Windows a ogni invio e a ogni pull request. Prova anche su un Mac con chip Apple (`macos-15`): compila FFmpeg con `scripts/build-ffmpeg-macos.sh` (x264 e vidstab, sorgenti fissati a commit precisi) ed esegue i test di calcolo, video, rilevamento e view model. Il rilevamento usa CoreML, accettato solo se dà gli stessi veicoli della CPU.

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

Anche il wiki è multilingua: le pagine italiane sono nella cartella `wiki`, le traduzioni in `wiki/en`, `wiki/de`, `wiki/es` e `wiki/fr`. Quando cambi una pagina italiana, aggiorna anche le sue traduzioni; la barra delle lingue in cima a ogni pagina porta alla stessa pagina nelle altre lingue.

## Elenco delle auto di riferimento

`src/TrafficSpeedAnalyzer.Core/Calibration/veicoli_riferimento.csv` contiene le auto per la calibrazione con un veicolo noto: marca, modello, generazione, anni, lunghezza e passo in millimetri, tipo. Il file è separato da `;` ed è letto all'avvio; le righe non valide vengono ignorate e annotate nel registro. Aggiunte e correzioni, con la fonte delle misure, sono molto utili.

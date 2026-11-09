🌐 [Italiano](Sviluppo) · **English** · [Deutsch](Entwicklung-DE) · [Español](Desarrollo-ES) · [Français](Developpement-FR)

# Development

SpeedVision is written in C# with WPF on .NET 10. It is free software under the [MIT](https://github.com/bugeo/SpeedVision/blob/main/LICENSE) licence: reports and suggestions are welcome in the [Issues](https://github.com/bugeo/SpeedVision/issues), changes in pull requests.

## Building and testing

You need the [.NET 10 SDK](https://dotnet.microsoft.com/download) and, for the video tests, FFmpeg.

```
git clone https://github.com/bugeo/SpeedVision.git
cd SpeedVision
dotnet build SpeedVision.sln -c Release
dotnet test SpeedVision.sln -c Release
dotnet run --project src/TrafficSpeedAnalyzer.App -c Release
```

The new cross-platform interface (Avalonia), still in development, starts with `dotnet run --project src/TrafficSpeedAnalyzer.Desktop -c Release`; its tests save a screenshot of every step in the `screenshots` folder next to the tests.

On Windows, `scripts\ci.cmd` builds and runs the tests, writing everything to `ci-log.txt`. Close SpeedVision before building: files in use block the build.

- The video tests generate small clips with FFmpeg and check that every frame read is exactly the one requested; without FFmpeg they are skipped.
- The detection tests download the YOLOX-S model the first time.

## Structure

```
src/
  TrafficSpeedAnalyzer.Core       calculations: geometry, calibration, crossings, speeds,
                                  CSV and PDF export, translations
  TrafficSpeedAnalyzer.Video      FFmpeg/FFprobe: metadata, frame index, exact reading,
                                  stabilisation
  TrafficSpeedAnalyzer.Detection  YOLOX with ONNX Runtime (DirectML on Windows, CoreML on Mac), model management, analysis pipeline
  TrafficSpeedAnalyzer.Presentation  view models (MVVM with CommunityToolkit.Mvvm), exports, images
                                  with SkiaSharp: no WPF, shared by Windows, Mac and Linux
  TrafficSpeedAnalyzer.App        WPF interface (WPF-UI) for Windows
  TrafficSpeedAnalyzer.Desktop    cross-platform interface (Avalonia) for Windows, Mac and Linux: in development
tests/
  TrafficSpeedAnalyzer.Core.Tests       synthetic trajectories at known speed, tracker, PDF, translations
  TrafficSpeedAnalyzer.Video.Tests      parsing and generated videos with known content
  TrafficSpeedAnalyzer.Detection.Tests  real model on videos at known speed
  TrafficSpeedAnalyzer.Presentation.Tests  view models without an interface: manual measurement, questions, exported images
  TrafficSpeedAnalyzer.Desktop.Tests  real window without a screen: step-by-step guide, lines drawn with the mouse, expected speeds, screenshots
docs/                                   project website (GitHub Pages)
```

`Core` does not depend on WPF: the calculations can be tested without the interface.

## Automatic build and versions

The `.github/workflows/build.yml` workflow builds and runs the tests on Windows on every push and every pull request. It also tests on an Apple silicon Mac (`macos-15`): it builds FFmpeg with `scripts/build-ffmpeg-macos.sh` (x264 and vidstab, sources pinned to exact commits) and runs the calculation, video, detection and view model tests. Detection uses CoreML, accepted only if it finds the same vehicles as the CPU.

To publish a version, create a `vX.Y.Z` tag (for example from Releases → Draft a new release): the workflow runs `scripts/package-release.ps1`, which prepares the self-contained Windows zip (executable with .NET included and FFmpeg in the `ffmpeg` folder, downloaded from a fixed version and verified with SHA-256) and attaches it to the release. To create the same zip locally use `scripts\package-release.ps1` (`scripts\publish.ps1` instead includes the FFmpeg installed on the PC); to change the FFmpeg version, edit the version and SHA-256 at the top of `package-release.ps1`.

## Translations

The interface is available in Italian, English, French, German and Spanish.

- In the code, texts are written in Italian: `Loc.T("text")` for a fixed text, `Loc.S($"text {value}")` for a text with values. In XAML: `{loc:Tr 'text'}`.
- Translations are in `src/TrafficSpeedAnalyzer.Core/Localization/strings_xx.json`, with the Italian sentence as the key:

```json
"Velocità (km/h)": "Speed (km/h)",
"Veicolo {0}": "Vehicle {0}"
```

- Placeholders such as `{0}` and `{1:0.0}` must stay the same in the translation.
- A text without a translation appears in Italian.

To add a language: create `strings_xx.json` and add the language to the `Loc.Languages` list in `Loc.cs`, with its name and the culture for numbers and dates.

The wiki is also multilingual: the Italian pages are in the `wiki` folder, the translations in `wiki/en`, `wiki/de`, `wiki/es` and `wiki/fr`.

## Reference car list

`src/TrafficSpeedAnalyzer.Core/Calibration/veicoli_riferimento.csv` contains the cars for calibration with a known vehicle: make, model, generation, years, length and wheelbase in millimetres, type. The file is separated by `;` and read at startup; invalid rows are ignored and noted in the log. Additions and corrections, with the source of the measurements, are very welcome.

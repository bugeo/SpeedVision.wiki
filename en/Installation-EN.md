🌐 [Italiano](Installazione) · **English** · [Deutsch](Installation-DE) · [Español](Instalacion-ES) · [Français](Installation-FR)

# Installation

## What you need

- Windows 10 or 11, 64-bit.
- Nothing else to install: the zip contains the program with .NET and FFmpeg, which is used to read the videos.
- Only for calibration with the map you need **Microsoft Edge WebView2**, already included in Windows 11 and in up-to-date Windows 10.

You don't need a graphics card: if there is one, the program tries to use it for the automatic analysis, otherwise it uses the processor.

## Installing SpeedVision

1. Open the [Releases](https://github.com/bugeo/SpeedVision/releases) page and download the zip of the latest version (`SpeedVision-vX.Y.Z-win-x64.zip`, about 150 MB).
2. Right-click the zip, choose **«Extract All»** and pick a folder, for example `Documents\SpeedVision`. Don't start the program from inside the zip without extracting it: it would not find FFmpeg.
3. Start `SpeedVision.exe` from the extracted folder.

If Windows shows «Windows protected your PC», click «More info» and then «Run anyway»: this happens with programs downloaded from the internet that are not yet digitally signed.

In the extracted folder, next to `SpeedVision.exe`, you will find:

- `ffmpeg\`: FFmpeg (`ffmpeg.exe` and `ffprobe.exe`), with its licence and origin;
- `Map\`: the map page used for calibration;
- `veicoli_riferimento.csv`: the list of cars for calibration with a known vehicle.

To update SpeedVision, extract the new version over the old one: settings and downloaded models are kept.

## If the program says «FFmpeg is needed»

This only happens if the `ffmpeg` folder next to `SpeedVision.exe` is missing, for example if you copied only the executable. Extract the full zip again. Alternatively you can install FFmpeg from PowerShell with `winget install --id Gyan.FFmpeg -e`, or show the program where it is with «Show where ffmpeg.exe is…».

## The vehicle detection model

The first time you use the [automatic analysis](Vehicle-analysis-EN) the program downloads the chosen YOLOX model, only once, from GitHub. The file is checked (SHA-256) and saved in:

```
%LocalAppData%\TrafficSpeedAnalyzer\models
```

On a PC without internet you can copy the model there by hand.

## Language

The interface is available in Italian, English, French, German and Spanish. At startup it follows the Windows language; you can change it in «Settings», at the top right. Exports (file names, CSV, PDF) are also in the chosen language.

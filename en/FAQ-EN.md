🌐 [Italiano](Domande-frequenti) · **English** · [Deutsch](Haeufige-Fragen-DE) · [Español](Preguntas-frecuentes-ES) · [Français](Questions-frequentes-FR)

# FAQ

## At startup I get «You must install .NET Desktop Runtime»

This does not happen with the version downloaded from [Releases](https://github.com/bugeo/SpeedVision/releases), because it already includes .NET. If you built the program yourself, the build usually stopped halfway because SpeedVision was open: close all SpeedVision windows (check Task Manager too) and build again.

## «FFmpeg is needed to read videos»

The program can't find the `ffmpeg` folder next to `SpeedVision.exe`: usually because it was started from inside the zip without extracting it, or only the executable was copied. Extract the full zip with «Extract All» and start `SpeedVision.exe` from the extracted folder. See [Installation](Installation-EN#if-the-program-says-ffmpeg-is-needed).

## Stabilisation is not available

The program is using another FFmpeg, installed on the PC, which does not include the vidstab filter or the H.264 encoder. This does not happen with the version in the zip. If you use your own FFmpeg, install the full version with `winget install --id Gyan.FFmpeg -e`.

## The analysis message says «CPU (the graphics card gave invalid results)»

On some PCs the graphics card returns wrong results without reporting any error. SpeedVision checks this before every analysis and in that case uses the processor: the results are correct, just slower.

## The analysis is slow

- Turn on «Skip sections without motion».
- Use the Balanced (YOLOX-Tiny) or Fast (YOLOX-Nano) model.
- With «Speed test» you see how long it will take before starting the full analysis.

See [Vehicle analysis](Vehicle-analysis-EN).

## The speeds are hidden («–»)

You are calibrating with a car and the calibration is not complete yet: the distance between the lines is only provisional. Recognise a car in the [Calibration](Calibration-EN#with-a-car-i-recognise) step.

## «No vehicle crosses lines A and B»

The analysis or the calibration is missing, or the tracked vehicles don't cross both lines. Check that the lines are within the section where vehicles are fully visible.

## The map doesn't open

Calibration with the map requires Microsoft Edge WebView2 (already included in Windows 11) and an internet connection. If the program reports that the map files are missing, reinstall it.

## My car model is not in the list

Type the length of the car in metres and press «Use this length». You can also add it to the `veicoli_riferimento.csv` file next to `SpeedVision.exe`, and suggest it for everyone with an [issue](https://github.com/bugeo/SpeedVision/issues).

## Does it work on Mac or Linux?

No, SpeedVision is a Windows program.

## Where do I find the error log?

Press «Settings» at the top right and then «Open the log», or open:

```
%LocalAppData%\TrafficSpeedAnalyzer\logs\app.log
```

Attach it when you open an [issue](https://github.com/bugeo/SpeedVision/issues).

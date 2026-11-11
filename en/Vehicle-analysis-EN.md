🌐 [Italiano](Analisi-veicoli) · **English** · [Deutsch](Fahrzeuganalyse-DE) · [Español](Analisis-de-vehiculos-ES) · [Français](Analyse-des-vehicules-FR)

# Vehicle analysis

Press «Analyse all»: the program finds the vehicles in every frame and follows them through the video. Speeds are not calculated yet: that needs lines A and B, which you will place in [Calibration](Calibration-EN).

## How it works

- Detection uses the **YOLOX** models (Megvii) with ONNX Runtime, on your PC.
- A tracker (ByteTrack) links the boxes of the same vehicle from one frame to the next.
- In each box the program looks for the wheels: the point where the front wheel touches the road is the most precise reference for the measurement (see [How speed is calculated](How-speed-is-calculated-EN#the-vehicles-reference-point)).
- Tracks that are too short, tracks outside the road and boxes cut off by the edge of the image are discarded.

## Model

Model, acceleration and options are chosen in the «Settings» window, at the top right; they cannot be changed during the analysis. The default model is YOLOX-S.

| Model | When to use it |
|---|---|
| Accurate (YOLOX-S) | recommended |
| Balanced (YOLOX-Tiny) | slow PCs |
| Fast (YOLOX-Nano) | very slow PCs; more vehicles missed |

The first time, press «Download the model»: it is downloaded only once, from GitHub. Videos are not sent.

## Acceleration

If the PC has a compatible graphics card, SpeedVision tries to use it (DirectML). First it checks that it gives the same results as the processor on a test image: on some PCs the graphics card returns wrong results without reporting any error. In that case it uses the processor and says so in the final message.

«Speed test» measures how many milliseconds each frame takes on this PC and estimates how long the full analysis will take.

## Options

- **Skip sections without motion**: the model is not run while the road is empty. This makes the analysis much faster on long videos.
- **Minimum confidence to track a vehicle**: higher means fewer false vehicles but some vehicles missed. The recommended value is 0.50.

## Starting and stopping

- «Analyse all» analyses the video from the start.
- «From the current frame» starts from the frame shown and goes to the end.
- «Stop» stops the analysis; the vehicles found so far are kept.

If you run the analysis again when there are already automatic results, the program asks what to do: «Yes» deletes the previous automatic passages, «No» keeps them and adds the new ones.

At the end, a message reports the vehicles tracked, the time taken, the analysis speed in frames per second and the discarded tracks.

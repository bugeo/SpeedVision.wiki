🌐 [Italiano](Calibrazione) · **English** · [Deutsch](Kalibrierung-DE) · [Español](Calibracion-ES) · [Français](Etalonnage-FR)

# Calibration

Calibration tells the program **where** to measure (lines A and B) and **how far apart** they are (in metres). Every speed's precision depends on it: a 5% error in the distance becomes a 5% error in all speeds.

Choose the method in «How to calibrate». The green box always shows the next step.

| Method | What you need | Precision |
|---|---|---|
| Two references measured on site | going on site with a tape measure | the best |
| Two ground references and vanishing point | two marks on the ground at a known distance, strong perspective | good |
| A car I recognise | a car of a known model filmed in full | good, about ±2–5% |

The distance between the lines can also be detected on the map, without going on site: see [Distance detected on the map](#distance-detected-on-the-map).

## With two references measured on site

1. Choose two clearly visible marks on the ground along the road: the start of a road marking, a manhole cover, a joint in the asphalt.
2. Measure on site, with a tape measure or measuring wheel, their distance along the direction of travel.
3. Press «Draw» next to «Line A» and draw the line on the first mark, across the road; do the same for «Line B».
4. Type the distance in metres.

Drag the ends or the whole line to correct it. Zoom with the mouse wheel, move the view with the right button. «Swap A and B» swaps the lines; «Start over» deletes them.

## With two ground references and vanishing point

For shots in perspective, when the road runs away from the camera.

1. Click **reference A** on the video: a mark on the ground near the road.
2. Click **reference B**: another mark on the ground along the road, whose distance from A you have measured.
3. Move the mouse to choose the **vanishing point**: the two dashed lines starting from the references must follow the lines across the road (pedestrian crossings, joints, kerb edges). The white guide lines help you check the perspective. Click. The point can also lie above the image.
4. Type the measured distance between A and B.

«Place the points again» starts over.

## With a car I recognise

Use a car of known length as a ruler. You need to have done the [vehicle analysis](Vehicle-analysis-EN) first.

1. The program suggests a car that passed in the **closest lane**. Look up its make and model and press «This is it». If you can't find the model but know its length, type it in metres and press «Use this length». If you don't recognise it, «I don't know» moves on to the next car.
2. Lines A and B are placed in front of and behind the car, pivoting on its two bottom corners.
3. With more than one lane, the program then suggests a car in the **farthest lane**. It does not add more lines: from its size it works out how much to tilt A and B towards the vanishing point, so the distance between the lines is the same in all lanes. You can also press «Skip: this is fine».

After each confirmation a «Car lane 1» box (or one for the far lane) appears, with the length used and an «Edit» button.

The list of models is the file `veicoli_riferimento.csv` next to `SpeedVision.exe`: you can open it with Excel and add the missing cars (make, model, generation, years, length and wheelbase in millimetres, type).

The scale uncertainty, about ±2–5%, depends on how precise the vehicle box is and on the trim (bumpers, tow bars). It works well with the camera perpendicular to the road.

## Distance detected on the map

If you can't measure on site but the place is recognisable from above, press «Detect on map» in the «Distance between the lines» box. It works with the first two methods, once lines A and B are drawn.

1. The map opens at the GPS position stored in the video; otherwise search for the street or place.
2. Zoom in until you see the details of the road. With «Satellite» you see markings, manhole covers and kerbs.
3. Click where line A meets the edge of the road, then where line B meets **the same** edge. You can drag the points to correct them.
4. Press «Use this distance»: the distance appears in the box, where you can still correct it.

The window shows how precise the clicks are at the current zoom level: zoom in further for a more precise measurement. If you move the lines after the measurement, the program asks you to measure again. The map and search use the internet (OpenStreetMap, Esri imagery); the video stays on the PC. Microsoft Edge WebView2 is required.

## Saving and reusing a calibration

«Save» creates a `.tsacal.json` file with the lines and the distance. With «Load…» you reuse it for other videos filmed from the same position. If the new video has different proportions, the program warns that the lines might not match.

Press «Next» to calculate the speeds.

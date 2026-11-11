🌐 [Italiano](Come-si-calcola-la-velocita) · **English** · [Deutsch](Geschwindigkeitsberechnung-DE) · [Español](Calculo-de-la-velocidad-ES) · [Français](Calcul-de-la-vitesse-FR)

# How speed is calculated

## The principle

Speed = distance between lines A and B ÷ time taken to cover it.

The distance comes from the [calibration](Calibration-EN), in metres. The time comes from the video, and this is the delicate part: at 30 frames per second, 33 milliseconds pass between one frame and the next, and at 50 km/h a car covers almost half a metre.

## Real frame times

Each frame has its own timestamp read from the file, not calculated as «frame number ÷ frames per second». This way the measurements stay correct even with variable frame rate videos from phones.

## The crossing instant

For each line:

1. the program finds the pair of frames on either side of the crossing: before, the vehicle is on one side of the line, after, on the other;
2. from the distance in pixels of the reference point from the line, before and after, it works out at what fraction of the interval the crossing happened (interpolation);
3. with more points around the line it uses a regression line, which reduces the noise of clicks or of the box.

If the vehicle already appears beyond the first line, the instant is reconstructed backwards only if at most 120 ms are missing; otherwise the passage is discarded.

Distances in pixels are only used to interpolate in time: the scale in metres always comes from the calibration, so perspective does not introduce errors in this calculation.

## The vehicle's reference point

In the automatic analysis the preferred point is where the **front wheel touches the road**.

- It lies on the road surface, like lines A and B: there is no parallax error.
- It is always the same point of the vehicle. The corner of the box, on the other hand, is the bumper, which is above the ground, and the edge of the box changes as the vehicle passes: first you see the front, then the side. In tests on real videos this shifted the speed by a few percent.

SpeedVision finds the wheels in the lower part of each vehicle's box with one of two methods, chosen in «Settings», «Measuring with the wheel», «How to find the wheels»:

- **Neural network** (default): a small neural network, included in the program and run on your computer, directly gives the point where each wheel touches the asphalt. It was trained on synthetic frames, where the exact points are known, and on real cars marked by hand. It also works with dark cars, shadows, reflections and barely visible rims. On a synthetic test video the network had not seen during training, the average speed error went from 1.8% to 0.3%; on another the accuracy is similar to the classic method, but twice as many vehicles are measured with the wheel.
- **Tyre circles** (classic method, the one of earlier versions): looks for a disc with a dark tyre and a lighter rim, touching the bottom of the box; the ground point is the centre plus the radius.

The method applies from the next analysis: to compare the two, run the analysis again after changing it. Either way, the front wheel is used only if it is found in most frames and always at the same distance from the front of the vehicle; «wheels» in the wrong place (shadows, hidden wheels) are discarded.

Only vehicles whose wheel was tracked well near lines A and B end up among the **correct passages**: around each line there must be at least two frames with the wheel on each side (you can change this in «Settings», «Measuring on the wheel»), with no gaps, and positions that move forward smoothly. A jump means something else was picked up in those frames (the rear wheel, a shadow, a road marking) and the speed would not be reliable. The other vehicles go to **to correct**, together with those measured on the box corner described below: they are not exported until you bring them back among the correct ones yourself (see [Results and export](Results-and-export-EN)). In footage filmed from above the wheels cannot be seen and every vehicle ends up there.

When the wheel is not reliable (vehicle far away or hidden by another, darkness, vehicle filmed head-on), the point is the **bottom corner of the box** at the front of the vehicle: the right one for vehicles going from left to right, the left one for vehicles going from right to left.

The results, the PDF and `info.txt` state for each passage which point was used («front wheel» or «box corner»). The point is the same for entry and exit.

In the manual measurement you choose the point yourself: what matters is that it is always the same.

## Uncertainty

Each speed comes with an uncertainty in km/h, which combines those of the two crossing instants. It does not include the error in the distance between the lines, which depends on the calibration method and applies equally to all passages.

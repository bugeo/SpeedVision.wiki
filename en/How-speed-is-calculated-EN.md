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

SpeedVision looks for the wheels in the lower part of each vehicle's box: a disc with a dark tyre and a lighter rim, touching the bottom of the box. The centre is found with sub-pixel precision even when the wheel is blurred by motion. The front wheel is used only if it is found in most frames and always at the same distance from the front of the vehicle; «wheels» in the wrong place (shadows, hidden wheels) are discarded.

By default the results show **only vehicles whose wheel was tracked well** near lines A and B: around each line there must be at least two frames with the wheel on each side (you can change this in «Settings», «Measuring on the wheel»), with no gaps, and positions that move forward smoothly. A jump means something else was picked up in those frames (the rear wheel, a shadow, a road marking) and the speed would not be reliable. The other vehicles are not shown and a notice says how many there are; switching off «Only vehicles with a well-tracked wheel» shows them too, measured as described below. In footage filmed from above the wheels cannot be seen: there the switch must be turned off.

When the wheel is not reliable (vehicle far away or hidden by another, darkness, vehicle filmed head-on), the point is the **bottom corner of the box** at the front of the vehicle: the right one for vehicles going from left to right, the left one for vehicles going from right to left.

The results, the PDF and `info.txt` state for each passage which point was used («front wheel» or «box corner»). The point is the same for entry and exit.

In the manual measurement you choose the point yourself: what matters is that it is always the same.

## Uncertainty

Each speed comes with an uncertainty in km/h, which combines those of the two crossing instants. It does not include the error in the distance between the lines, which depends on the calibration method and applies equally to all passages.

🌐 [Italiano](Novita) · **English** · [Deutsch](Neuigkeiten-DE) · [Español](Novedades-ES) · [Français](Nouveautes-FR)

# What's new

The latest improvements, newest first. Each one links to the page that explains it.

## November 2026

### Wheels found more reliably

The front wheel is now found on more vehicles: dark cars, dark rims, large vehicles close to the camera. Besides the dark tyre with a lighter rim, the program also looks at the outline of the tyre against the road, and it chooses the front wheel over the whole track, following the one that moves with the vehicle. On a test video with known speeds the front wheel is now used for all 6 vehicles (4 before), and a van that was measured at 31 km/h instead of 48 now comes out at 50. See [How speed is calculated](How-speed-is-calculated-EN#the-vehicles-reference-point).

### Settings and supporting the project

Language and log are now in the «Settings» window, opened with the gear button at the top right. At startup, under «Choose a file…», the «Support the development of this app» button opens the page to buy me a coffee.

### Distance from the map in the distance box

The map is no longer a separate method: in the «Distance between the lines» box, the «Detect on map» button opens the map and the measured distance comes back into the box. It works with the two references measured on site and with the vanishing point. There are three methods, in this order: on site, with the vanishing point, with a car. See [Calibration](Calibration-EN#distance-detected-on-the-map).

### Speed limit in the results

The results now show a speed limit (50 km/h to start with): the chart bands above the limit are red, faster passages have a red border and the «Fines» tile counts the vehicles over the limit. The filter is now a collapsed box that opens when you need it. See [Results and export](Results-and-export-EN).

### Measuring from the front wheel

Speed is calculated from the point where the **front wheel touches the road**, no longer from the corner of the vehicle's box.

- The point lies on the road surface, like lines A and B, so there is no parallax error. The corner of the box is the bumper, which is above the ground.
- It is always the same point of the vehicle, while the edge of the box «wobbles» as the vehicle passes (first you see the front, then the side). On a real video the two methods differed by 6%.
- The wheel is found even when it is blurred by motion. If it is not reliable for a passage, the program falls back to the corner of the box and says so in the results.

Details: [How speed is calculated](How-speed-is-calculated-EN#the-vehicles-reference-point).

### Nothing to install

The zip on the [releases page](https://github.com/bugeo/SpeedVision/releases) already contains .NET and FFmpeg: extract it and start `SpeedVision.exe`. See [Installation](Installation-EN).

### Two PDF reports and lighter pixelation

- Every export creates `report.pdf`, with clear images, and `report_anonymised.pdf`, with the vehicles pixelated: that is the one to share.
- Pixelation uses smaller squares: number plates and faces stay unreadable, but the shape and colour of the vehicle are recognisable.
- The video name no longer appears in the band with the logo.

See [Results and export](Results-and-export-EN) and [Privacy and limits](Privacy-and-limits-EN).

### Simpler guidance

- **Recording start date and time** in a guided box `__/__/____ __:__:__`: you only type the digits. See [Video](Video-EN#recording-start).
- **The program moves on to the next step by itself** when you confirm the date (or continue without one) and when the lines between lanes are right: no more «Next» in those steps.
- **Road step in the right order**: first the road edges, then the number of lanes, then the lines between the lanes. See [Road](Road-EN).
- **Sample videos**: the «Download sample videos» button, next to «Open video», opens the folder of test videos.
- Manual measurement opens from the results, with «Edit»; it is no longer a step in the top bar.
- New program icon; the logo at the top opens the website.

🌐 [Italiano](Novita) · **English** · [Deutsch](Neuigkeiten-DE) · [Español](Novedades-ES) · [Français](Nouveautes-FR)

# What's new

The latest improvements, newest first. Each one links to the page that explains it.

## November 2026

### Buttons at the top of the results

Speed limit, statistics, export and video are now four buttons in one row at the bottom of the results; the filter is a button above the list. Filter, limit and statistics open in a window, so the list of passages stays in view; Export and Generate video ask straight away where to save. See [Results and export](Results-and-export-EN).

### Vanishing point estimated from the lanes

With at least 2 lanes, a red dot in calibration shows where the vanishing point of segments A and B could be, calculated from the road edges and the lane lines (assuming lanes of equal width). It is only an aid: you decide whether to aim the segments at it. If it falls outside the image, a red arrow on the edge shows which way it is.

### Passages video

In the results, «Create the passages video…» saves an MP4 video with the path of every correct vehicle: the video stops at the entry and the stopwatch appears, plays on, and stops at the exit with the measured time and the speed. It shows the SpeedVision logo and vehicles are always pixelated. If the original video has sound, you hear the vehicles while the video plays. See [Results and export](Results-and-export-EN).

### Blinking dots in the Road step

The dots you still have to move blink, so you can see at once what to drag; the ones already moved turn white with a green outline. In vehicle analysis, «Analyse all» and «From the current frame» are now one below the other. See [Road](Road-EN).

### Three tabs in the results: correct, to correct, discarded

The results have a third tab, «Discarded», with the vehicles tracked by the analysis that have no valid passage between lines A and B: before, they were not shown. They are handled like those to correct. No vehicle is deleted any more: «Delete» moves a vehicle from «To correct» to «Discarded», and the button of the correct passages is now called «To correct». See [Results and export](Results-and-export-EN).

### Wheels found by a neural network

The point where the front wheel touches the asphalt is now found by a small neural network, included in the program and run on your computer. It was trained on synthetic videos from the 3D road simulator and on real cars marked by hand. On a synthetic test video the network had not seen during training the average speed error went from 1.8% to 0.3%, and the wheel is found in almost every frame instead of about half. The previous method is still available: choose it in «Settings», «Measuring with the wheel», «How to find the wheels». See [How speed is calculated](How-speed-is-calculated-EN).

### Correct and not valid passages

In the results the passages are split into two tabs. «Correct passages» holds those whose front wheel was tracked smoothly near lines A and B, where the speed is decided: only these go into statistics, chart, export and PDFs. The others are in «Not valid»: you can fix them with «Edit», right in the list, and bring them back with «Move to valid passages». In the correct passages the «Not valid» button moves a passage to the not valid ones without deleting it. In the «Vehicle analysis» step the counters (vehicles tracked, tracks discarded, still frames skipped) are now three boxes with an icon. See [Results and export](Results-and-export-EN).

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

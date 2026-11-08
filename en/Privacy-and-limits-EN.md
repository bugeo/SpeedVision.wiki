🌐 [Italiano](Privacy-e-limiti) · **English** · [Deutsch](Datenschutz-und-Grenzen-DE) · [Español](Privacidad-y-limites-ES) · [Français](Confidentialite-et-limites-FR)

# Privacy and limits

## Your data stays on your PC

Opening the video, stabilisation, vehicle detection, calculations and exports all happen on your computer. SpeedVision only uses the internet to:

- download the YOLOX model once from GitHub;
- calibrate with the map, which loads maps and satellite photos (OpenStreetMap, Esri) and searches for places. In that case what you search for and the area you look at are sent, never the video.

## Number plates and people

Traffic videos contain personal data: number plates, faces, people on board. In Europe they are protected by the GDPR.

- Keep and share clear images with care.
- The `images` folder and `report.pdf` are in clear. The `images_anonymised` folder and `report_anonymised.pdf` show the same frames with the whole box of each tracked vehicle pixelated: the shape of the vehicle stays recognisable, number plates and faces do not. For manual measurements an area the size of a car is covered around the marked point.
- Untracked vehicles (for example parked ones), pedestrians and number plates outside these areas stay visible: **check the images before sharing them**.

Also check the rules for filming public roads in your country.

## The measurements are not type-approved

SpeedVision is a tool for understanding traffic, for example to document a speeding problem in your street and discuss it with your local council. **It is not a speed camera**: its measurements have no legal value and cannot be used for fines or penalties.

Precision depends mainly on:

- the distance between the lines, that is the [calibration](Calibration-EN) method;
- the camera position (see [Filming tips](Filming-tips-EN));
- how precise the boxes or clicks on each vehicle are.

Each speed comes with its uncertainty: see [How speed is calculated](How-speed-is-calculated-EN).

🌐 [Italiano](Risultati-ed-esportazione) · **English** · [Deutsch](Ergebnisse-und-Export-DE) · [Español](Resultados-y-exportacion-ES) · [Français](Resultats-et-export-FR)

# Results and export

## The results page

From top to bottom you find:

1. **Filter**, collapsed at first: click to open it. It filters by speed («Speed above»), vehicle type (cars, motorbikes, buses, trucks, manual measurements), direction, lane and measuring point («Front wheel» or «Box corner», automatic measurements only). When it hides something the title becomes «Filter (active)». Statistics, chart and export include only the passages shown.
2. **Speed limit**, 50 km/h unless you change it (the program remembers the last value).
3. **Average, minimum and maximum** of the passages shown, and **Fines**: how many vehicles exceeded the limit. The number is red if there is at least one.
4. **Chart** with the number of passages in 5 km/h bands, from 0 to 100 km/h; the bands above the limit are **red**. A «100+» column appears only when needed.
5. The **export** button.
6. The **list** of all passages; those over the limit have a **red border**, those measured on the front wheel have a **wheel icon** next to their number. The arrows above the list sort it from first to last passage (the default), from last to first, or by speed, lowest or highest first.

«Fines» counts the vehicles over the limit, but SpeedVision's measurements are not type-approved and cannot be used for penalties (see [Privacy and limits](Privacy-and-limits-EN)).

When you select a passage, its buttons appear:

- «Go to entry» and «Go to exit» show the frames where the lines are crossed;
- «Edit» opens it in the [Manual measurement](Manual-measurement-EN);
- «Delete» removes it.

If you change the calibration, some measurements may no longer be valid (for example a vehicle that no longer crosses both lines): they are excluded and a warning appears. You can restore the calibration or remove them all with «Delete the invalid measurements».

If the calibration with a car is not complete yet, the speeds stay hidden: the distance between the lines is only provisional.

## Exporting

Press «Export CSV, PDF and images…» and choose a folder. If a filter is active, the button becomes «Export the N filtered passages…».

A folder `<video name>_misure_<date and time>` is created with:

| File | Contents |
|---|---|
| `passages.csv` | one passage per row: Id, direction, lane (with more than one lane), entry and exit time, time taken, speed |
| `report.pdf` | summary with statistics and chart, then one page per vehicle with its data and clear images |
| `report_anonymised.pdf` | the same report with the vehicles pixelated, to use for sharing |
| `images/` | entry and exit frame of each vehicle, at full resolution, with the lines and the time overlaid |
| `images_anonymised/` | the same images with the vehicles pixelated |
| `calibrazione.tsacal.json` | the calibration used, reusable |
| `info.txt` | video, calibration, method, filter and warnings |

File and folder names, CSV headers and PDF texts follow the interface language. The CSV uses the separator and decimal mark of the language: in English `,` and the point, so it opens directly in Excel.

### The PDF reports

- **First page**: logo, video, export date, recording start, distance between the lines, calibration method, filter, number of passages, average, minimum, maximum and chart.
- **One page per vehicle**: speed, direction, lane, times, time taken, uncertainty, type of detection and the entry and exit images.

There are two reports, identical except for the images: `report.pdf` has them in clear, `report_anonymised.pdf` with the vehicles pixelated. Use the anonymised one for sharing.

«Open the export folder» opens the folder in File Explorer.

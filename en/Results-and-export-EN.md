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

- «Entry» and «Exit» show the frames where the lines are crossed (for a discarded vehicle without a passage, the first and last frame in which it is tracked);
- «Edit» fixes its points right in the list, with «Cancel edit» and «Save edit»: once saved, the vehicle stays in its tab until you move it;
- the other buttons move the vehicle between the tabs (below). No vehicle is deleted.

Vehicles are split into three tabs:

- **Correct**: the reliable measurements; only these go into the statistics, the chart, the CSV export and the PDFs. «To correct» moves a passage to the next tab.
- **To correct**: automatic measurements in which the front wheel was not tracked well near lines A and B (see [How speed is calculated](How-speed-is-calculated-EN#the-vehicles-reference-point)) and those you removed from the correct ones. «Move to valid passages» brings them back among the correct ones, «Delete» moves them to the discarded ones.
- **Discarded**: vehicles tracked by the analysis that have no valid passage between the lines (for example they do not cross both, or no longer cross them after a calibration change), and those deleted from «To correct». The reason is shown instead of the speed. Fix them with «Edit» and, if they have a valid passage, bring them back among the correct ones with «Move to valid passages».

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

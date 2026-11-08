🌐 [Italiano](Video) · **English** · [Deutsch](Video-DE) · [Español](Video-ES) · [Français](Video-FR)

# Video

The first step: open the video to analyse and check that it is read correctly.

## Opening the video

Drag the file onto the box on the right, or press «Open video» or «Choose a file…». SpeedVision reads every format FFmpeg can read: MP4, MOV, MKV, AVI…, including iPhone HEVC and variable frame rate videos.

Above the video you see the resolution, frames per second, duration, size and codec.

Don't have a video of your own? «Download sample videos», next to «Open video», opens the [folder of test videos](https://github.com/bugeo/SpeedVision/tree/main/samples) in the browser: download one and open it.

### Variable frame rate

Many phones record with a frame rate that changes during filming. That is not a problem: SpeedVision reads the real time of each frame from the file instead of calculating it from the frame number.

## Moving through the video

| Action | Key |
|---|---|
| Previous / next frame | ← / → |
| Back / forward 10 frames | Shift+← / Shift+→ |
| Play / pause | Space |
| Start / end of the video | Home / End |
| Zoom | mouse wheel |
| Move the zoomed view | drag with the right button |

## Stabilisation

If the tripod shakes (wind, heavy vehicles) the image moves and the lines no longer stay on the marks on the ground. Stabilisation aligns every frame with the first one, without changing the frame times.

- «Yes, stabilise» creates a stabilised copy of the video, using FFmpeg (vidstab filter). It works with the FFmpeg included in the zip.
- «Use the original» goes back to the unstabilised video.
- «Save copy…» saves the stabilised video in a folder of your choice.
- «Free up» deletes the saved stabilised videos, except the one in use.

An already stabilised copy of the same video is reused straight away. At the edges, the part of the frame lost by the correction is filled by repeating the edge pixels.

## Recording start

It is used to show the real clock times (for example 08:30:12) in the CSV, the PDF and the images. SpeedVision tries to read it from the video metadata:

- phone videos usually contain it; some store the **end** time of the recording, so check it;
- if it is missing, type it in: the box already has the form `__/__/____ __:__:__`, you just type the digits for day, month, year, hours, minutes and seconds, and the cursor skips the slashes and colons by itself.

Press «Confirm the date», or «Continue without date» (the times will then be measured from the start of the video): the program moves straight on to the [Road](Road-EN) step.

To change the date later, go back to the Video step: correct the digits and press «Confirm the date» again (or «Continue without date» to remove it). The box lights up green again until the change is saved.

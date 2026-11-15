# Screen recording

ShotLite records the screen to **MP4** or **GIF**: a selected area or one whole monitor, without sound. Needs Windows 10 version 2004 or newer.

## Start

**From the keyboard:**

1. Press `Ctrl+Shift+PrtScr` (or tray menu → **Record screen**).
2. Either click **Record whole monitor** on the monitor you want, or drag an area and press `Enter`.
   - `V` locks the area to an [aspect ratio](Aspect-Ratios); `Ctrl+A` selects the monitor under the cursor.
   - `Esc` cancels.

**From a screenshot:** select an area with `PrtScr` and click the red **Record** button (or press `Ctrl+R`). This works while nothing is drawn yet.

## While recording

- A red frame marks the recorded area, with a bar showing the time and a **stop** button. The frame and the bar are **not** in the recording.
- You can keep working normally; clicks go through the frame to the windows underneath.

## Stop

Any of these:

- the **stop** button in the bar,
- the same shortcut again (`Ctrl+Shift+PrtScr`),
- a left click on the tray icon,
- tray menu → **Stop recording**.

The recording is saved to `Videos\ShotLite` as `Recording_<date>_<time>.mp4` (or `.gif`) and the folder opens. Both the folder and opening it can be changed in [Settings → Video](Settings#video).

## Options

Hold (or right-click) the red **Record** button:

- **MP4** or **GIF** – the format for this and future recordings (the default is also in the settings),
- **Record whole monitor**,
- **Record the mouse cursor** – on or off.

## MP4 or GIF?

| | MP4 | GIF |
|---|---|---|
| Quality | Full resolution, 30 fps, smooth | Up to 800 px wide (larger areas are scaled down), 15 fps |
| Length | No limit | Up to 60 seconds, then it stops and saves by itself |
| Best for | Longer videos, bug reports, tutorials | Short loops for README files, chat, tickets and wikis; plays everywhere without a player |

If a recording ends early because of an error, what was recorded so far is still saved and ShotLite tells you why it stopped.

# Game of Life User Guide

A DOS-aesthetic implementation of Conway's Game of Life rendered with
coloured text-character cells in a 16-color or 256-color palette. Supports multiple
grid resolutions, an edit mode for drawing patterns, a built-in pattern
library, file save/load, video recording to MP4, fullscreen display, and
screensaver mode.

---

## Installing

Game of Life runs on 64-bit Windows 10 or 11. The .NET runtime is built in, so you do not need to install it separately. Choose one of these downloads:

- `GameOfLife-1.1.0-Setup.exe` installs the program.
- `GameOfLife-1.1.0-win-x64-portable.zip` is the portable version.

Run the Setup program to install Game of Life for your Windows account only in `%LOCALAPPDATA%\Programs\Game of Life`. No administrator rights are needed. Setup shows the licence and offers two optional tasks: a desktop icon and **Use Game of Life as my screen saver**. It adds **Game of Life** and **Game of Life Manual** to the Start menu, checks for FFmpeg at the end, and can start the game. See **FFmpeg (for video recording)** below.

The program is not code-signed, so Windows may show **Windows protected your PC**. Click **More info**, then **Run anyway**.

For the portable version, right-click the zip file, choose **Properties**, tick **Unblock**, and click **OK**. Extract the zip and run `GameOfLife.exe`. The zip contains `GameOfLife.exe`, `GameOfLife_Manual.html`, `README.txt`, `LICENSE.txt`, and `THIRD-PARTY-NOTICES.txt`.

---

## Quick-Start

1. Launch the application — a random grid fills the screen and the simulation
   starts immediately.
2. Press **Space** to pause/resume, **+**/**−** to adjust speed.
3. Press **H** for the in-app keyboard reference, including selection and
   clipboard keys, edit-mode file keys, stepping, recording, and quitting.

---

## Main Window

The top toolbar contains:

| Control | Shortcut | Action |
|---------|----------|--------|
| **Open** | F1 | Open a `.life` pattern file |
| **Save** | F2 | Save the current grid to a `.life` file |
| **Run** | F5 | Start / resume the simulation |
| **Pause** | F6 | Pause the simulation |
| **End** | F7 | Clear everything including the loaded pattern overlay |
| **Dots mode** | D | Toggle between character cells and coloured circles |
| Grid size radio buttons | Tab / Shift+Tab / Ctrl+Tab then 1–5 | Switch grid resolution (see below) |
| Status label | — | Shows current state (Running / Paused / Edit Mode / Recording) |

The large black canvas below the toolbar is the live grid. Each cell is one
character-block wide.

---

## Grid Resolutions

| Button | Size | Notes |
|--------|------|-------|
| **80×24** | 80 × 24 | Classic DOS 80-column terminal |
| **80×25** | 80 × 25 | Standard DOS screen |
| **80×30** | 80 × 30 | Taller terminal |
| **128×72** | 128 × 72 | 720p aspect |
| **192×108** | 192 × 108 | 1080p aspect |

In fullscreen mode, **Tab** cycles forward through resolutions and **Shift+Tab** cycles backward. In any mode, **Ctrl+Tab** waits for the next key: **1–5** selects a numbered resolution and any other key cancels.

---

## Simulation Controls

| Key | Action |
|-----|--------|
| **Space** | Toggle run / pause |
| **F5** | Run |
| **F6** | Pause |
| **F7** | End — clears all live cells and the stored loaded-pattern overlay |
| **R** | Randomize — fills the grid with a new random seed; preserves the loaded pattern for restart overlays |
| **C** | Clear — removes all live cells; preserves the loaded pattern |
| **+** | Speed up (decrease timer interval) |
| **−** | Slow down (increase timer interval) |
| **. / keypad decimal** | Advance exactly one generation while paused, without automatic re-seeding or throttling |
| **Escape** | Leave fullscreen first; otherwise stop recording or pause a running simulation |
| **Q** | Quit outside edit mode |

When all cells die, a still life is reached, or a period-2 oscillation is detected, the simulation automatically re-seeds by overlaying the loaded pattern, or by injecting starter groups if no pattern is loaded. Running an empty grid randomizes it first.

---

## File Operations

### Opening patterns

| Key | Action |
|-----|--------|
| **F1** | Open a `.life` / `.txt` file — replaces the current grid |
| **Shift+F1** | Open a file non-destructively — overlays onto the existing grid |
| **Ctrl+F1** | Reload the last opened file, replacing the grid |
| **0–9** | Load `0.life` – `9.life` as an overlay |

Opening a file pauses the simulation. Numbered files are searched for in the last-used folder, then the program folder, then the current folder. Loading reads characters by position: `1`, `X`, `O`, and `#` are live cells. Extra rows and columns beyond the grid are ignored.

### Saving

**F2** saves the grid as plain text, with one line per grid row: `1` represents a live cell and `0` a dead cell. Saving pauses the simulation, which stays paused afterward.

### File association

Press **A** to associate `.life` files with the application in the Windows
Registry, enabling double-click-to-open from Explorer. This changes settings
for your Windows account only and does not need elevated rights.

---

## Edit Mode

Press **Enter** to enter Edit Mode. The simulation pauses and a cursor
appears on the grid.

| Key | Action |
|-----|--------|
| **Arrow keys** | Move the cursor |
| **Shift+arrow keys** | Select a rectangle |
| **Space** | Toggle the cell at the cursor on/off |
| **Del / Backspace** | Clear the selection, or the cell at the cursor if there is no selection |
| **Ctrl+C** | Copy the selection |
| **Ctrl+X** | Cut the selection |
| **Ctrl+V** | Paste from the cursor, overwriting cells and clipping at grid edges |
| **Letters, digits, punctuation, or symbols** | Set the cell to that character |
| **P** | Open the pattern picker; **Place** immediately stamps the chosen pattern at the cursor |
| **. / keypad decimal** | Advance one generation |
| **F1 / Shift+F1** | Open a file or overlay a file, staying in edit mode |
| **Ctrl+F1 / F2** | Reload the last opened file or save, staying in edit mode |
| **Enter** | Exit Edit Mode and resume the simulation |
| **Escape** | Clear an active selection; otherwise leave edit mode with the simulation paused |

In edit mode, left-click toggles a cell, a left drag selects a rectangle, and right-click opens the selection menu. The mouse wheel does nothing in edit mode.

---

## Pattern Library

The built-in library is accessible via the **P** key in Edit Mode or, outside edit mode, via mouse-wheel scroll. Patterns are organised into categories:

| Category | Examples |
|----------|---------|
| **Still Lifes** | Block, Beehive, Loaf, Boat, Tub |
| **Oscillators** | Blinker (p2), Toad (p2), Beacon (p2) |
| **Spaceships** | Glider, LWSS |
| **Methuselahs** | R-pentomino, Acorn |
| **Other** | Thunderbird and additional patterns |

Outside edit mode, the mouse wheel cycles through named patterns and a Random entry, with a tooltip showing the choice. Left-click places the selected pattern and right-click places a weighted random pattern. Mouse-placed patterns are centred on the click and wrap around grid edges. The edit-mode picker stamps from the cursor and also wraps.

Spaceships, Methuselahs, and Other patterns are weighted triple in the
random-placement selection.

---

## Display Options

| Key | Action |
|-----|--------|
| **D** | Toggle between character mode and **Dots mode**, which draws coloured circles |
| **L** | Toggle between **16-color DOS palette** (approx VGA) and **256-color VGA palette** |
| **F11** | Toggle fullscreen. Double-clicking the canvas also toggles fullscreen outside edit mode |
| **N** | Minimize the window |

In character mode, each live cell displays its own glyph. Each generation's births get a random character and colour; surviving cells keep their character and colour.

---

## Video Recording

Press **V** or **F9** while idle to open the recording dialog. The game first checks for FFmpeg and shows the FFmpeg dialog if it is missing.

| Setting | Range and default | Description |
|---------|-------------------|-------------|
| **Frames per second** | 1–120; default 30 | Output video frame rate. |
| **Repeats per frame** | 1–60; default 1 | Number of times each simulation frame is duplicated. More repeats slow the motion in the video. |
| **Max frames** | 0–999999; default 3000 | Maximum output frames; 0 means unlimited. Repeated frames count toward the limit. |
| **Output size** | Width 0–7680 and height 0–4320; both default to 0 | Each dimension set to 0 uses the current window or canvas size. |
| **Codec** | Default `libx264` | Video encoder; see the choices below. |
| **Preset (speed)** | Default `fast` | Encoding speed and quality trade-off; choices depend on the codec. |
| **Quality (CRF)** | 0–51; default 18 | Lower values give better quality and larger files. Hardware encoders use their own quality mode. |
| **ffmpeg path** | Default `ffmpeg` | Path to `ffmpeg.exe`; use **...** to browse. The grey line below says `Found: <path>` or `Not found`. |
| **Output file** | `GameOfLife_yyyyMMdd_HHmmss.mp4` | Destination file, initially in the last-used folder or the program folder. Use **...** to browse. |
| **Play video when done** | On | Open the finished video in the default video player. |

The codec choices are:

| Codec | Encoder |
|-------|---------|
| `libx264` | Software H.264 |
| `libx265` | Software HEVC |
| `h264_nvenc`, `hevc_nvenc` | NVIDIA hardware H.264 or HEVC |
| `h264_qsv`, `hevc_qsv` | Intel Quick Sync hardware H.264 or HEVC |
| `h264_amf`, `hevc_amf` | AMD hardware H.264 or HEVC |

Hardware encoders work only with matching NVIDIA, Intel, or AMD hardware.

Click **Record** to start, or **Cancel** to close the dialog. Starting runs the simulation; if the grid is empty, it is randomized first. If `ffmpeg.exe` has vanished when you click **Record**, the FFmpeg dialog appears instead of an error.

Press **V**, **F9**, or **Escape** to stop early. Stopping pauses the simulation and finalizes the file. If **Play video when done** is on, the video opens in the default player; otherwise a **Recording Complete** box shows the frame count and path. The status line shows `Recording saved (N frames)`. If FFmpeg cannot finalize the file cleanly, the partial file is deleted and its last output lines are shown.

---

## FFmpeg (for video recording)

FFmpeg is a separate free program needed only for MP4 recording. It is not included with Game of Life; everything else works without it.

The **FFmpeg is needed to record videos** dialog can appear at the end of Setup, when you press **V** or **F9**, or when you click **Record** if FFmpeg is missing. It offers:

- **Install FFmpeg** uses the Windows Package Manager, `winget`, to download `Gyan.FFmpeg` (about 270 MB). A console window shows progress and may ask you to accept the package's terms. This choice is hidden if winget is unavailable.
- **Locate ffmpeg.exe…** lets you pick an `ffmpeg.exe` you already have.
- **Not now** skips the setup for now; in Setup this choice is **Skip**.
- [Download FFmpeg yourself (ffmpeg.org)](https://ffmpeg.org/download.html) opens the FFmpeg download page.

The game looks for `ffmpeg.exe` in the recording dialog's path, in the program folder as `ffmpeg.exe` or `ffmpeg\bin\ffmpeg.exe`, on PATH including changes made after the game started, in winget's install folders, in `C:\ffmpeg\bin`, and in `Program Files\ffmpeg\bin`.

To install it yourself, run `winget install --id Gyan.FFmpeg -e`, or download it and use **Locate ffmpeg.exe…**. To remove the winget package, run `winget uninstall --id Gyan.FFmpeg`. Uninstalling Game of Life never removes FFmpeg.

Advanced users can run `GameOfLife.exe --check-ffmpeg` to check availability without a window; the exit code is 0 if found and 1 if not found. `GameOfLife.exe --setup-ffmpeg` shows the dialog if FFmpeg is missing.

---

## Screensaver Mode

With Setup, tick **Use Game of Life as my screen saver**. Screen Saver Settings then opens with Game of Life selected. For the portable version, copy `GameOfLife.exe` to `GameOfLife.scr`, right-click the copy, and choose **Install**.

Windows uses these switches:

| Switch | Behaviour |
|--------|-----------|
| `/s` or `-s` | Run full screen. |
| `/c`, `-c`, `/c:...`, or `-c:...` | Open the screensaver settings dialog. |
| `/p`, `-p`, `/p:...`, or `-p:...` | Preview is not supported; the program exits. |

The settings dialog offers grid size, speed, dots mode, colour mode, a folder for numbered pattern files, and a start-pattern file. Click **OK** to save. The screensaver uses the start pattern when set, or a random grid otherwise.

The screensaver exits if the mouse moves more than 50 pixels between two mouse events, or when you press **Escape**, **Q**, or another key outside its small set of interactive keys. The FFmpeg dialog never appears in screensaver mode.

---

## Survival Rule Variants

| Key combo | Rule |
|-----------|------|
| **Ctrl+3** | Standard Conway rules — cells survive with 2 or **3** neighbours |
| **Ctrl+4** | Extended rules — cells survive with 2, 3, or **4** neighbours (produces denser, longer-lived patterns) |

While running with **Ctrl+4**, the effective survival limit temporarily drops to 3 when population reaches 50%, or after 24 low-change steps above 15% population. It returns to 4 at or below 30% population or when a still or period-2 end state is reached. The status line shows the effective rule and population.

---

## Where Settings Are Stored

Settings are saved automatically for each Windows account in `%LOCALAPPDATA%\GameOfLife\`. Each copy of the program and each version has its own subfolder containing `user.config`.

Saved settings include window position and size, fullscreen state, grid resolution, speed, dots mode, colour mode, and the last-used folder. The screensaver dialog also saves its pattern file and folder along with grid, speed, and display settings.

When you click **Record**, the game saves max frames, ffmpeg path, output size, codec, preset, CRF, and **Play video when done**. Frames per second and repeats are kept only for the current session. Patterns and videos are saved wherever you choose.

---

## Tips

- Outside Edit Mode, **mouse-wheel pattern selection** shows the choice in a
   tooltip; left-click places it. The wheel does nothing in Edit Mode.
- **0–9 hotkeys** load `0.life` – `9.life` as overlays without clearing the
   existing grid — useful for stacking multiple patterns quickly.
- **Shift+F1** (non-destructive open) overlays a pattern on top of the
   current grid, leaving existing live cells intact.
- **Ctrl+4** selects extended survival; the effective limit may temporarily
   drop to 3 as described above.
- For video recording, set **Repeats per frame = 2–4** to slow the motion
   down in the output without changing the simulation speed.
- Press **H** for the keyboard reference. Numeric keypad digits, **+**, **-**,
   and **.** work like their main keyboard equivalents; **N** minimizes the window.

---

## Uninstalling

For the Setup version, open Windows **Settings**, then choose **Apps**, **Installed apps**, **Game of Life**, and **Uninstall**. You can also use the Start menu. This removes the program files. If Game of Life was your screen saver, that setting is cleared; if `.life` files were associated with this copy, that association is removed. Your settings folder, patterns, and videos are kept, and FFmpeg stays installed.

For the portable version, delete its folder.

---

## What's New in 1.1.0

This is the first public release. It includes:

- A Setup program that installs for your account without administrator rights, and a portable zip.
- A built-in .NET runtime, so no separate .NET installation is needed.
- An FFmpeg helper dialog with winget installation and **Locate**.
- A recording dialog browse button and **Found** or **Not found** line for FFmpeg.
- A return to the FFmpeg dialog instead of a raw error if FFmpeg is missing when recording starts.
- The version in **Help** (**H**).
- A `.life` file association prompt that says it changes settings for your Windows account only.
- An updated manual.

---

## Credits and Licences

The Game of Life was devised by mathematician John Conway in 1970.

Game of Life (this program) is freeware; see `LICENSE.txt`. It includes the Microsoft .NET runtime under the MIT licence; see `THIRD-PARTY-NOTICES.txt`. FFmpeg is not included, is installed separately, and has its own LGPL/GPL licence; see [ffmpeg.org](https://ffmpeg.org/).

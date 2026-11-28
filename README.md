# Game of Life for Windows

Game of Life for Windows is a DOS-style version of Conway's Game of Life, drawn with coloured text characters in a 16- or 256-colour palette. Choose from several grid sizes, draw and edit patterns, or explore the built-in library of still lifes, oscillators, spaceships and methuselahs. You can save and load .life files, use fullscreen or the Windows screen saver, and record MP4 videos.

## Download

Get the files from the [latest release](../../releases/latest).

| Asset | Description |
| --- | --- |
| `GameOfLife-1.1.0-Setup.exe` | Per-user installer, about 44 MB. |
| `GameOfLife-1.1.0-win-x64-portable.zip` | Portable download with the game, HTML manual and licence files, about 44 MB. |
| `GameOfLife-1.1.0-Manual.pdf` | Manual in PDF format. |
| `SHA256SUMS.txt` | SHA-256 checksums for the release files. |

## System requirements

- Windows 10 or 11, 64-bit.
- No separate .NET installation is needed; the .NET 10 runtime is built into the EXE.

## Installing

**Setup:** Run `GameOfLife-1.1.0-Setup.exe` to install the game for your Windows account. Administrator rights are not needed. Setup creates Start menu entries and offers an optional desktop icon and screen-saver task.

**Portable:** Right-click the zip, select **Properties**, and choose **Unblock** before extracting it. The extracted download includes `GameOfLife.exe`, the HTML manual, README and licence files.

The program is not code-signed, so Windows may show **Windows protected your PC**. To continue, select **More info**, then **Run anyway**.

## Video recording and FFmpeg

FFmpeg is needed only for MP4 recording and is not included. The game offers to install it using the Windows Package Manager or lets you locate an existing `ffmpeg.exe`. You can also get it from [ffmpeg.org](https://ffmpeg.org/download.html).

## Checking your download

Use PowerShell to calculate the installer's SHA-256 hash:

```powershell
Get-FileHash .\GameOfLife-1.1.0-Setup.exe -Algorithm SHA256
```

Compare the result with the entry for `GameOfLife-1.1.0-Setup.exe` in `SHA256SUMS.txt`. PowerShell prints the hexadecimal hash in upper case.

## Manual

Read the [full manual](MANUAL.md). The download also includes an HTML manual, and a PDF manual is available on the release page.

## Source code

The source code is not published. This repository contains documentation and release downloads only.

## Licence

The [licence](LICENSE) permits free use and sharing of the unmodified download free of charge; there is no warranty and all rights are reserved. See the [third-party notices](THIRD-PARTY-NOTICES.md) for the Microsoft .NET runtime's MIT licence.

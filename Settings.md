# Settings

Open the settings from the tray menu → **Settings…**. Changes apply when you click **OK**. All settings are stored in `%APPDATA%\ShotLite\settings.json`.

## General

<p><img src="images/settings-general.png" alt="Settings, General tab" width="540"></p>


| Setting | What it does |
|---|---|
| Language | The language of ShotLite. **Automatic** follows Windows. See [Languages](Languages) |
| Show notifications | Short messages after saving, copying text, uploading and so on. Important questions are shown even when this is off |
| Start with Windows | Starts ShotLite when you sign in (no administrator rights needed) |
| Check for new versions (GitHub) | Looks for a new version shortly after start and then once a day |
| Install new versions automatically | Downloads, verifies and installs updates without asking (installed version only) |
| Aspect ratios | The ratios offered in the aspect ratio menu, e.g. `9:16, 4:3, 16:9, 21:9`. See [Aspect ratios](Aspect-Ratios) |
| Default aspect ratio | The shape every new selection starts with, or **Free** |

## Keyboard shortcuts

<p><img src="images/settings-shortcuts.png" alt="Settings, Keyboard shortcuts tab" width="540"></p>


Four global shortcuts that work from any application:

| Action | Default |
|---|---|
| Select area | `PrtScr` |
| Save full screen | `Shift+PrtScr` |
| Copy full screen | `Ctrl+PrtScr` |
| Record screen | `Ctrl+Shift+PrtScr` |

Click a field and press the new combination. `Backspace` clears it. The checkbox turns a shortcut off completely, e.g. to leave a key to another program. While a shortcut field is active, the global shortcuts are paused, so you can press `PrtScr` there without taking a screenshot.

## Screenshots

<p><img src="images/settings-screenshots.png" alt="Settings, Screenshots tab" width="540"></p>


| Setting | What it does |
|---|---|
| Format | **PNG** (sharp, best for screenshots) or **JPG** (smaller) |
| JPEG quality | 10–100; used for JPG files and uploads |
| Folder | Where screenshots are saved. Empty = `Pictures\ShotLite`. Environment variables such as `%USERPROFILE%` work |
| Save automatically to the folder (no dialog) | `Ctrl+S` saves straight to the folder without asking for a name |

## Video

<p><img src="images/settings-video.png" alt="Settings, Video tab" width="540"></p>


| Setting | What it does |
|---|---|
| Format | The default for new recordings: **MP4** or **GIF** |
| Folder | Where recordings are saved. Empty = `Videos\ShotLite` |
| Open the folder after recording | Opens the folder in Explorer when a recording is saved |

The Video tab is shown on Windows 10 version 2004 and newer, where screen recording is available.

## Server

<p><img src="images/settings-server.png" alt="Settings, Server tab" width="540"></p>


Optional uploading to your own server. Step-by-step setup: [Copy, save, print and upload → Upload](Copy-Save-Print-Upload#upload-to-your-own-server).

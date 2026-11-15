# Installation

## Requirements

- Windows 10 or 11, 64-bit (x64).
- Screen recording needs Windows 10 version 2004 or newer. Everything else works on any supported Windows 10.
- Nothing else to install: the .NET runtime is included.

## Installer or portable?

| | Installer (recommended) | Portable |
|---|---|---|
| Download | [ShotLite-install.exe](https://github.com/otazniksk/ShotLite/releases/latest/download/ShotLite-install.exe) | [ShotLite-portable.zip](https://github.com/otazniksk/ShotLite/releases/latest/download/ShotLite-portable.zip) |
| Administrator rights | Not needed, installs for the current user | Not needed |
| Start menu entry, uninstaller | Yes | No |
| Updates | In the app, with one or two clicks, or fully automatic | Download the new zip yourself; the app shows a link |

All versions and their release notes are on the [Releases](https://github.com/otazniksk/ShotLite/releases) page.

### Installer

1. Download `ShotLite-install.exe` and run it.
2. If Windows shows *Windows protected your PC*, click **More info** → **Run anyway** (see [Troubleshooting](Troubleshooting#windows-protected-your-pc-smartscreen)).
3. Choose whether ShotLite should start with Windows and whether you want a desktop icon.
4. ShotLite is installed to `%LOCALAPPDATA%\Programs\ShotLite` and starts right away.

### Portable

1. Download `ShotLite-portable.zip` and unzip it into any folder, for example on a USB drive.
2. Run `ShotLite.exe`.

Keep the `languages` folder next to `ShotLite.exe`. The settings are stored in `%APPDATA%\ShotLite` for both versions (see [Privacy and security](Privacy-and-Security)).

## First start

ShotLite runs in the **system tray** (the icons next to the clock). It has no main window.

- Press `PrtScr` or **left-click** the tray icon to take a screenshot.
- **Right-click** the tray icon for the menu: take a screenshot, record the screen, save or copy the full screen, open the screenshots folder, settings, about and exit.
- If Windows hides the icon, drag it from the `^` arrow to the taskbar so it stays visible.

If another program already uses `PrtScr` (for example Lightshot, Greenshot or the Windows screen capture), ShotLite tells you. On Windows 11 it offers to turn off the Windows setting with one click. See [Troubleshooting](Troubleshooting#prtscr-opens-the-windows-screen-capture).

### Coming from Lightshot

ShotLite works the same way, so there's nothing to relearn. Quit Lightshot (and turn off its autostart) so that `PrtScr` goes to ShotLite. Lightshot's settings are not imported; set your folder and format in the [Settings](Settings).

## Updates

The installed version checks GitHub for a new version shortly after it starts and then once a day. You can turn this off in [Settings → General](Settings#general).

When a new version is out, the tray menu shows it:

1. Click **New version X available** (or **Install update X**). The download starts and the menu shows its progress in percent. The menu stays open.
2. When the download is done, a green **Restart and update to X** button appears. Click it: ShotLite closes, installs the update and starts again.

With **Install new versions automatically** turned on, all of this happens by itself. ShotLite waits until you're not in the middle of a screenshot, an upload, text recognition or a recording.

Every update is checked against a digital signature before it runs, so a tampered download is refused. See [Privacy and security](Privacy-and-Security#updates).

The portable version can't update itself. It shows the new version in the tray menu and opens the download page.

## Uninstalling

**Installer:** Windows Settings → Apps → Installed apps → **ShotLite** → Uninstall.

**Portable:** exit ShotLite (tray menu → Exit) and delete its folder.

Your settings stay in `%APPDATA%\ShotLite`. Delete that folder too if you don't plan to come back. Your screenshots in `Pictures\ShotLite` and recordings in `Videos\ShotLite` are never deleted.

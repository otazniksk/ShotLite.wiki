# Troubleshooting

## PrtScr opens the Windows screen capture

Windows 11 uses `PrtScr` for its own screen capture (Snipping Tool) by default, so the key never reaches ShotLite.

ShotLite detects this at start and asks: **Turn it off now?** Click **Yes** and `PrtScr` opens ShotLite at once. No administrator rights or restart are needed. Until then, the tray menu shows a red item **PrtScr opens the Windows capture – turn it off**.

To do it by hand: Windows Settings → Accessibility → Keyboard → turn off **Use the Print screen key to open screen capture**. You can turn it back on there at any time.

## "Could not register the keyboard shortcuts"

Another program already uses the same shortcut. Common ones are Lightshot, Greenshot, ShareX, OneDrive ("Save screenshots I capture to OneDrive") and Dropbox.

- Quit the other program or turn off its shortcut, then restart ShotLite, or
- choose different shortcuts in [Settings → Keyboard shortcuts](Settings#keyboard-shortcuts).

## Windows protected your PC (SmartScreen)

The installer isn't signed with a paid code-signing certificate yet, so Windows SmartScreen may warn about an unknown publisher when you run it the first time. Click **More info** → **Run anyway**.

The app updates themselves are signed with the project's own key and verified before they run (see [Privacy and security](Privacy-and-Security#updates)). You can also check the [source code](https://github.com/otazniksk/ShotLite) and the [build workflow](https://github.com/otazniksk/ShotLite/actions) that produced the release.

## The tray icon is missing

Windows may hide new tray icons. Click the `^` arrow next to the clock and drag the ShotLite icon to the taskbar, or turn it on in Windows Settings → Personalization → Taskbar → **Other system tray icons**.

If ShotLite isn't running at all, start it from the Start menu. Turn on **Start with Windows** in [Settings](Settings#general) so it's always there.

## No notifications appear

ShotLite uses Windows notifications for short messages (saved, text copied, uploaded…). Check that **Show notifications** is on in [Settings](Settings#general), and that notifications for ShotLite aren't turned off or hidden by Do not disturb / Focus in Windows. Questions that need an answer (such as the PrtScr fix) are always shown as a window.

## Text recognition is not available

The OCR uses the languages installed in Windows. Add one with OCR support: Windows Settings → Time & language → **Language & region** → Add a language (e.g. English). See [Text recognition](Text-Recognition).

## "No text found in the selection"

Select just the text, a bit larger, without big images around it. Decorative fonts, handwriting and very small or blurry text may not be recognized.

## The Record button or the Video tab is missing

Screen recording needs Windows 10 version 2004 or newer. Check your version with `Win+R` → `winver`.

The Record button is disabled once something is drawn in the screenshot: recordings start from a clean selection.

## The screenshot is blurry or the wrong size

ShotLite captures at the real resolution of each monitor, also with display scaling (125 %, 150 %…). If an image looks blurry when pasted, the target app is probably scaling it; check its zoom or "fit to width" option.

## Updates don't show up

- **Check for new versions** must be on in [Settings](Settings#general). The first check runs about 10 seconds after start, then once a day.
- The portable version only shows a link to the download page.
- A firewall or proxy may block `api.github.com`.
- You can always download the newest version from [Releases](https://github.com/otazniksk/ShotLite/releases/latest) and install it over the old one; settings are kept.

## Still stuck?

[Open an issue](https://github.com/otazniksk/ShotLite/issues/new) with your Windows version (`winver`), your ShotLite version (tray menu → About ShotLite) and what you did and expected.

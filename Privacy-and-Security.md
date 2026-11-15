# Privacy and security

## No telemetry

ShotLite has no analytics, no tracking, no accounts and no ads. Screenshots and recordings stay on your PC unless you copy, save or upload them yourself.

## Network connections

ShotLite connects to the internet only for these:

| When | Where | What is sent |
|---|---|---|
| Checking for updates (can be turned off) | `api.github.com` | A request for the latest release, with the app version in the user agent |
| Downloading an update | `github.com` (release files) | Nothing but the download request |
| Uploading (only if you set it up) | Your own server | The screenshot and your authorization header |

Text recognition (OCR) runs offline in Windows.

## What is stored on your PC

| What | Where |
|---|---|
| Settings | `%APPDATA%\ShotLite\settings.json` |
| Upload authorization header | In the same file, encrypted with Windows DPAPI for your Windows account; another user or PC can't read it |
| Screenshots | `Pictures\ShotLite` (or your folder) |
| Recordings | `Videos\ShotLite` (or your folder) |
| Start with Windows | `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` |
| The Windows PrtScr setting, only if you agree to turn it off | `HKCU\Control Panel\Keyboard\PrintScreenKeyForSnippingEnabled` |

ShotLite never needs administrator rights.

## Updates

Every update is signed with the project's private key. Before installing, ShotLite checks the signature against the public key built into the app. The signature also covers the version number, so an older release can't be passed off as a new one. A download that doesn't match is never run, and the tray menu reports the failed update.

Even someone who could replace the files on GitHub couldn't push a modified installer to your PC.

## Open source

The whole source code is public under the MIT License: [github.com/otazniksk/ShotLite](https://github.com/otazniksk/ShotLite). Releases are built by GitHub Actions from the tagged source.

To report a security problem privately, use [Report a vulnerability](https://github.com/otazniksk/ShotLite/security/advisories/new) on GitHub rather than a public issue.

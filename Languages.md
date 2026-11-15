# Languages

ShotLite speaks 15 languages:

English · Czech · Dutch · French · German · Hungarian · Italian · Polish · Portuguese (Brazil) · Slovak · Spanish · Ukrainian · Chinese (Simplified) · Japanese · Korean

On first start the language follows Windows: the exact language and country first, then the same language, otherwise English. Change it any time in [Settings → General](Settings#general) → **Language**.

Translations other than English and Slovak were machine-assisted. Corrections from native speakers are very welcome.

## Fix or add a translation

The texts are plain JSON files in the `languages` folder next to `ShotLite.exe` (for the installed version `%LOCALAPPDATA%\Programs\ShotLite\languages`). The file name is the language and country code, e.g. `de-DE.json`.

To add a language:

1. Copy `en-US.json` and name it after the new language, e.g. `ro-RO.json`.
2. Set `"_language"` to the name shown in the list, e.g. `"Română"`.
3. Translate the **values** only. Don't change the keys on the left, and keep placeholders such as `{0}` and line breaks `\n`.
4. Save the file as UTF-8, restart ShotLite and choose the language in the settings.

Settings offer every file found in the folder. A missing key or a broken file never breaks the app: English is built into `ShotLite.exe` and fills any gap.

To share your translation with everyone, open a [pull request](https://github.com/otazniksk/ShotLite/pulls) with the file in `src/ShotLite/languages`, or attach it to an [issue](https://github.com/otazniksk/ShotLite/issues).

Note: an update replaces the built-in language files. A new file of your own (e.g. `ro-RO.json`) is kept, but changes made directly to a built-in file such as `de-DE.json` are overwritten, so keep a copy until they're part of a release.

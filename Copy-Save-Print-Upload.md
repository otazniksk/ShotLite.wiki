# Copy, save, print and upload

The horizontal action bar under the selection finishes the screenshot. Everything you've drawn is included.

| Button | Shortcut | What it does |
|---|---|---|
| Copy | `Ctrl+C`, `Enter`, or a click outside the selection | Copies the image to the clipboard |
| OCR | `Ctrl+Shift+C` | Copies the **text** in the selection; see [Text recognition](Text-Recognition) |
| Save | `Ctrl+S` | Saves to a file |
| Print | `Ctrl+P` | Prints the image |
| Upload | `Ctrl+U` | Uploads to your own server (only when set up) |
| Record | `Ctrl+R` | Records the selected area instead; see [Screen recording](Screen-Recording) |
| Close | `Esc` | Closes without doing anything |

## Copy

The image goes to the clipboard and you can paste it into chat, e-mail, documents or an image editor with `Ctrl+V`.

## Save

- By default `Ctrl+S` opens a save dialog in the screenshots folder (`Pictures\ShotLite`). It remembers the last folder you saved to.
- The file name is the date and time, e.g. `Screenshot_2026-11-15_14-30-05.png`.
- The dialog offers **PNG**, **JPEG** and **BMP**. The default format and JPEG quality are in [Settings → Screenshots](Settings#screenshots).
- With **Save automatically to the folder (no dialog)** turned on, `Ctrl+S` saves straight to the screenshots folder.
- **Open screenshots folder** in the tray menu opens the folder in Explorer.

PNG keeps text and lines sharp and is the best choice for screenshots. JPEG makes smaller files for photos.

## Print

`Ctrl+P` opens the Windows print dialog. The screenshot prints at its real size, or smaller if it doesn't fit on the page.

## Upload to your own server

ShotLite never uploads anywhere by itself. If you have your own server or an image host with an API, you can add an **Upload** button:

1. Open [Settings → Server](Settings#server) and turn on **Enable uploading**.
2. **URL (HTTP POST):** the address that receives the file.
3. **File field name:** the form field for the file (default `file`).
4. **Authorization header** (optional): e.g. `Bearer abc123` or `Client-ID abc123`. It is stored encrypted for your Windows account.
5. **JSON path to the link** (optional): where the link is in the response, e.g. `data.link` or `files.0.url` (numbers pick array items). Leave it empty if the server answers with just the link.

After uploading, the link is copied to the clipboard.

The file is sent as `multipart/form-data`, in the format chosen in the settings (PNG or JPEG). Example response for `data.link`:

```json
{ "data": { "link": "https://img.example.com/abc123.png" } }
```

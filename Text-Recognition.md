# Text recognition (OCR)

Copy the text from anything on the screen: an error message, a scanned document, a video frame, a picture with text, a dialog you can't select text in.

1. Press `PrtScr` and select the text.
2. Press `Ctrl+Shift+C` or click the **OCR** button.
3. The text is in the clipboard, one line per row. Paste it anywhere.

## How it works

ShotLite uses the text recognition built into Windows. It runs **offline**: nothing leaves your PC.

- It reads the languages installed in Windows. To add one: Windows Settings → Time & language → **Language & region** → Add a language. If none of your languages supports OCR, ShotLite tells you what to add.
- Small text is scaled up before recognition, which makes screen text much more reliable.
- [Black-outs](Hiding-Private-Data) are applied first, so hidden text is never copied.

## Tips

- Select just the text, without big pictures or icons around it.
- Works best on ordinary printed text: web pages, documents, error messages, code.
- Decorative fonts, handwriting and logos are usually not recognized.
- Tables come out line by line, not as columns.

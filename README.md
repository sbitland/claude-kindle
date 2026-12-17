# Claude for Kindle

A lightweight, single-file AI chat website designed for e-readers (Kindle, Kobo, Nook, PocketBook, Onyx Boox) and older web browsers. You can try it out here: https://sbitland.github.io/claude-kindle/?v=e

## What it is

- A simple chat page with a Kindle-friendly UI (similar style to kindle-chatgpt.com)
- Big text, high contrast, no animations, no heavy scripts
- Prev/Next page buttons for e-ink screens
- Text size controls (A-, A, A+)
- Saves chat and text size on the device (when the browser supports local storage)
- Works with plain HTML/CSS/JavaScript (no frameworks, no build step)

## Files

- `index.html` - the complete website (all HTML, CSS, and JS in one file)

## Run locally

Open `index.html` directly in a browser, or serve the folder:

```bash
cd /home/sbitland/claude-kindle
python3 -m http.server 8000
```

Then open `http://localhost:8000/`.

## Host it

This is a static site. You can host it anywhere that serves static files, for example:

- GitHub Pages
- Netlify
- Any basic web server

Upload `index.html` (or the whole folder) and point your e-reader browser to the URL.

## Notes

- Messages are sent to free, no-key AI APIs to generate replies.
- The page is not affiliated with or endorsed by Anthropic.
- Do not enter passwords or private personal information into the chat.
- AI replies may be wrong; double-check important information.

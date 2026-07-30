# CompressPDF Pro

A fast, private, browser-based PDF compression tool. No uploads, no login, no API key — everything runs on-device using [pdf-lib](https://pdf-lib.js.org/).

## What's included

- `index.html` — the whole app (self-contained HTML/CSS/JS). This is the one you can open directly in a browser or upload anywhere as a static site.
- `manifest.json` — PWA manifest so the site can be "installed" as an app.
- `sw.js` — service worker enabling offline use after the first visit.
- `assets/` — placeholder folder for the two PWA icons referenced in `manifest.json` (`icon-192.png`, `icon-512.png`). Add your own artwork here before deploying; the app works fine without them, but installability prompts look better with real icons.

## How compression works

1. The PDF is parsed locally with pdf-lib.
2. Embedded JPEG images are decoded in-canvas and re-encoded at a quality/scale that depends on the chosen level (Low / Medium / High / Maximum).
3. The document is re-saved with cross-reference object streams enabled, which shrinks structural overhead even for text-only PDFs.
4. If the result isn't actually smaller (common for already-optimized or text-only PDFs), the original file is kept and the user is told so.

This gives real size reductions for image-heavy PDFs (scans, exported slides, photo-heavy reports). Pure-text PDFs will see smaller — but still real — savings from structural optimization alone. PNG and other non-JPEG images are left untouched to avoid quality/color-space issues.

## Running it

Just open `index.html` in a browser — no build step, no server required. For the PWA install prompt and offline support to work, serve the folder over `https://` (or `localhost`) rather than opening the file directly (`file://`), since service workers require a secure context.

```
npx serve .
```

## Included in this build

- Drag & drop + click-to-upload, file validation, size/page/modified-date preview
- Four compression levels with a live size estimate
- Real in-browser compression + progress bar
- Result card with saved-percentage and download
- Compression history (stored in `localStorage`, clearable)
- Dark mode (persisted, respects system preference by default)
- 6 languages: English, Urdu, Arabic, Spanish, French, German (with RTL layout for Urdu/Arabic)
- Responsive layout, keyboard shortcut (Ctrl/Cmd+O to open file picker), accessible focus states

## Not included yet (from the original roadmap)

Page thumbnail preview/zoom, separate download history, FAQ search, and the future PDF Toolkit tools (merge, split, rotate, etc.) were left out of this first pass to keep the MVP focused — happy to add any of these next.

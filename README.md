# QuickNotes

A mobile-first, Samsung Notes–style web app with:

- **Scheduled Self-Destruct** — pick an exact expiration date & time (or quick-fill presets like `+15m`, `+1h`, `Tonight 11:59 PM`, `Tomorrow 9 AM`, `+7 days`), plus a **Keep permanently** toggle right in the times row. Expired notes are automatically purged on a 1-second sweep and only the destruction timestamp is recorded in the **Destroyed Log**.
- **Camera → QuickNote** — open the camera viewfinder and switch **Add to QuickNote: ON** *before* snapping a picture. Photos are saved directly into a new or latest QuickNote (with real `getUserMedia` camera support and a simulated viewfinder + gallery upload fallback).
- **Rich Notes** — pinning, color accents, search, filter tabs (`All`, `QuickNotes`, `Destructible`, `Pinned`, `Destroyed Log`), interactive checklists, photo attachments, and a freehand **Quick Sketch** pad.

All data is stored locally in the browser via `localStorage`.

## Run locally

Open `index.html` in any modern browser, or enable **GitHub Pages** (`Settings → Pages → Deploy from branch: main / (root)`) to use it on your phone.

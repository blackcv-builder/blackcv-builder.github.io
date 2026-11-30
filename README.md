# BLack CV Builder (ATS)

Arabic / English (RTL) single-page tool that builds ATS-friendly CVs. No build step: open `index.html` or serve the folder (GitHub Pages).

**Live:** https://blackcv-builder.github.io/

## How to use
1. Click **Blank template** (manual, default) or pick a **fictional sample** by field, then edit the CV directly in the preview.
2. Optional: open **AI writing**, paste client data, tick the consent box, and generate (uses the free Pollinations API, 1 request per 45 s).
3. Paste a **job description** to compare keywords in the ATS score.
4. Pick a template (Classic ATS, Modern, Compact), colors, font size. Use **Auto-fit to 2 pages**.
5. **Download PDF** (real text) or print from the browser.

## Features
- Autosave in the browser (localStorage) and **Export / Import JSON** to reopen a client CV later.
- Works offline: fonts are bundled (.ttf files in the repo root).
- Privacy: manual mode never sends data anywhere. AI mode sends the pasted text to a third-party service, so avoid sensitive data.
- Mobile layout, aria labels, focus outlines, reduced-motion support.

Made By BLack

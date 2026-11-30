# Color Me Pretty ♡ — Personal Color Studio

A local-first, responsive personal color analysis app built with HTML5, CSS3 and vanilla JavaScript, now configured as an installable Progressive Web App (PWA).

## Run on your Mac

This project is plain HTML/CSS/JavaScript. **There is no npm build step and no `dist/` folder.**

1. Unzip the project.
2. Open Terminal and move into the `personal-color-app` folder.
3. Start a local server:
   ```bash
   python3 -m http.server 8000
   ```
4. Open `http://localhost:8000` in Google Chrome.
5. Use Chrome's install icon in the address bar, or open `⋮` → **Install Color Me Pretty** (wording may vary).
6. Launch the installed app from Launchpad or keep it in the Dock.

## PWA features

- Web app manifest with standalone display and pastel heart icons (192px and 512px).
- Apple touch icon metadata for adding to the Mac/iOS home screen where supported.
- Service worker caches the app shell and same-origin assets for repeat/offline launches after the first successful load.
- A new service-worker cache version can be used when shipping future updates (increment `CACHE_NAME` in `sw.js`).

## Camera and offline notes

- Camera access requires a secure context: `localhost` during local development or HTTPS when hosted online. Plain remote HTTP will be blocked by the browser.
- The app shell works offline after it has been loaded once while online. Google Fonts and jsPDF are loaded from CDNs; those external services still require internet unless separately bundled locally. The report PDF feature therefore needs internet to load jsPDF.
- Portrait selection, cheek-region sampling and color analysis run locally in the browser; the photo is not uploaded.

## Deploy online

Upload the **contents** of this folder to an HTTPS static host such as Netlify, Vercel static hosting or GitHub Pages. Keep `manifest.webmanifest`, `sw.js`, `icons/` and `assets/` at the same relative paths.

## Project files

- `index.html` — app structure and PWA registration
- `style.css` — responsive pastel styling
- `script.js` — camera, pixel sampling, season heuristic, recommendations and PDF generation
- `manifest.webmanifest` — install metadata and app icons
- `sw.js` — offline app-shell caching
- `icons/` — app icons
- `assets/` — original vector illustrations

## Analysis limitations

The 12-season result is a heuristic styling suggestion, not a scientifically validated diagnosis or probability. Lighting, makeup, camera white balance and display conditions affect skin-color estimates. The user selects the cheek sampling area manually; this is not face recognition.

# Wiggle 🐍

A cute, touch-friendly take on classic Snake, packaged as an installable Progressive Web App (PWA).

- **Swipe** anywhere on the lawn to steer (arrow keys / WASD on desktop, Space to pause)
- **Easy / Normal / Hard** speed picker
- Mixed fruit, chomp sounds with a mute toggle, and a best score saved on the device
- Installs to the home screen and plays offline

## Project layout

```
index.html             the whole game (HTML, CSS and JS in one file)
manifest.webmanifest   PWA manifest (name, colours, icons)
sw.js                  service worker: offline caching
icons/                 app icon (SVG source + PNG sizes, incl. maskable and Apple touch icon)
vercel.json            Vercel headers for the service worker and manifest
```

No build step and no dependencies: it's a static site.

## Deploy on Vercel

1. In Vercel, choose **Add New → Project** and import this GitHub repo.
2. Framework preset: **Other**. Leave Build Command and Output Directory empty.
3. Deploy. Every push to `main` redeploys automatically.

## Install the app

- **Android / Chrome / Edge:** open the site and tap **Install app** on the menu screen (or "Add to Home screen" in the browser menu).
- **iPhone / iPad (Safari):** tap Share → **Add to Home Screen**.

## Run locally

Service workers need `http://localhost` or HTTPS, so serve the folder rather than opening the file directly:

```
npx serve .
# or
python3 -m http.server 8000
```

## Updating

When you change any file, bump `VERSION` in `sw.js` (e.g. `wiggle-v2`) so installed copies pick up the new version.

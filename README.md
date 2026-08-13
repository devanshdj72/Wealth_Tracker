# Devansh Finance OS — PWA

This folder contains everything needed to publish the app as an installable
Progressive Web App via GitHub Pages.

## Files

- `index.html` — the app itself (already wired with manifest + service worker)
- `manifest.json` — PWA metadata (name, icons, theme colour, display mode)
- `sw.js` — service worker (offline caching)
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` — app icons

## Deploy to GitHub Pages

1. Create a new **public** GitHub repository, e.g. `devansh-finance-os`.
2. Upload **all five files above** to the root of that repository
   (drag-and-drop on the GitHub web UI works fine — no need for git CLI).
3. Go to the repo's **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Under **Branch**, choose `main` and folder `/ (root)`, then **Save**.
6. Wait ~1 minute. Your live URL will appear at the top of that Pages
   settings screen — typically:

   ```
   https://<your-github-username>.github.io/devansh-finance-os/
   ```

## Install it as an app

- **Android (Chrome):** open the URL → tap the **⋮ menu** → **Add to Home
  screen** / **Install app**.
- **iPhone (Safari):** open the URL → tap **Share** → **Add to Home
  Screen**. (Note: iOS Safari needs the site opened in Safari specifically,
  not Chrome, for install to appear.)
- **Desktop (Chrome/Edge):** open the URL → click the **install icon** in
  the address bar, or **⋮ menu → Install Finance OS**.

Once installed, it opens full-screen like a native app, works offline
(service worker caches everything after the first load), and keeps your
data in the browser's local storage on that device.

## Important notes

- **Data is per-device, per-browser.** Installing on your phone and later
  opening the same URL on a laptop will NOT show the same data — each
  install has its own local storage. There's no cloud sync built in.
- **After any future update** to `index.html` pushed to GitHub, users may
  need to fully close and reopen the installed app (or the service worker's
  cache-busting will pick it up automatically within a load or two).
- If you ever want to reset the data on a given device, use **Settings →
  Erase all data** inside the app itself.

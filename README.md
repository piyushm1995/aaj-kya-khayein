# Meal Tracker

A mobile-first prototype for logging what you eat. It is a static site with no build step and no backend.

## Features
- **Today:** log meals under morning, afternoon or evening, with a calorie progress bar against a 2,000 kcal goal.
- **Suggest:** a dish for the current time of day, based on what you ate recently. It prefers dishes you haven't had lately and goes lighter after a heavy day. Each suggestion shows ingredients (tap one to mark it "In pantry" or "Need to buy"), the method, "Log as…" and "Another idea".
- **History:** a 30-day calorie chart with a goal line, plus a day-by-day list of dishes.
- **Add dish:** save your own dish with ingredients, calories, time of day and recipe steps.
- Installable as a PWA and works offline after the first visit.
- All data is stored in the browser's `localStorage`, so it stays on that device. "Reset demo data" is at the bottom of History.

## Run locally
```
python3 -m http.server 8000
```
Open http://localhost:8000. The service worker needs `http://localhost` or `https`, so opening the file directly still works but without offline support.

## Deploy free
**GitHub Pages (workflow included)**
1. Create a repo and push this folder to `main`.
2. In the repo go to Settings → Pages → Source → **GitHub Actions**.
3. Each push to `main` deploys to `https://<user>.github.io/<repo>/`.

**Alternatives:** Cloudflare Pages, Netlify or Vercel. Connect the repo with no build command and `/` as the output directory.

## Files
| File | Purpose |
|---|---|
| `index.html` | The whole app (HTML, CSS, JS) |
| `manifest.webmanifest`, `icon.svg` | PWA install metadata and icon |
| `sw.js` | Offline cache (bump `CACHE` when you change files) |
| `.github/workflows/pages.yml` | GitHub Pages deploy |

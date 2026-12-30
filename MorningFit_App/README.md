# MorningFit

Responsive, offline-ready personal workout PWA. No account, database or build step.

## Run locally
From this directory run `python3 -m http.server 8000` and open http://localhost:8000.

## Publish on GitHub Pages
1. Create a GitHub repository (public for free GitHub Pages on a Free plan).
2. Upload the **contents** of this folder to the repository root.
3. In repository Settings > Pages, select Deploy from a branch, `main`, root `/`.
4. Open the published HTTPS URL. Use the browser's Add to Home Screen or Install app option.

Offline support activates after the app has loaded and its service worker has cached files.

History and settings are stored only in that browser. No cross-device sync.

Timer settings: normal/light default 40/20; quick defaults 40/10. Quick routine is 9m10s, normal 30m, light 20m.

Medical note: This app does not diagnose or treat back pain. Modify or stop aggravating movements.

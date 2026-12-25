# NOCTURNE — PWA starter

## What's included
- `index.html` — planner interface
- `manifest.webmanifest` — installable app metadata
- `sw.js` — service worker for app-shell caching/offline shell
- `icons/` — app icons

## Publish it
The app must be served from an HTTPS address (not opened as a local file).

Beginner-friendly option:
1. Create a GitHub account if you don't already have one.
2. Create a new public repository named `nocturne`.
3. Upload all files and the `icons` folder from this package to the repository root.
4. In the repository, open Settings → Pages.
5. Under Build and deployment, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site. Open the published HTTPS address in Safari on your iPhone.
7. In Safari, tap Share → Add to Home Screen. If offered, enable Open as Web App, then tap Add.

## Important
- Planner entries currently use browser localStorage on this device/browser. They are not synced to other devices and can be lost if Safari website data is cleared.
- The service worker caches the app shell; it does not yet provide cloud backup or cross-device sync.
- GitHub Pages can take a few minutes to publish after the first setup.

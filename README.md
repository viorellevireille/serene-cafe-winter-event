# Serené Café — Customer Gift Tracker

A GitHub Pages-ready Progressive Web App for the Tiny Coffee Shop Story winter-event gift investigation.

## Publish with GitHub Pages

1. Create a new GitHub repository (or use an existing one).
2. Upload **the contents of this folder** to the repository root. Keep `index.html`, `manifest.webmanifest`, and `service-worker.js` at the root; keep the `icons` and `backup` folders intact.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the branch (usually `main`) and folder `/ (root)`, then save.
6. Wait for GitHub Pages to publish, then open the URL it provides.

## Install on Android

1. Open the published GitHub Pages URL in Chrome.
2. Open Chrome's menu (⋮).
3. Choose **Install app** or **Add to Home screen**.
4. Confirm. Serené Café will open in its own app window.

## Your tracker data

The current 52-customer roster, 12 gifts, and recorded gift experiments are embedded in the initial app data. The app continues saving changes in the browser on that device. Use **Export backup** regularly to keep a separate copy of your progress.

Important: browser storage on a `file://` page and browser storage on your GitHub Pages URL are separate. The app package includes the current starting investigation data, but any newer changes made only in the old local-file copy will not automatically transfer. Export a fresh JSON backup from the old copy and import it into the hosted app if you have newer progress.

## Files

- `index.html` — tracker app
- `manifest.webmanifest` — PWA metadata and icon declarations
- `service-worker.js` — offline app-shell caching
- `icons/` — standard, maskable, Apple touch, and favicon images
- `backup/` — copy of the current starting backup

# HIGCSE PWA package

This folder contains the installable Progressive Web App version of HIGCSE.

## Important
A PWA cannot be installed by opening `index.html` directly from your computer. It must be served from **HTTPS** (or localhost during development).

## Publish it free with GitHub Pages
1. Sign in to GitHub and create a new repository (for example, `higcse`).
2. Upload the contents of this folder to the repository root: `index.html`, `manifest.webmanifest`, `service-worker.js`, and the `icons` folder.
3. In the repository, open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
5. Wait for GitHub Pages to publish the site. It will provide an HTTPS address.
6. Open that address in Chrome or Edge on Windows. Use the **Install app** button if it appears, or the browser's install icon/menu.
7. On Android, open the HTTPS address in Chrome, then choose **Install app** or **Add to Home screen**.
8. On iPhone, open it in Safari, tap **Share**, then **Add to Home Screen**.

## Local preview
For testing on your own computer, run a local web server from this folder, for example: `python -m http.server 8000`, then visit `http://localhost:8000`. The service worker can run on localhost.

## Data and privacy
HIGCSE stores revision data in the browser on the device. Installing the PWA does not automatically sync data between devices. Use HIGCSE's JSON backup/restore feature to move your data or keep a backup.

## Updating
When you publish a new version, update the `CACHE_NAME` in `service-worker.js` (for example, `higcse-app-v2`) so devices download the new app shell.

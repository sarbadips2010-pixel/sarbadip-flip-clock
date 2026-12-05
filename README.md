# Sarbadip Flip Clock

A single-page clock and productivity toolkit. Includes a Progressive Web App manifest and service worker for offline use after the first successful online visit.

## Deploy on GitHub Pages
Upload **all four files** (`index.html`, `sw.js`, `manifest.webmanifest`, and `icon.svg`) to the repository root, then wait for GitHub Pages to publish. Open the site online once so the service worker can cache the app.

## Install on Windows (Chrome or Edge)
Open the published website, then use the browser's install icon in the address bar or menu → **Install page as app**.

## Offline notes
The app shell and its built-in features work offline after caching. Browser alarms require the app/page to remain open and the device to be awake; a web app cannot guarantee an alarm while the browser is closed or the computer is asleep. Notes and tasks are stored locally in that browser on that device.

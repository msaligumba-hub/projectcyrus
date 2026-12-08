# Building Fund

Phone app for recording building fund collections. It works offline and syncs to a private Google Sheet.

- The app files are in this repository and are served by GitHub Pages.
- Member names and every collection are stored in the Google Sheet, not here.
- The first time someone opens the app, it asks for the Google Sheet link (the Apps Script web app URL ending in /exec) and their access code.
- Shortcut: share the app link with `?connect=` and the web app URL added, and the link is filled in for them.
- When you change `index.html`, also change `VERSION` in `sw.js` so phones load the new version.

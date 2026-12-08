# Building Fund

Phone app for recording building fund collections. It works offline and syncs to a private Google Sheet.

- The app files are in this repository and are served by GitHub Pages.
- Member names and every collection are stored in the Google Sheet, not here.
- To connect the app to the Sheet, paste the Apps Script web app URL into `API_URL` near the top of `index.html`.
- When you change `index.html`, also change `VERSION` in `sw.js` so phones load the new version.

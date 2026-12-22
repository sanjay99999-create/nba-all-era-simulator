# NBA All-Era Time Machine Simulator

A static, client-side NBA era simulator built with vanilla HTML, CSS and JavaScript.

## Run locally

The bundled player database is fetched from `data/player-seasons.json`, so use a local static server rather than opening `index.html` with `file://`:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Publish with GitHub Pages

1. Create a public GitHub repository named `nba-all-era-simulator`.
2. Upload the contents of this folder to the repository root (make sure `index.html` and the `data/` folder are at the root).
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select **main** and **/(root)**, then Save.
6. Wait for the Pages deployment to finish. The site will be available at `https://YOUR-GITHUB-USERNAME.github.io/nba-all-era-simulator/`.

## Player database

`data/player-seasons.json` is bundled with the site and loaded automatically. It was generated from the supplied `Player Per Game.csv` using the application's existing CSV import conventions (including individual team stints; combined TOT/2TM rows are omitted, matching the default “Keep individual mid-season team stints” setting). The app caches the loaded database in IndexedDB for subsequent visits.

The database contains all leagues present in the supplied source file (NBA, ABA and BAA).

## Notes

- No backend, build system, npm or external runtime dependency is required.
- Player data and application source are public when hosted in a public repository.
- Manual CSV/JSON import and database export remain available in the application.
- Browser IndexedDB data is local to each browser/device; the bundled JSON is the common default dataset for all visitors.

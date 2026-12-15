# PVT Calculator

Static web page that calculates black-oil and gas PVT properties (bubble point, Z-factor, Bg, Rs, Bo, densities, viscosities) versus pressure, with charts, a results table, CSV export and a printable report.

Everything runs in the browser. There is no build step and no server.

## Files

- `index.html` – the whole application (inputs, calculation, charts, table, report, help)
- `vendor/chart.umd.js` – Chart.js 4.4.1 (MIT, see `vendor/chart.js-LICENSE.md`)

## Run locally

Open `index.html` in a browser, or serve the folder:

    python3 -m http.server 8000     # then open http://localhost:8000

## Deploy

GitHub: create a repository and upload these files. Vercel: import the repository, framework preset "Other", no build command, no output directory.

# Weather Time Machine

An interactive, static web app that replays historical weather across decades—defaulting to **St. John's, Newfoundland and Labrador, Canada**, with global search for any city worldwide via the free [Open-Meteo](https://open-meteo.com/) Archive & Geocoding APIs (no API key or backend required).

## Features

- **Live Current Weather & Specific Date Lookup**: Clicking or searching any city displays its live present weather (temperature, feels-like, condition, wind/gusts, humidity, today's high/low, and how it compares to the historical average). Use the date picker to look up exact weather for any specific date—historical (back to 1940 via Open-Meteo or 1981 via NASA POWER), recent, today, or up to 16 days ahead.
- **Auto-Updating Rolling 45-Year Archive**: The historical archive window is computed automatically from the current year (the last 45 completed calendar years, e.g., **1981–2025** in 2026, **1982–2026** in 2027), with versioned IndexedDB caching so it refreshes itself every new year.
- **Birthday Weather Replay (Primary View)**: Drag the day-of-year slider (or pick a month/day and optional birth year) to compare temperatures on that exact calendar date across the rolling 45-year archive, with High/Mean/Low toggles, warmest/coldest/windiest/snowiest readouts, and a dynamically computed surprising takeaway.
- **Pick a Picnic Weekend**: Historical weekend comfort rankings based on temperature, dry-day probability, and calm wind odds.
- **Snowmageddon Replay**: Top single-day snowfall/storm events for the selected location, paired with verified St. John's benchmark records (Jan 17–18, 2020: 76.2 cm daily at YYT, 93 cm Mount Pearl, 91 cm Paradise; Mar 8, 2024: 53 cm; Apr 5, 1999: 68.4 cm; Feb 13, 1894: 101.6 cm).
- **Winters Across Decades**: Meteorological winter (Dec–Feb) temperature and snowfall trends grouped by decade.
- **Offline Reference Fallback**: Automatically loads a St. John's reference dataset anchored to Environment Canada 1991–2020 climate normals if the Open-Meteo API is temporarily unreachable.

## Run Locally

No build step is needed. Open `index.html` directly in any browser, or serve it locally:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Live Site

Published via GitHub Pages at: **https://basnetsanskar0.github.io/weather-time-machine/**

## Deploy to GitHub Pages

1. Push your changes to the `main` branch of `basnetsanskar0/weather-time-machine`:

```bash
git push -u origin main
```

2. In your GitHub repository, open **Settings → Pages** and confirm **Build and deployment → Source** is set to **GitHub Actions** (the included `.github/workflows/deploy.yml` also passes `enablement: true` to `actions/configure-pages`).
3. Every push to `main` (or manual `workflow_dispatch`) automatically deploys the site to `https://basnetsanskar0.github.io/weather-time-machine/`.

## Data Attribution

- Historical daily reanalysis & geocoding: [Open-Meteo](https://open-meteo.com/) (ERA5, CC BY 4.0)
- Automatic live fallback reanalysis (when Open-Meteo's free hourly quota is reached): [NASA POWER](https://power.larc.nasa.gov/) (MERRA-2, 1981–2025), cached locally in IndexedDB
- St. John's 1991–2020 reference normals & documented storm benchmarks: Environment and Climate Change Canada

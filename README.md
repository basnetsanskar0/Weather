# Weather Time Machine

An interactive, static web app that replays historical weather across decades—defaulting to **St. John's, Newfoundland and Labrador, Canada**, with global search for any city worldwide via the free [Open-Meteo](https://open-meteo.com/) Archive & Geocoding APIs (no API key or backend required).

## Features

- **Birthday Weather Replay (Primary View)**: Drag the day-of-year slider (or pick a month/day and optional birth year) to compare temperatures on that exact calendar date across 46 historical years (1980–2025), with High/Mean/Low toggles, warmest/coldest/windiest/snowiest readouts, and a dynamically computed surprising takeaway.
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

Published via GitHub Pages at: **https://basnetsanskar0.github.io/Weather/**

## Deploy to GitHub Pages

1. Push your changes to the `main` branch of `basnetsanskar0/Weather`:

```bash
git push -u origin main
```

2. In your GitHub repository, open **Settings → Pages** and confirm **Build and deployment → Source** is set to **GitHub Actions** (the included `.github/workflows/deploy.yml` also passes `enablement: true` to `actions/configure-pages`).
3. Every push to `main` (or manual `workflow_dispatch`) automatically deploys the site to `https://basnetsanskar0.github.io/Weather/`.

## Data Attribution

- Historical daily reanalysis & geocoding: [Open-Meteo](https://open-meteo.com/) (ERA5, CC BY 4.0)
- Automatic live fallback reanalysis (when Open-Meteo's free hourly quota is reached): [NASA POWER](https://power.larc.nasa.gov/) (MERRA-2, 1981–2025), cached locally in IndexedDB
- St. John's 1991–2020 reference normals & documented storm benchmarks: Environment and Climate Change Canada

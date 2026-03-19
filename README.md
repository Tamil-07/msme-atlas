# MSME Atlas 🇮🇳

**India's MSME economy, visualized.**

An open-source interactive choropleth map of India's 3.5 Crore+ registered MSMEs across 787 districts. Explore by state, district, and enterprise classification (Micro / Small / Medium).

[Live Demo →](#) <!-- Add your GitHub Pages URL here -->

---

## What is this?

India has **7.94 Crore** registered MSMEs (as of March 2026) — the backbone of its economy, contributing ~30% of GDP and employing 35+ Crore people. Yet there's no single place where you can *see* this economy — its shape, its concentration, its patterns.

Government dashboards exist, but they're bureaucratic tables rendered in outdated UIs. Media treats MSMEs as a monolith. **MSME Atlas makes the invisible visible.**

## Features

- **Interactive choropleth map** of India colored by MSME density
- **State-level view** → Click any state to see district-level breakdown
- **Filter by type**: All MSMEs, Micro, Small, or Medium enterprises
- **Ranked sidebar** showing top states/districts with proportional bars
- **Enterprise breakdown** strip showing the Micro/Small/Medium split
- **Responsive** — works on desktop and mobile
- **Dark mode** — because data looks better in the dark
- **Zero backend** — pure static site, deployable anywhere

## Data Source

District-wise MSME registration data under **Udyam Registration Portal**, sourced via [data.gov.in](https://data.gov.in) / Kaggle.

| Field | Coverage |
|-------|----------|
| States & UTs | 36 |
| Districts | 787 |
| Total MSMEs | 3,57,49,130 |
| Classification | Micro / Small / Medium |
| Source | Udyam Registration (data.gov.in) |
| Snapshot | 2025 |

The raw data lives in `public/data/msme_data.json` — structured, clean, and ready for anyone to use.

## Tech Stack

- **D3.js** — Choropleth map rendering
- **TopoJSON** — Efficient geographic data
- **Vanilla JS** — No framework overhead
- **CSS** — Custom dark theme, responsive grid
- Pure static HTML — deploy on GitHub Pages, Netlify, or any static host

## Getting Started

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/msme-atlas.git

# Serve locally (any static server works)
cd msme-atlas
npx serve .
# or
python -m http.server 8000
```

Open `http://localhost:8000` and explore.

## Deploy to GitHub Pages

1. Push this repo to GitHub
2. Go to Settings → Pages
3. Set source to `main` branch, root `/`
4. Your atlas is live at `https://YOUR_USERNAME.github.io/msme-atlas`

## Contributing

This is V1. There's a lot more we can add:

- [ ] Gender breakdown (women-led MSMEs)
- [ ] Sector breakdown (Manufacturing / Services / Trading)
- [ ] Social category data (SC/ST/OBC)
- [ ] Time series (growth over years)
- [ ] District-level GeoJSON maps (zoom into states)
- [ ] Search functionality
- [ ] Embed mode for journalists/researchers
- [ ] Data export (CSV/JSON download)

PRs welcome. If you have access to more granular MSME data, please open an issue.

## Data License

The MSME registration data is published by the Government of India under the [Open Government Data License - India](https://data.gov.in/government-open-data-license-india). This project's code is licensed under [MIT](LICENSE).

## Built by

[Your Name](https://github.com/YOUR_USERNAME) — building tools for India's MSME ecosystem.

---

*If you find this useful, give it a ⭐ and share it with someone who cares about India's small businesses.*

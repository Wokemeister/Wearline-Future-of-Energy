# ⚡ Future of Energy

An interactive, single-page comparison of every major energy source over a 50-year lifetime.

## Features
- **One tab per energy source** (15 total: coal, gas, oil, nuclear, SMR, hydro, onshore/offshore wind, solar PV, CSP, geothermal, biomass, wave/tidal, green hydrogen, fusion)
- **Cost in SEK/kWh over 50 years**: construction, operation, fuel, repairs, rebuilds and decommissioning
- **Environmental impact in %** (climate 40%, air/health 25%, land/water 20%, waste 15%; 100% = worst)
- **Area and volume affected** per 1 GW average output
- **Summary tab** with a sortable table and charts
- **Ranking tab** with a slider to weigh cost against environment
- Latest fusion news (as of December 2026)

## Run locally
No build step. Open `index.html` in a browser, or run:

```bash
python3 -m http.server 8000
```

## Publish with GitHub Pages
Push to `main`, then go to **Settings → Pages → Source: GitHub Actions**. The included workflow deploys the site automatically.

## Editing the data
All numbers live in the `D` array (costs, impact scores) and the `GEO` array (area and volume) at the top of the script in `index.html`.

## Disclaimer
Figures are rounded, illustrative estimates for new-build Western projects (about 10 SEK per USD). Carbon taxes, subsidies, grid connection and storage/backup for intermittent sources are not included. Fusion costs are projections.

## License
MIT

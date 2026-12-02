# Global Air Quality Bubbles

A data visualization poem that maps global air quality (AQI) to organic, floating bubbles.

## Overview
I visualize the invisible atmosphere using current data from the Open-Meteo API and particles for major global cities. The number, speed, and color of the particles correspond to the Air Quality Index (US AQI), with different layouts across the experiments.

- **Green**: Good air
- **Yellow/Orange**: Moderate/Sensitive
- **Red/Purple**: Unhealthy/Hazardous

## Data Source
**Open-Meteo Air Quality API**
- Endpoint: `https://air-quality-api.open-meteo.com/v1/air-quality`
- Data license: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), which permits commercial reuse with attribution.
- Attribution: Data provided by Open-Meteo.com
- Service access: The free hosted API is for noncommercial use. This service restriction is separate from the data license; consult the [API documentation](https://open-meteo.com/en/docs/air-quality-api) and [service terms](https://open-meteo.com/en/terms) for current limits and commercial access.

## Bundled World Boundaries

`world-110m.json` contains third-party TopoJSON country and land boundaries used by `globe.html`. Its source URL, dataset version, and redistribution terms are not recorded in this repository. I cannot establish its provenance from the bundled file or Git history. The code's MIT license does not establish a license for these boundaries; their source and terms still need confirmation.

## Technical Details
- **Batching**: Most pages request up to 50 cities per API call; minimalist requests cities individually in groups of five.
- **Refresh**: Index and minimalist refresh every ten minutes. Hive, attractor, and globe fetch once on load.
- **Rendering**: HTML5 Canvas with a custom particle system.
- **Globe**: D3.js and TopoJSON client are loaded from CDNs; the other pages do not use them.
- **Limits**: Internet access is required for live data. There are no pollutant breakdowns, historical trends, or city search. Hive and globe omit unavailable readings while retaining valid zeros; other experiments may omit zero readings and have limited error handling.

## Running Locally
No build step required. Simply serve the directory:
```bash
python3 -m http.server 8000
```
Then navigate to `http://localhost:8000/`.

## License

Code: [MIT](../LICENSE). API data and bundled boundaries are separate from the code license, as described above.

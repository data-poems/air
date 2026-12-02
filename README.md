# AIR

I map air quality for a fixed list of 98 major cities using floating particles and US AQI data from Open-Meteo. The main page requests fresh data every ten minutes; click or tap a city to focus on its particle cluster.

[Live site](https://dr.eamer.dev/datavis/poems/air/)

## Features

- **Live data**: Open-Meteo Air Quality API
- **98 cities**: A fixed global selection from Beijing to São Paulo
- **Updates**: Data requests every ten minutes on the main page
- **Interactive map**: Pan, zoom, and click to focus on a city and its AQI
- **Color coding**:
  - Green (0-50): Good
  - Yellow (51-100): Moderate
  - Orange (101-150): Unhealthy for sensitive groups
  - Red (151-200): Unhealthy
  - Dark red (201-300): Very unhealthy
  - Purple (301+): Hazardous

## Technical Stack

- **Vanilla JavaScript**: No frameworks
- **Canvas API**: Particle rendering
- **Open-Meteo API**: Real-time AQI data
- **D3.js and TopoJSON client**: Geographic rendering in `dev/globe.html` only, loaded from CDNs

## Files

- `index.html` - Main visualization
- `air_bubbles.html` - Alternate bubble view
- `hive/` - Regional hive visualization
- `dev/` - Five experimental pages: index, attractor, globe, hive, and minimalist
- `social-card.jpg` - Open Graph image

## Local Development

```bash
python3 -m http.server 8000
# Visit http://localhost:8000
```

## Data Source

Data provided by [Open-Meteo](https://open-meteo.com/en/docs/air-quality-api), under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Data licensing is separate from access to the hosted API: CC BY allows commercial reuse with attribution, while the free API service is restricted to noncommercial use. Consult the [service terms](https://open-meteo.com/en/terms) for access limits and commercial use.

The bundled `dev/world-110m.json` boundaries are third-party data, separate from the code license. The repository does not record their original source, version, or redistribution terms; see [development data notes](dev/README.md#bundled-world-boundaries).

## Current Limits

The pages require an internet connection for AQI requests, and the globe also needs its CDN scripts. These are visualizations of current US AQI, without pollutant breakdowns, historical trends, or city search. City lists and interactions differ across experiments. The hive, attractor, and globe pages fetch once on load; the main, bubble, development index, and minimalist pages refresh every ten minutes.

The hive and globe pages omit unavailable readings and display an unavailable count; the globe average uses available readings only. Other experiments still have limited error handling and may omit missing or zero readings. The displayed average is a simple mean of the cities shown, not a population-weighted global index.

## License

Code: [MIT](LICENSE). API data and bundled boundaries have separate terms as described above.

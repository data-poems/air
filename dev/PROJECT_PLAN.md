# Global Air Quality Bubbles - Project Plan

## Objective
I visualize current air quality data (US AQI) from major cities worldwide using floating particles and the Open-Meteo Air Quality API.

## Architecture
- **Frontend**: Standalone HTML pages with Canvas API for particle rendering; the globe uses D3.js and TopoJSON client.
- **Data Source**: Open-Meteo Air Quality API. Data licensing and service access restrictions are separate; see [data notes](README.md#data-source).
- **Style**: Minimalist, dark mode, neon accents.

## Current Status
- [x] Basic visualization loop.
- [x] Particle system linked to AQI values.
- [x] Responsive canvas.
- [x] Data fetching from Open-Meteo.
- [x] Optimization: Implemented request batching to support more cities.
- [x] Main page expanded to a fixed list of 98 cities; experiments use different city lists.
- [x] Main, bubble, development index, and minimalist pages request updates every ten minutes.
- [x] Pan, zoom, and city focus on the main page.
- [x] Hive, attractor, globe, and minimalist experiments.

## Current Limits

City search, pollutant breakdowns, and historical trends are not implemented. Hive, attractor, and globe fetch data once on load. Other experiments vary in error handling and interactions; none of these pages stores historical data. I have not measured performance for larger city lists or on low-end devices.

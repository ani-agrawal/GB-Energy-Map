# GB Energy Map

Interactive map of Great Britain's electricity grid — generators, Grid Supply
Points, and half-hourly demand and generation flows across 510 days
(1 Jan 2025 – 25 May 2026).

## [Download the map (zip, ~96 MB)](https://github.com/ani-agrawal/GB-Energy-Map/releases/latest/download/GB-Energy-Map.zip)

Unzip it, then follow **Running the map** below.

## Running the map

The map is a single HTML file plus a `data/` folder it loads day-by-day, so it
must be served over HTTP (browsers block those data requests on `file://`).
You need Python 3, which is preinstalled on macOS and most Linux systems.

**macOS** — double-click `start_map.command`. The first time, macOS may block
it: right-click the file, choose *Open*, then *Open* again.

**Windows** — double-click `start_map.bat` (install Python from python.org if
prompted).

**Any OS, manually:**

```bash
cd GB-Energy-Map
python3 -m http.server 8090
# open http://localhost:8090/gsp_generator_map.html
```

Keep the terminal window open while using the map; close it (or Ctrl-C) to
stop. An internet connection is needed for the background map tiles.

## Features

- 577 generators, 534 of them plotted by fuel type (wind, CCGT, nuclear,
  solar, battery, etc.)
- 336 GSP regions with merged boundary polygons aligned to Elexon settlement
- Search bar covering GSPs, GSP groups, and all BM Units — physical sites zoom
  and highlight; ~1,000 virtual/trading units are listed for lookup
- **Demand** — half-hourly per-GSP net flow choropleth with date picker and
  playback; red = net import, blue = net export. Click any GSP for daily
  totals, the current settlement-period breakdown, and a demand sparkline
- **Generation** — half-hourly per-BM-Unit metered output, sized and coloured
  by fuel or output
- GSP substations, gnodes, and capacity heatmap as toggleable layers

## Data sources

| Source | What it provides |
|--------|-----------------|
| [NESO](https://www.neso.energy/data-portal) | GSP region boundaries, substation/gnode coordinates |
| [Elexon BMRS API](https://data.elexon.co.uk) | BMU reference data (fuel types, capacities, GSP groups) |
| [OSUKED Power-Station-Dictionary](https://github.com/OSUKED/Power-Station-Dictionary) | Generator BMU → lat/lon mapping |
| [REPD](https://www.gov.uk/government/publications/renewable-energy-planning-database-monthly-extract) | Renewable generator locations |
| P114 settlement files (C0301 / C0421) | Half-hourly metered demand per GSP and output per BM Unit |

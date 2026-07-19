# Zambia Rural Electrification Master Plan 2025–2030 — Geospatial Explorer

An interactive district-level map of Zambia's planned electrification technologies,
recreated from the **Rural Electrification Master Plan for Zambia 2025–2030** (Rural
Electrification Authority / Ministry of Energy).

**Live map:** _add your GitHub Pages URL here once published_

## What it shows

A choropleth of all 116 Zambian districts with four switchable technology views,
extracted from Annexes I–VII of the master plan:

| Technology | Coverage | Projected connections | Investment |
|---|---|---|---|
| ☀ Solar Home Systems (default) | 115 districts | 1,440,007 | $288.0M |
| ⚡ Grid expansion | 101 districts · 3,439 areas | 739,560 | $621.8M |
| 🔋 LV mini-grids | 98 districts · 1,421 areas | 239,625 | $447.6M |
| 🏭 MV mini-grids | 10 districts · 11 areas | 88,679 | $162.5M |

Features: hover for a per-district summary, click for a full technology breakdown and
the list of named settlements, and a searchable / filterable / sortable data table of
every planned settlement. Works in light and dark mode.

## Note on Solar Home Systems

The master plan identifies **Solar Home Systems at the district level** (projected
connections per district), whereas grid, LV and MV mini-grid areas are named individual
settlements. The plan does not publish per-settlement coordinates, so the **district**
is the mapped unit — not exact points.

## Data sources

- **Electrification data:** Rural Electrification Master Plan for Zambia 2025–2030
  (For Review draft), Annexes I–VII.
- **District boundaries:** [geoBoundaries](https://www.geoboundaries.org) ADM2 (2020),
  116 districts.
- **Basemap tiles:** © OpenStreetMap contributors, © CARTO.

Parsed totals reconcile to the report's own figures (e.g. grid = 739,560 connections,
matching Table 10). One source typo was corrected: Annex VII's "Western / Monze" is
Mongu (Monze is a Southern Province district).

## Technical notes

`index.html` is fully self-contained (Leaflet and all data embedded); it needs an
internet connection only for the background basemap tiles. `.nojekyll` tells GitHub
Pages to serve the files as-is.

> This map is derived from a draft ("For Review") version of the plan; figures may
> change in the final published document.

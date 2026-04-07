# Full Global Network

Interactive world map for visualizing VPN server infrastructure. Built with vanilla HTML, CSS, and D3.js — no build tools or frameworks required.

---

## Overview

The interface consists of two parts: an interactive SVG world map on the left and a collapsible region panel on the right. Clicking a region highlights the corresponding countries and zooms the map. Clicking a server node on the map opens its details and syncs the panel selection.

On mobile the panel becomes a bottom sheet that can be expanded by tapping the handle.

---

## Structure

```
project/
├── index.html        # Main application file
└── countries.json    # Server and region data
```

All logic is contained in `index.html`. The `countries.json` file is the single source of truth for regions, server locations, and country highlight codes.

---

## Data format

`countries.json` is an array of region objects. Each region has the following shape:

```json
{
  "id": "eu",
  "name": "Европа",
  "color": "#3b82f6",
  "focus": [15, 50],
  "countries": [276, 250, 826],
  "nodes": [
    { "n": "London", "c": [-0.12, 51.50] }
  ]
}
```

| Field       | Type       | Description                                                        |
|-------------|------------|--------------------------------------------------------------------|
| `id`        | string     | Unique region identifier used for CSS class names and DOM IDs      |
| `name`      | string     | Display name shown in the panel                                    |
| `color`     | string     | Hex color for country highlights, arcs, and node markers           |
| `focus`     | [lon, lat] | Map center point used when zooming to this region                  |
| `countries` | number[]   | ISO 3166-1 numeric country codes to highlight when region is active |
| `nodes`     | object[]   | List of server locations (see below)                               |

Each node inside `nodes`:

| Field | Type       | Description                        |
|-------|------------|------------------------------------|
| `n`   | string     | City or location name              |
| `c`   | [lon, lat] | Longitude and latitude coordinates |

---

## Adding a server

1. Open `countries.json`
2. Find the relevant region object
3. Append a new entry to its `nodes` array:

```json
{ "n": "Warsaw", "c": [21.01, 52.23] }
```

The node will appear on the map and in the panel automatically. No other changes needed.

---

## Adding a region

Add a new object to the root array in `countries.json`:

```json
{
  "id": "oc",
  "name": "Океания",
  "color": "#06b6d4",
  "focus": [140, -25],
  "countries": [36, 554],
  "nodes": [
    { "n": "Sydney",    "c": [151.20, -33.86] },
    { "n": "Auckland",  "c": [174.76, -36.86] }
  ]
}
```

Country codes must be ISO 3166-1 numeric. A reference list is available at [datahub.io/core/country-codes](https://datahub.io/core/country-codes).

---

## Country highlight note

Country highlighting uses a numeric ID lookup built at init time (`countryElMap`). This avoids a known issue with the TopoJSON world atlas where some country IDs are stored with leading zeros (e.g. `"036"` for Australia). Always use plain integers in the `countries` array — do not pad with zeros.

---

## Dependencies

Loaded from CDN, no installation required.

| Library           | Version | Purpose                              |
|-------------------|---------|--------------------------------------|
| D3.js             | 7.8.5   | SVG rendering, projections, zoom     |
| TopoJSON Client   | 3.0.2   | Decoding world atlas geometry        |
| World Atlas       | 2       | Country boundary data (110m resolution) |

CDN source: `cdnjs.cloudflare.com`

---

## Zoom and navigation

| Action                    | Result                              |
|---------------------------|-------------------------------------|
| Drag map                  | Pan freely                          |
| `+` / `-` buttons         | Zoom in / out                       |
| Reset button (`⊙`)        | Return to default view, clear selection |
| Click region in panel     | Zoom to region, highlight countries |
| Click region again        | Collapse, reset map                 |
| Click node in panel       | Fly to city, flash marker           |
| Click node on map         | Show tooltip, expand panel          |

---

## Responsive behavior

- **Desktop** (> 800px): map and panel side by side
- **Mobile** (<= 800px): map fills upper portion, panel anchors to bottom as a sheet. Tapping the handle bar toggles between collapsed and expanded state. Node grids switch from 2 to 3 columns.

---

## Statistics

The country and location counters in the panel header are computed automatically from `countries.json` at load time:

- **Countries** — count of unique values across all `countries` arrays (`new Set`)
- **Locations** — sum of all `nodes` arrays

Editing the data file is sufficient to keep the numbers accurate.

---

## License

MIT

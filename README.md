# Ramp Steer Dashboard

Interactive web dashboard for ramp steer vehicle-dynamics KPI evaluation, built with Next.js 16, React 19, TypeScript, and Tailwind CSS v4. A modern replacement for the Python/Plotly static-report generator (`Ramp_steer_Dashboard/dashboard.py`).

## Features

- **Drag & drop a `dashboard_data.json`** (same format the Python tool uses) — every KPI tile, vehicle field, and chart updates instantly, all client-side.
- **KPI summary tiles** — steering gradient, understeer gradient, yaw rate gain, roll gradient, max sideslip, hysteresis; unknown extra KPIs in the file are shown too.
- **Interactive SVG charts** — crosshair hover with value tooltips, plus a per-chart table view for accessibility.
- **Dark mode** — follows the system theme automatically.
- Bundled demo dataset (`data/demo-data.json`) loads on startup; a "Reset to demo" button appears after an upload.

## Prerequisites

- **Node.js**: Version 18.18 or later is recommended.
- **npm**: Comes with Node.js.

## Run it

```bash
npm install
npm run dev
```

Then open http://localhost:3000 (or the port shown in the terminal).

Production build:

```bash
npm run build
npm start
```

## Data format

```json
{
  "vehicle": { "vehicle_name": "...", "mass_kg": 1580, ... },
  "kpi": { "steering_gradient": { "value": 24.6, "unit": "deg/g" }, ... },
  "plots": {
    "lateral_acceleration": [ ... ],   // x-axis, required
    "steering_angle": [ ... ],
    "yaw_rate": [ ... ], ...
  }
}
```

Any extra numeric series under `plots` gets its own chart automatically.

## Multi-configuration format

To compare several setups (e.g. Passive / TV / RWS / TV + RWS) on one dashboard, use:

```json
{
  "vehicle": { "vehicle_name": "...", "vehicle_speed_kmh": 100, "mu": 1.0, "source": "Carsim", ... },
  "targets": { "steering_gradient": 22.0, "yaw_rate_gain": 7.0, ... },
  "configurations": [
    { "name": "Passive", "kpi": { ... }, "plots": { ... } },
    { "name": "TV",      "kpi": { ... }, "plots": { ... } }
  ]
}
```

- Each configuration gets a fixed color, a toggle chip, an overlay line on every chart, and a column in the KPI comparison table.
- `targets` (optional) sets the 100% reference ring of the KPI radar; without it, the first configuration is used as the baseline.
- The original single-run format (top-level `kpi` + `plots`) still works and renders as one configuration.

## Data sources & analysis

- Each configuration can declare a `"source"` (e.g. `"Carsim"` or `"Real vehicle"`). When a file contains more than one source, checkbox filters appear and only runs from the enabled sources are shown in the KPIs, radar, analysis, and charts. The first source in the file is enabled by default.
- The **Analysis** panel appears whenever ≥2 runs are visible: pick a baseline and every other run shows its per-KPI change in %, with a green ✓ / red ✗ marking whether the value moved closer to or further from the KPI target (when `targets` are defined), plus auto-generated highlights of the biggest changes.

## Design system

Styled after the "Career-Ops / Modern Editorial Developer CLI" archetype: Instrument Serif editorial headings, Inter UI text, monospaced `//` metadata tags and tabular numerals, warm stone-paper light theme, deep-obsidian dark theme, burnt-orange brand accent (`#D5742E`), dot-grid background, and a sidebar shell with a light/dark toggle (persisted; `?theme=light|dark` URL override supported). Chart series keep a separate colorblind-validated categorical palette so data colors never collide with the brand accent; score pills use emerald/amber/red semantic tones.

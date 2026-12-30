# Vigil

**Pulse, measured.**

**Live demo:** https://ershaurya0227.github.io/vigil/

Vigil is an uptime instrument that runs entirely in your browser — no backend and no build step. It combines live browser probes, a heartbeat signal trace, an incident lifecycle, SLO and error-budget maths, and alert rules in a single `index.html`.

![Vigil on desktop](docs/screenshots/v3-desktop.png)

## Features

- **Live probes** — check services directly from the browser and see their current pulse.
- **Heartbeat trace** — a signal view of recent checks, so changes in health are easy to spot.
- **Status view** — a clear summary of what is up, degraded, or down.
- **Incident lifecycle** — follow an outage from detection through to resolution.
- **SLOs and error budgets** — reliability maths alongside the live signal, not in a separate report.
- **Alert rules** — define when Vigil should raise the alarm.
- **Responsive** — the same instrument, usable on mobile.

## Screenshots

### Desktop

![Vigil desktop view](docs/screenshots/v3-desktop.png)

### Status

![Vigil status view](docs/screenshots/v3-status.png)

### Alerts

![Vigil alerts view](docs/screenshots/v3-alerts.png)

### Mobile

![Vigil mobile view](docs/screenshots/v3-mobile.png)

## Run it locally

Open `index.html` in a browser, or serve the folder with any static file server, for example:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

Because probes run from the visitor's browser, results reflect reachability from that browser and network.

## Repository structure

```text
.
├── index.html                  # The whole app
├── README.md
└── docs/
    └── screenshots/
        ├── v3-desktop.png
        ├── v3-status.png
        ├── v3-alerts.png
        └── v3-mobile.png
```

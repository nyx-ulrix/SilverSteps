# SilverSteps: Ageing Well in Place

**Which footpaths do seniors in Singapore's HDB towns depend on most, what is wrong with them, and which fix helps the most people?**
SilverSteps models senior (65+) walking trips across every HDB town, checks the busiest paths for barriers against the BCA Code on Accessibility 2025, and ranks fixes by how many senior trips each one would help. Residents can correct the findings, draw the routes they really walk, and report problems from their phone.

Live: **[silversteps.liewjiaen.com](https://silversteps.liewjiaen.com)** (resident reporting site at [/report](https://silversteps.liewjiaen.com/report))

![SilverSteps demo](docs/media/demo.gif)

> Everything is **modelled**, not counted: senior numbers per block are spread from SingStat subzone totals, and trips come from a gravity model over the OpenStreetMap walking network. No individual movement data is used.

## Skills demonstrated

- **Languages:** TypeScript, Python, SQL
- **Frameworks and libraries:** React 19, Vite, MapLibre GL, FastAPI, SQLAlchemy 2, Pydantic, OSMnx, NetworkX, GeoPandas, Shapely, Anthropic SDK (structured outputs, vision)
- **Techniques:** geospatial data engineering (graph routing over OSM, point-in-polygon, polyline encoding), gravity-model trip simulation, rule-based accessibility auditing against a building code, LLM vision audits of Street View imagery, LLM consolidation of crowd reports with structured output and caching, bring-your-own-key AI, rate limiting and input validation at the API boundary, accessible UI (keyboard, screen reader, reduced motion, colour-blind-safe palette), Docker deployment

## Contents

- [Architecture](#architecture)
- [Features](#features)
- [Tech stack](#tech-stack)
- [Screenshots](#screenshots)
- [Quick start](#quick-start)
- Docs: [Method](docs/METHOD.md) · [API reference](docs/API.md) · [Guides](docs/GUIDE.md) · [Troubleshooting and FAQ](docs/TROUBLESHOOTING.md)
- PDFs: [Pitch](docs/SilverSteps_Pitch.pdf) · [Data sources](docs/SilverSteps_Data_Sources.pdf) · [Tech and method](docs/SilverSteps_Tech_and_Method.pdf)

## Architecture

```mermaid
flowchart LR
  subgraph Offline["Offline data pipeline (Python, run by the maintainer)"]
    OSM[(OpenStreetMap<br/>walk network)] --> B[build.py<br/>blocks, seniors,<br/>gravity-model trips,<br/>barriers, ranked gaps]
    GOV[(data.gov.sg<br/>HDB, subzones,<br/>hawkers, clinics)] --> B
    SS[(SingStat<br/>residents by age)] --> B
    B --> SV[streetview_refs.py<br/>nearest panorama]
    SV --> V[vision.py<br/>Claude checks Street View<br/>photos of busy paths]
    V -->|REBUILD=1| B
  end
  B --> DATA[/web/public/data<br/>static JSON per town/]

  subgraph Browser
    APP[React + MapLibre<br/>main site]
    REP[React<br/>/report companion]
    KEY[(localStorage<br/>visitor's Anthropic key)]
  end

  DATA --> APP
  subgraph Server["FastAPI (one container on Deployer)"]
    API[/api: feedback, routes,<br/>reports, clusters,<br/>geocode, health/]
    STATIC[static files + SPA fallback]
  end
  STATIC --> APP & REP
  APP <-->|corrections, drawn routes,<br/>report clusters| API
  REP -->|new report + photo| API
  KEY -.X-Anthropic-Key header.-> API
  API <--> DB[(MariaDB on Deployer<br/>SQLite locally)]
  API -.visitor's key, per request.-> CL[Claude API<br/>cluster summaries]
  API --> OM[OneMap<br/>postal code search]
```

The heavy lifting happens offline: `pipeline/build.py` turns open data into about 70 MB of per-town JSON that the site loads as static files. The server is small: it stores what residents add (corrections, routes, reports with photos), groups nearby reports, and asks Claude to summarise each group using the visitor's own key.

## Features

**Main site** (`/`)
- **Every HDB town** on one map, with a national "worst gaps" list and a town picker.
- **Hotspots:** areas where many modelled senior trips meet barriers, ranked.
- **Fixes:** every barrier on a busy path, ranked by senior trips helped, with the fix, likely owner (Town Council, HDB or LTA), effort, the BCA Code clause it fails and a Street View link. Sort by biggest impact, most seniors helped, most reported by residents or quick wins.
- **Who it's for:** filter to barriers that matter most for people with mobility aids or low vision.
- **Routes:** the modelled routes from any block to hawkers, bus stops, clinics, parks and more, with likelihood and length.
- **Photo-checked:** the busiest paths were checked by Claude against Street View photos for things OSM rarely records (no shelter, no handrails, obstructions, missing tactile paving).
- **Resident corrections:** mark a finding correct or wrong, add a missed barrier, or draw the route you really walk. Corrections re-rank the fixes on the spot.
- **Resident reports:** live clusters of reports from the companion site, with photos, matched to modelled barriers, and an AI summary plus suggested fix per cluster.
- **Bring-your-own AI key:** AI summaries use the visitor's own Anthropic key: a popup asks for it the first time they click **Summarise with AI**, and it stays only in their browser.
- Light and dark map, keyboard navigation, screen-reader labels, shareable URLs (`#ang-mo-kio/fixes/mobility`).

**Resident companion** (`/report`)
- Large-text, phone-first form: what's wrong, where (GPS, map pin or postal code), an optional photo and description.
- Drafts survive closing the page; the report appears on the main map within seconds.

## Tech stack

| Layer | Tech |
|---|---|
| Web | React 19, TypeScript 7, Vite 8, MapLibre GL 6, Phosphor icons, Public Sans |
| Server | Python 3.12, FastAPI, SQLAlchemy 2, Pydantic 2, Uvicorn, Anthropic SDK |
| Database | MariaDB (Deployer), SQLite (local) |
| Pipeline | OSMnx, NetworkX, GeoPandas, Shapely, pandas, Anthropic SDK (vision), Google Street View metadata API |
| Deploy | Docker (multi-stage: Node build, Python runtime) on Deployer, `deploy/deployer.json` |

## Screenshots

| | |
|---|---|
| ![National overview](docs/media/overview.png) National overview | ![Hotspots in a town](docs/media/hotspots.png) Hotspots in a town |
| ![Ranked fixes](docs/media/fixes.png) Ranked fixes | ![One fix in detail](docs/media/fix-detail.png) One fix in detail |
| ![Modelled routes](docs/media/routes.png) Modelled routes | ![Resident reports](docs/media/reports.png) Resident reports |
| ![A report cluster](docs/media/cluster.png) A report cluster | ![Bring-your-own AI key](docs/media/ai-key.png) Bring-your-own Anthropic key |
| ![About the model](docs/media/about.png) About the model | ![Phone layout](docs/media/mobile.png) Phone layout |

<img src="docs/media/report-companion.png" width="300" alt="Resident reporting site on a phone">

Full screen recording: [docs/media/demo.mp4](docs/media/demo.mp4)

## Quick start

Prerequisites: Node 22+, Python 3.12+.

```bash
# 1. Web (uses the prebuilt data already in web/public/data)
cd web && npm ci && npm run build && cd ..

# 2. Server: serves web/dist and the API on http://localhost:8000 (SQLite, no setup)
python -m venv server/.venv
server/.venv/Scripts/pip install -r server/requirements.txt    # bin/pip on macOS/Linux
cd server && .venv/Scripts/uvicorn app:app --port 8000
```

For hot-reload development run `npm run dev` in `web/` alongside the server (Vite proxies `/api` to port 8000). To rebuild the data from scratch see [Guides: rebuild the data](docs/GUIDE.md#rebuild-the-data).

Tests:

```bash
cd server && .venv/Scripts/pip install pytest httpx && .venv/Scripts/python -m pytest -q
cd web && npm run check     # logic self-checks
```

## Configuration

| Variable | Where | Needed for |
|---|---|---|
| `DATABASE_URL` | server, optional | MariaDB/MySQL URL. Otherwise `DEPLOYER_DB_<SOURCE>_URL` is auto-detected, else SQLite |
| `STATIC_DIR` | server, optional | Folder of the built site (default `web/dist`) |
| `GOOGLE_MAPS_API_KEY` | pipeline only | Street View metadata and photos |
| `ANTHROPIC_API_KEY` | pipeline only | Photo checks in `vision.py`. **The web app never uses a server key**: visitors bring their own |

See [`.env.example`](.env.example).

## Data sources

OpenStreetMap (BBBike Singapore extract), data.gov.sg (HDB property information, HDB building footprints, Master Plan 2019 subzones, Census 2020 dwelling type, hawker centres, CHAS clinics, eldercare services), SingStat residents by subzone and age (June 2025), Google Street View, OneMap. Details in [Data sources (PDF)](docs/SilverSteps_Data_Sources.pdf).

## Deploy

Runs on Deployer as project `silversteps` from the `Dockerfile` (one container: Vite build served by FastAPI). `deploy/deployer.json` describes it for on-demand start. Pushes to `main` redeploy automatically.

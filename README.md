# SilverSteps: Ageing Well in Place

**Finds the footpath fixes that would help the most seniors in Singapore's HDB towns.**

[Live site](https://silversteps.liewjiaen.com) · [Report a problem](https://silversteps.liewjiaen.com/report) · [Method](docs/METHOD.md) · [Implementation](docs/IMPLEMENTATION.md) · [Architecture](docs/ARCHITECTURE.md) · [API](docs/API.md) · [Decisions](docs/DECISIONS.md)

![Python 3.12](https://img.shields.io/badge/Python_3.12-3776AB?logo=python&logoColor=white)
![TypeScript 7](https://img.shields.io/badge/TypeScript_7-3178C6?logo=typescript&logoColor=white)
![React 19](https://img.shields.io/badge/React_19-087EA4?logo=react&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-00796B?logo=fastapi&logoColor=white)
![MapLibre GL](https://img.shields.io/badge/MapLibre_GL-396CB2?logo=maplibre&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?logo=mariadb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-1D63ED?logo=docker&logoColor=white)

A missing ramp matters more on a path that thousands of older people use than on one that few do. SilverSteps helps town planners see the difference. It models where residents aged 65 and over walk, checks those paths against the BCA Code on Accessibility 2025, and ranks each fix by the trips it would help. Residents can correct the findings, draw their real routes and report problems from a phone.

![SilverSteps demo](docs/media/demo.gif)

[Full recording](docs/media/demo.mp4). Built for the **AI for the Built Environment & Urbanism Hackathon 2026**, starting on 31 October 2026.

> Every number is **modelled**, not counted. Senior numbers are spread from SingStat totals, and trips come from a gravity model on OpenStreetMap. No individual movement data is used.

The published build covers 31 planning areas, 10,068 HDB blocks and 121,846 path segments, and lists 6,770 gaps.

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
- **Bring-your-own AI key:** AI summaries use the visitor's own Anthropic key: a popup asks for it the first time they click **Summarise with AI**. It is saved only in their browser and is sent with their own summary requests.
- Light and dark map, keyboard navigation, screen-reader labels, shareable URLs (`#ang-mo-kio/fixes/mobility`).

**Resident companion** (`/report`)
- Large-text, phone-first form: what's wrong, where (GPS, map pin or postal code), an optional photo and description.
- Drafts survive closing the page; the report appears on the main map within seconds.

### Screenshots

| | |
|---|---|
| ![National overview](docs/media/overview.png) National overview | ![Hotspots in a town](docs/media/hotspots.png) Hotspots in a town |
| ![Ranked fixes](docs/media/fixes.png) Ranked fixes | ![One fix in detail](docs/media/fix-detail.png) One fix in detail |
| ![Modelled routes](docs/media/routes.png) Modelled routes | ![Resident reports](docs/media/reports.png) Resident reports |
| ![A report cluster](docs/media/cluster.png) A report cluster | ![Bring-your-own AI key](docs/media/ai-key.png) Bring-your-own Anthropic key |
| ![About the model](docs/media/about.png) About the model | ![Phone layout](docs/media/mobile.png) Phone layout |

<img src="docs/media/report-companion.png" width="300" alt="Resident reporting site on a phone">

### Skills demonstrated

| Skill | Where to look |
| --- | --- |
| Geospatial data engineering | [`build.py`](pipeline/build.py) joins census, housing and map data that share no common key |
| Graph algorithms | Dijkstra with a senior walking cost, a gravity model and union-find, all in `build_town` |
| Turning a building code into rules | The `BARRIERS` and `RULES` tables tie each check to its clause |
| Computer vision with an LLM | [`vision.py`](pipeline/vision.py) uses a fixed schema, confidence limits and a cache that can resume |
| API design and validation | [`server/app.py`](server/app.py) checks input, limits requests and never logs a visitor's key |
| Testable front-end logic | [`logic.ts`](web/src/logic.ts) is pure functions with [self-checks](web/src/logic.check.ts) |
| Honest modelling | [Method](docs/METHOD.md#limits) states the assumptions, and a missing map tag is shown as "needs field check", not as a barrier |

## How it works

```mermaid
flowchart LR
  subgraph Offline["Offline pipeline"]
    SRC[("Census, housing<br/>and map data")] --> S["Estimate seniors<br/>in each block"]
    S --> T["Route and share<br/>weekly trips"]
    T --> A["Check paths<br/>for barriers"]
    PH["Street View photos<br/>checked by Claude"] --> A
    A --> R["Group and rank<br/>the gaps"]
  end
  R --> DATA[("Static JSON<br/>per town")]
  DATA --> WEB["Map site<br/>React and MapLibre"]
  WEB <-- "corrections, routes" --> API["FastAPI"]
  REP["Resident report page"] -- "problem and photo" --> API
  API <--> DB[("MariaDB")]
  API -. "visitor's key" .-> AI["Claude<br/>report summaries"]
```

1. SingStat totals are spread over HDB blocks by number of flats.
2. Each block's trips are shared between nearby places. Closer places get more, and steps and crossings count as extra distance.
3. Adding up the trips gives each path its weekly senior footfall.
4. Paths are checked against map tags and, on the busiest ones, Street View photos.
5. Touching problems of one kind become one gap, ranked by footfall × severity.

[Implementation](docs/IMPLEMENTATION.md) explains each step with pseudocode and a worked example.

## Engineering trade-offs

| Choice | Benefit | Cost |
| --- | --- | --- |
| [Model computed offline](docs/DECISIONS.md#adr-1-compute-the-model-offline) | Small server, and a map that works without the API | About 70 MB of data in the repository |
| [Gravity model](docs/DECISIONS.md#adr-2-estimate-trips-with-a-gravity-model) | Covers every path without personal data | Depends on assumed trip rates |
| [A missing tag isn't a barrier](docs/DECISIONS.md#adr-3-never-treat-a-missing-tag-as-a-barrier) | Fewer false alarms | Misses problems on quiet paths |
| [Photos for the busiest paths only](docs/DECISIONS.md#adr-5-check-only-the-busiest-paths-with-photos) | Limits cost | Most paths rely on map tags |
| [Instant corrections](docs/DECISIONS.md#adr-6-let-residents-correct-the-model-directly) | Local knowledge counts at once | One person can hide a real barrier |
| [Visitors bring an AI key](docs/DECISIONS.md#adr-7-ask-visitors-for-their-own-ai-key) | No shared bill or server secret | Most visitors see only existing summaries |

## Getting started

### Tech stack

| Layer | Tech |
|---|---|
| Web | React 19, TypeScript 7, Vite 8, MapLibre GL 6, Phosphor icons, Public Sans |
| Server | Python 3.12, FastAPI, SQLAlchemy 2, Pydantic 2, Uvicorn, Anthropic SDK |
| Database | MariaDB (Deployer), SQLite (local) |
| Pipeline | OSMnx, NetworkX, GeoPandas, Shapely, pandas, Anthropic SDK (vision), Google Street View metadata API |
| Deploy | Docker (multi-stage: Node build, Python runtime) on Deployer, `deploy/deployer.json` |

### Prerequisites

- Node.js 22 or later
- Python 3.12
- No keys or database for local use

### Quick start

```bash
git clone https://github.com/nyx-ulrix/SilverSteps.git
cd SilverSteps
cd web && npm ci && npm run build && cd ..
python -m venv server/.venv
server/.venv/Scripts/pip install -r server/requirements.txt    # bin/pip on macOS or Linux
cd server && .venv/Scripts/uvicorn app:app --port 8000
```

Open <http://localhost:8000>. The model's output is already in the repository.

### Configuration

| Variable | Needed for |
| --- | --- |
| `DATABASE_URL` | MariaDB or MySQL. SQLite is used without it |
| `STATIC_DIR` | A different folder for the built site |
| `GOOGLE_MAPS_API_KEY`, `ANTHROPIC_API_KEY` | Pipeline photo checks only |

The web app has no AI key of its own. See [Development](docs/DEVELOPMENT.md#environment-variables).

### Testing

```bash
cd web && npm run check && cd ..                   # ranking and geometry checks
server/.venv/Scripts/pip install pytest httpx
cd server && .venv/Scripts/python -m pytest -q     # API tests
```

The data pipeline has no automated tests.

### Deployment

The [`Dockerfile`](Dockerfile) builds one container that serves the site and the API. Give it a database address so residents' data survives a restart. See [Development](docs/DEVELOPMENT.md#deploy).

## Project structure

```text
pipeline/           Offline model, photo checks and source tables
web/src/            Map site and resident report page
web/public/data/    Published model output
server/             FastAPI service and its tests
deploy/             Hosting manifest
docs/               Documentation, PDFs and media
```

## Documentation

| Document | Contents |
| --- | --- |
| [User guide](docs/GUIDE.md) | Finding fixes, correcting the model, reporting |
| [Method](docs/METHOD.md) | The model for planners: rates, rules, limits |
| [Implementation](docs/IMPLEMENTATION.md) | Each algorithm in depth, results and limitations |
| [Architecture](docs/ARCHITECTURE.md) | Components, data flow, database, security |
| [API reference](docs/API.md) | Endpoints and data files |
| [Decisions](docs/DECISIONS.md) | Eight decision records |
| [Development](docs/DEVELOPMENT.md) | Setup, data rebuild, deployment |
| [Troubleshooting](docs/TROUBLESHOOTING.md) | Common problems and questions |
| PDFs from 31 October 2026 | [Pitch](docs/SilverSteps_Pitch.pdf), [data sources](docs/SilverSteps_Data_Sources.pdf), [tech and method](docs/SilverSteps_Tech_and_Method.pdf) |

## Credits

OpenStreetMap (BBBike Singapore extract), data.gov.sg (HDB property information, HDB building footprints, Master Plan 2019 subzones, Census 2020 dwelling type, hawker centres, CHAS clinics, eldercare services), SingStat residents by subzone and age (June 2025), Google Street View, OneMap. Details in [Data sources (PDF)](docs/SilverSteps_Data_Sources.pdf).

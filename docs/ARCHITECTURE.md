# Architecture

SilverSteps has two halves. An offline pipeline does the heavy modelling and writes static files. A small web service shows them and stores what residents add.

- [Overview](#overview)
- [Why the split works](#why-the-split-works)
- [Opening a town](#opening-a-town)
- [A resident report](#a-resident-report)
- [Database](#database)
- [Browser storage](#browser-storage)
- [Security boundaries](#security-boundaries)
- [Code map](#code-map)

For the algorithms read [Implementation](IMPLEMENTATION.md). For the trade-offs read [Decisions](DECISIONS.md).

## Overview

```mermaid
flowchart LR
  subgraph Offline["Offline pipeline, run by the maintainer"]
    OSM[("OpenStreetMap<br/>walking network")] --> B["build.py<br/>seniors, trips,<br/>barriers, gaps"]
    GOV[("data.gov.sg<br/>HDB, subzones,<br/>hawkers, clinics")] --> B
    SS[("SingStat<br/>residents by age")] --> B
    B --> SV["streetview_refs.py<br/>nearest panorama"]
    B --> V["vision.py<br/>Claude checks photos<br/>of busy paths"]
    SV -- "links" --> B
    V -- "findings, next build" --> B
  end
  B --> DATA[("web/public/data<br/>static JSON per town")]
  subgraph Browser
    APP["Main site<br/>React and MapLibre"]
    REP["/report page<br/>React"]
  end
  subgraph Server["FastAPI, one container"]
    API["/api routes"]
    STATIC["Static files"]
  end
  DATA --> STATIC
  STATIC --> APP
  STATIC --> REP
  APP <-- "corrections, routes, clusters" --> API
  REP -- "report and photo" --> API
  API <--> DB[("MariaDB,<br/>or SQLite locally")]
  API -. "visitor's key" .-> CL["Claude API<br/>cluster summaries"]
  API --> OM["OneMap<br/>postal codes"]
```

## Why the split works

The model changes only when the source data does, so there is no reason to compute it for each visitor. The site loads about 70 MB of prepared files, one town at a time. If the API is down, the map, the hotspots and the published fixes still work.

## Opening a town

1. The address holds the view, such as `#ang-mo-kio/fixes/mobility`.
2. The browser loads that town's segments, gaps, routes, blocks and destinations.
3. It asks the API for corrections, drawn routes and reports.
4. Corrections are applied to the published gaps in the browser, and the list is sorted again.

## A resident report

```mermaid
sequenceDiagram
  actor R as Resident
  participant P as Report page
  participant S as Server
  participant DB as Database
  participant M as Main site
  R->>P: choose a problem, place and photo
  P->>P: shrink the photo and keep a draft
  P->>S: send the report
  S->>S: check fields, photo and rate limit
  S->>S: find the town from the coordinates
  S->>DB: store the report
  S-->>P: id and town
  loop every 5 seconds
    M->>S: any reports newer than the last one?
    S-->>M: new reports
  end
```

## Database

| Table | Holds |
| --- | --- |
| `feedback` | Verdicts on barriers: correct, wrong or missed, with an optional note |
| `routes` | Routes drawn by residents |
| `reports` | Problem, place, description and optional photo |
| `report_summaries` | AI summaries, keyed by a hash of the report ids |

The server creates the tables when it starts. It uses `DATABASE_URL` if set, then a database supplied by Deployer, then a local SQLite file.

## Browser storage

| Key | Purpose |
| --- | --- |
| `ss-anthropic-key` | The visitor's own AI key |
| `ss-report-unsent` | An unfinished report |

## Security boundaries

- Every field is checked by a schema with length and range limits. Coordinates must be in Singapore.
- `POST` requests and postal code lookups share a limit of 30 for each address in 10 minutes.
- The visitor's AI key is used for one call. It is never stored or logged.
- The pipeline's Google and Anthropic keys never reach the server or the site.
- There are no accounts. Anything sent is anonymous, public and unmoderated.

## Code map

```text
pipeline/
  build.py              Seniors, routing, barriers, gaps, published files
  vision.py             Photo checks
  streetview_refs.py    Street View links
  raw/                  SingStat table and list of planned works
  run_all.sh            Full refresh in order
web/src/
  App.tsx               Page state, loading and saving
  MapView.tsx           Map layers and interaction
  Panels.tsx            Side panels
  logic.ts              Pure functions, checked by logic.check.ts
  api.ts                Server calls
  report/               Resident reporting page
web/public/data/        Published model output
server/
  app.py                API, clustering, summaries, static files
  test_app.py           Server tests
```

# Method

SilverSteps is a model, not a count. This page explains each step so the numbers can be checked and argued with. For the algorithms and code read [Implementation](IMPLEMENTATION.md). The original write-up, with sources, is [SilverSteps_Tech_and_Method.pdf](SilverSteps_Tech_and_Method.pdf). It dates from 31 October 2026, and its hosting section is out of date.

```mermaid
flowchart TD
  A[SingStat: residents 65+ by subzone] --> C[Seniors per HDB block<br/>spread by dwelling units,<br/>scaled by HDB share from Census 2020]
  B[data.gov.sg: HDB blocks + footprints<br/>geocoded via street code / OneMap] --> C
  D[OSM walk network per town<br/>800 m buffer around the town] --> E[Senior walking cost per edge]
  C --> F[Gravity model:<br/>trips per senior per week x destination type,<br/>shared over reachable destinations by exp -cost/300 m]
  E --> F
  G[Destinations: hawkers, bus stops, MRT,<br/>clinics, polyclinics, parks, fitness corners,<br/>supermarkets, eldercare, community clubs] --> F
  F --> H[Footfall per segment = sum of trips on shortest senior-cost paths]
  E --> I[Barrier checks per segment<br/>OSM tags + BCA Code 2025 rules]
  J[Street View photos of busiest paths<br/>checked by Claude] --> I
  H --> K[Gaps = barrier x footfall]
  I --> K
  K --> L[Ranked fixes<br/>impact = footfall x severity,<br/>halved if HDB already plans the work]
```

## 1. Where seniors live

SingStat publishes residents by age for each planning subzone (June 2025). The share of those living in HDB flats comes from Census 2020 dwelling type. Each subzone's HDB seniors are spread over its HDB blocks in proportion to dwelling units. This ignores blocks that skew older (a known ceiling, noted in the code).

HDB property rows have no coordinates, so blocks are matched to HDB building footprints by street code, with OneMap search as a fallback.

## 2. Where they go, and how often

Weekly trips per senior, shown in the app's About panel:

| Destination | Trips / week | Destination | Trips / week |
|---|---|---|---|
| Hawker centre or market | 5 | Park | 2 |
| Bus stop | 4 | Supermarket | 2 |
| Kopitiam or food court | 3 | MRT station | 1.5 |
| Eldercare or Active Ageing Centre | 1.5 | Fitness corner | 1 |
| Community club | 1 | CHAS clinic | 0.5 |
| Polyclinic | 0.25 | | |

Each trip counts twice (there and back). A gravity model shares each block's trips for a destination type over every destination of that type within 800 m of senior walking cost, weighted by `exp(-cost / 300 m)`, so nearer places get more trips.

## 3. Senior walking cost

Shortest paths use a cost that reflects how seniors walk, not just distance:

| Condition | Multiplier |
|---|---|
| Steps | × 4 |
| Covered (sheltered) | × 0.8 |
| Along a road with no separate footpath | × 1.25 |
| Unsignalised crossing | + 40 m |
| Signalised crossing | + 20 m |

Footfall on a segment is the sum of trips whose path uses it.

## 4. Barriers

Each segment is checked against OSM tags and, for the busiest paths, against Street View photos. Every barrier names the rule it fails:

| Barrier | Severity | Fix | Rule |
|---|---|---|---|
| Steps with no ramp | 3 | Ramp or lift | BCA Code 2025: accessible routes exclude steps |
| Steeper than 1:12 | 3 | Regrade or lift | BCA Code 2025 Table 4 |
| Steps without handrail | 3 | Handrails both sides | cl. 4.7.3.1 |
| Crossing without signals | 2 | Signalised or zebra crossing | LTA |
| Raised kerb | 2 | Kerb ramp | cl. 3.1.5, 4.5.3 |
| Slope too long without a landing | 2 | Landings and handrails | Tables 4 and 5 |
| Path partly blocked | 2 | Clear obstruction | cl. 4.2.3 |
| No warning tactile paving | 2 | Tactile paving | cl. 4.5.3.3, 4.7.4.1 |
| No audio signal | 2 | Audible signal | LTA |
| No seat for over 200 m | 2 | Seat with backrest and armrests | cl. 4.2.4.3 |
| No seat within 50 m | 1 | Seat | cl. 4.2.4.3 |
| No shelter near transport | 1 | Covered linkway | cl. 4.2.5.1; Green Mark HW1.1a |
| Rough surface | 1 | Resurface | cl. 4.1.1 |
| Unlit at night | 1 | Path lighting | cl. 9.1 |

Missing seats and shelter are flagged only on the busiest quarter of each town's paths, because OSM records few of them. Paths within 150 m of a bus stop or MRT exit are always checked for shelter.

Attributes OSM usually does not record are shown as "needs field check", never as barriers. Each barrier is tagged with who it affects most (mobility aid, low vision) and a likely owner (Town Council or HDB; LTA for crossings and signals).

## 5. Photo checks

`pipeline/vision.py` sends Street View photos of the busiest paths in each town to Claude with a fixed checklist and a structured output schema. Findings at confidence 0.6 or more are folded back in as barriers. Photos are cached privately and never republished; the site links to the panorama on Google Maps.

## 6. Ranking

`impact = footfall × severity`, halved when the HDB Town Design Guides already plan or have built that work (`pipeline/raw/planned_works.json`). The halving applies to the Fixes list, not to the national list or the risk areas. The app can also sort by seniors helped, by resident reports, or by effort (quick wins).

## 7. Residents close the loop

- **Corrections** (correct / wrong / missed) re-rank fixes immediately for everyone. The newest verdict counts; there is no voting.
- **Drawn routes** are compared with the model: the share of each resident route that runs along a busy modelled segment is shown as a check on the model.
- **Reports** from `/report` are clustered within 60 m, matched to nearby modelled barriers, and summarised by Claude using the visitor's own key.

## Limits

- Senior counts are spread evenly by dwelling units within a subzone.
- Trip rates are assumptions, not survey data.
- OSM coverage of kerbs, lighting, benches and surfaces is uneven; missing tags are not treated as barriers. Seat gaps are measured to mapped benches and bus stops, so an unmapped bench shows as a gap.
- Photo checks cover only the busiest paths, and photos may be years old.
- Photo findings add or remove barriers but do not change the modelled routes.
- The results have not been compared with real pedestrian counts.

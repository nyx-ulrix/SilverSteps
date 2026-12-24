# Implementation

How SilverSteps turns open data into a ranked list of footpath fixes, step by step. For the planner's view of the same model read [Method](METHOD.md). For the overall shape read [Architecture](ARCHITECTURE.md).

- [The problem](#the-problem)
- [Modules](#modules)
- [Stage 1: place seniors in blocks](#stage-1-place-seniors-in-blocks)
- [Stage 2: build the walking network](#stage-2-build-the-walking-network)
- [Stage 3: route and share trips](#stage-3-route-and-share-trips)
- [Stage 4: find barriers](#stage-4-find-barriers)
- [Stage 5: check photos](#stage-5-check-photos)
- [Stage 6: group and score gaps](#stage-6-group-and-score-gaps)
- [Published data](#published-data)
- [In the browser](#in-the-browser)
- [On the server](#on-the-server)
- [Failure handling](#failure-handling)
- [Complexity](#complexity)
- [Results](#results)
- [Testing](#testing)
- [Known limitations](#known-limitations)

## The problem

Town planners can't fix every kerb and staircase at once. The useful question is which repair helps the most older people. No open dataset counts seniors on each footpath, so SilverSteps estimates it:

1. Estimate how many seniors live in each HDB block.
2. Estimate where they walk, and along which paths.
3. Find what is wrong with those paths.
4. Rank each problem by the trips it affects and how serious it is.

## Modules

| Module | Responsibility |
| --- | --- |
| [`pipeline/build.py`](../pipeline/build.py) | Stages 1 to 4 and 6, and all published files |
| [`pipeline/vision.py`](../pipeline/vision.py) | Stage 5: Street View photos and Claude's checklist |
| [`pipeline/streetview_refs.py`](../pipeline/streetview_refs.py) | Finds the nearest panorama for each gap |
| [`web/src/logic.ts`](../web/src/logic.ts) | Corrections, sorting, hotspots, risk areas and route comparison |
| [`web/src/MapView.tsx`](../web/src/MapView.tsx) | The map and its layers |
| [`web/src/Panels.tsx`](../web/src/Panels.tsx) | Side panels |
| [`web/src/report/`](../web/src/report) | The resident reporting page |
| [`server/app.py`](../server/app.py) | API, clustering, AI summaries and static files |

## Stage 1: place seniors in blocks

Source: `prep` and `locate_blocks` in [`build.py`](../pipeline/build.py).

**Finding the blocks.** HDB's property list has street names and block numbers but no coordinates. The building footprint data has shapes and street *codes* but no street names. The two are joined by comparing sets of block numbers:

```text
for each street, those with the most blocks first:
    for each unused street code that shares a block number:
        score = |blocks in both| / |blocks in either|          # Jaccard index
    accept the best code if its score is at least 0.5
        and it leads the second best by at least 0.2
```

A block's position is the centre of its footprint. Blocks that don't match are looked up in OneMap.

**Estimating seniors.** SingStat gives residents aged 65 and over for each subzone. The 2020 Census gives the share of each subzone living in HDB flats.

```text
seniors in a block = subzone seniors × HDB share × block flats / all HDB flats in the subzone
```

The HDB share stops the seniors of private estates being counted in the few HDB blocks nearby.

## Stage 2: build the walking network

Source: `cache_from_extract` and the first half of `build_town`.

1. Load one OpenStreetMap extract for all of Singapore.
2. Remove motorways, building sites, private ways and ways closed to walkers.
3. For each town, keep everything within 1,600 m of its boundary, simplify it and keep the largest connected part.

The margin avoids an edge effect. Seniors living up to 800 m outside a town still use its paths, and their trips can reach another 800 m.

**Walking cost.** Each path gets a cost in metres that reflects effort as well as distance:

```text
cost = length × 4     if it is a flight of steps
              × 0.8   if it is covered
              × 1.25  if it runs along a road
     + 40 m           at a crossing with no signals or markings
     + 20 m           at any other crossing
```

So 30 m of steps costs 120 m, and a route avoids them when the detour is shorter than 90 m. Where two paths join the same pair of points, only the cheaper one is kept for routing.

## Stage 3: route and share trips

Source: the gravity model in `build_town`.

A gravity model says people visit nearer places more often, but not only the nearest one.

```text
for each block with seniors:
    dist, path = Dijkstra from the block, stopping at a cost of 800 m
    for each destination type with a reachable place:
        trips = seniors × weekly rate × 2                     # there and back
        for each reachable place i:
            weight(i) = exp(-dist(i) / 300)
        for each reachable place i:
            share = trips × weight(i) / sum of weights
            add share to every path segment on the way to i
```

**Worked example.** A block has 100 seniors, and the hawker rate is 5 visits a week, so there are 1,000 one-way trips. One hawker centre costs 200 m to reach and another 500 m.

| Place | Cost | Weight | Share | Trips |
| --- | --- | --- | --- | --- |
| Nearer | 200 m | 0.513 | 73% | 731 |
| Further | 500 m | 0.189 | 27% | 269 |

If no place of a type is within reach, those trips aren't made. They aren't moved to another type.

The sum of shares on a segment is its **footfall**: modelled senior trips in a week. The [weekly rates](METHOD.md#2-where-they-go-and-how-often) are assumptions.

## Stage 4: find barriers

Segments with at least one weekly trip inside the town are checked against their OpenStreetMap tags.

| Barrier | How it is detected |
| --- | --- |
| Steps | The path is tagged as steps |
| Crossing | A crossing without signals, zebra or markings |
| Kerb | Either end is tagged as a raised kerb |
| Too steep, or too long a slope | The slope is compared with the table below |
| Surface, lighting, shelter | The tag says rough, unlit or uncovered |
| Tactile paving, audio signal | Tagged as missing at a crossing or steps |
| No seat | Distance from the segment's middle to the nearest bench or bus stop: over 25 m, or over 100 m for the more serious level |

**Slopes.** The BCA Code limits the run of a slope before a landing. Anything steeper than 1:12 fails outright.

| Gradient | Longest run |
| --- | --- |
| 1:12 | 6 m |
| 1:14 | 9 m |
| 1:16 | 12 m |
| 1:20 | 15 m |
| 1:24 | 18 m |

**Missing isn't bad.** OpenStreetMap often says nothing about lighting or shelter. A missing tag is recorded as "needs a field check" and is never counted as a barrier.

Seats work differently. The check measures the distance to the nearest *mapped* bench or bus stop, so a bench missing from the map looks like a missing seat.

To limit this, missing seats and shelter count only on the busiest quarter of a town's segments. Paths within 150 m of a bus stop or MRT exit are the exception: a missing shelter there always counts.

## Stage 5: check photos

Source: [`pipeline/vision.py`](../pipeline/vision.py).

1. Pick the 30 busiest segments in each town.
2. Ask Google for a panorama within 30 m. This metadata request is free.
3. Fetch two photos, looking each way along the path.
4. Send both to Claude with a checklist of 11 items. A response schema makes each answer a value and a confidence from 0 to 1.
5. Cache the answer, so a stopped run continues where it left off.

The next build reads the answers and uses those with a confidence of at least 0.6. A photo can add a barrier. It can also remove one: a visible shelter or bench cancels the matching gap. Steps with a ramp beside them aren't added.

## Stage 6: group and score gaps

One long staircase may be several segments in the data. It should be one item on the list, so touching segments with the same barrier are merged with **union-find**:

```text
for each barrier type:
    for each segment with it:     join its two end points
    segments whose end points share a root form one gap

gap footfall = highest footfall of its segments
gap length   = sum of their lengths
impact       = footfall × severity (1 to 3)
```

Footfall uses the highest value and not the sum. One person walking through three segments is one trip.

Each gap also gets a nearby block as its name, a likely owner, an effort level and a Street View link. If HDB's published plans already cover the work on that street, the gap is marked as planned.

## Published data

The pipeline writes static JSON to [`web/public/data/`](../web/public/data). [API](API.md#static-data-data) lists every file. One gap looks like this:

```json
{
  "id": "13267319882:obstruction",
  "barrier": "obstruction",
  "severity": 2,
  "fix": "Clear or move obstruction",
  "foot": 34956,
  "len": 8,
  "near": "Blk 152 Bishan St 11",
  "segs": ["13267319880-13267319882-0"],
  "source": "Street View photo checked by Claude"
}
```

Route lines are stored as encoded polylines, which save the difference between points as short text. For each block and destination type, only the two likeliest routes are kept, and the second needs at least a 20% share.

## In the browser

Source: [`web/src/logic.ts`](../web/src/logic.ts). These are plain functions with no map or network code, so they can be tested alone.

| Function | What it does |
| --- | --- |
| `applyCorrections` | Applies residents' verdicts to the published gaps. The newest verdict for a segment and barrier wins. Only touched gaps are rebuilt |
| `sortGaps` | Sorts by impact, seniors helped, resident reports or quick wins. Planned work counts half |
| `hotspots` | Joins the busiest quarter of segments that share a street and an end point, using union-find |
| `riskAreas` | Takes the worst gap, gathers everything within 150 m of it, removes them and repeats. Shows the top five |
| `routeAccuracy` | Finds how much of a drawn route lies within 30 m of a busy segment |
| `reportsByGap` | Links reports to gaps within 60 m whose barrier fits the report's category |
| `visibleMidpoint` | Clips a line to the screen, so its label stays in view |

**Why risk areas start from the worst gap.** Joining every gap to its neighbours would chain across a whole town. Measuring only from the first gap keeps each area compact.

**Comparing a drawn route.** The route is sampled every 5 m. Busy segments are put into a 50 m grid first, so each sample is compared with nearby segments only.

## On the server

Source: [`server/app.py`](../server/app.py).

**Reports.** A new report is checked, matched to a town by point-in-polygon, and stored. Photos must be under 3 MB, and their first bytes must match the claimed image type.

**Clusters.** Reports are grouped each time they are requested:

```text
for each report, oldest first:
    join the first cluster whose centre is within 60 m, and move the centre
    otherwise start a new cluster
```

**AI summaries.**

```mermaid
sequenceDiagram
  participant B as Browser
  participant S as Server
  participant DB as Database
  participant C as Claude
  B->>S: get clusters, with the visitor's key
  S->>DB: look up summaries by hash of report ids
  DB-->>S: some found, some missing
  S-->>B: clusters, missing ones marked pending
  S->>C: reports and up to 4 photos, in the background
  C-->>S: structured summary
  S->>DB: save the summary
  B->>S: ask again after 10 seconds
  S-->>B: clusters with the summary
```

The cache key is a hash of the report ids, so a new report leads to a new summary. A set of running jobs stops two visitors starting the same one. The prompt tells the model to treat report text as data. Errors are logged by type only, so a key can't end up in the log.

## Failure handling

| Failure | What happens |
| --- | --- |
| One town fails to build | The error is printed and the other towns continue |
| OneMap refuses more requests | The run stops asking, and a later run retries those blocks |
| No Street View photo | The segment is marked "no imagery" and keeps its map-based checks |
| A file is locked on Windows | The index files are retried up to 10 times |
| The API is down | The map stays usable, and saving is paused |
| A visitor's AI key is invalid | The cluster stays without a summary |
| No database is configured | SQLite is used, and the server logs a warning |

## Complexity

For one town with `B` blocks, and `V` junctions and `E` paths within reach of a block:

| Step | Cost |
| --- | --- |
| Routing | O(B · (V + E) log V) |
| Nearest bench or bus stop | About O(log n) for each segment, through a spatial index |
| Grouping gaps | Close to linear in the number of flagged segments |
| Clustering reports | O(reports × clusters) |

Stopping Dijkstra at 800 m keeps `V` and `E` small, whatever the size of the town. Towns are built in three processes.

## Results

From the published build of 31 October 2026, in [`index.json`](../web/public/data/index.json):

| Measure | Value |
| --- | --- |
| Planning areas | 31 |
| HDB blocks | 10,068 |
| Seniors placed in blocks | 613,783 of 793,030 residents aged 65 and over |
| Modelled trips a week | 18,196,833 |
| Path segments checked | 121,846 |
| Gaps found | 6,770 |

The most common gaps are missing seats (2,598 at the lower level and 1,855 at the higher), steps (773), crossings (765) and missing shelter (453). Photos were checked for 904 segments, and another 56 had no imagery. 339 gaps rely on a photo.

These are outputs of the model. They haven't been compared with counts of real pedestrians.

## Testing

All of these passed on 24 December 2026.

| Check | Covers |
| --- | --- |
| `npm run check` in `web/` | Corrections, sorting, hotspots, risk areas, visible midpoints, polylines and report matching |
| `pytest` in `server/`, 8 tests | Saving and reading, bad input, rate limit, reports and clusters, town lookup, live feed, and that AI needs a visitor's key |
| `npm run build` in `web/` | Types and the production build |

The pipeline has no automated tests, and it wasn't run for this check. It needs a large map download and, for photos, paid keys.

## Known limitations

**The model**

- Seat gaps depend on how completely benches are mapped.
- Seniors are spread evenly by number of flats. Older estates may really have more.
- Trip rates are assumptions, not survey results.
- Photo findings change the barriers but not the routes, which use map data only.
- Barriers listed on a modelled route leave out seats and photo findings.
- Homes and destinations are moved to the nearest junction, so very short trips are rough.
- "Town" means planning area. A few, such as Changi and Downtown Core, have only one or two blocks.

**Corrections and reports**

- One anonymous "wrong" removes a barrier for everyone, until someone else disagrees. There is no voting.
- A barrier added by a resident is listed separately, even when it touches a modelled gap.
- Reports and photos are public as soon as they are sent, with no moderation.
- The halving for planned work applies to the Fixes list only. It isn't in the national list or the risk areas.

**The server**

- The rate limit is kept in memory for each process and trusts the forwarded address header.
- The 6 MB limit relies on the size the client declares.

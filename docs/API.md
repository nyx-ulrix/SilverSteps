# API reference

Base URL: `https://silversteps.liewjiaen.com` (or `http://localhost:8000`). All bodies are JSON. Interactive docs (OpenAPI) are served at `/docs`.

Validation errors return `422` with FastAPI's usual `detail` array. `POST` requests and postal code lookups share a limit of **30 per IP per 10 minutes** (`429`). POST bodies over 6 MB get `413`.

`town` is always a slug matching `^[a-z0-9-]{1,40}$` (for example `ang-mo-kio`); the list is in `/data/index.json`.

## Health

### `GET /api/health`

```json
{"ok": true, "db": "mariadb", "ai": "bring-your-own-key"}
```

`db` is `sqlite` when no database is configured (data is then lost on restart).

## Corrections (feedback on modelled findings)

### `GET /api/feedback?town=<slug>`

All corrections for a town, oldest first.

### `POST /api/feedback` → `201`

| Field | Type | Notes |
|---|---|---|
| `town` | string | slug |
| `segment` | string | path segment id `u-v-k` (`^[0-9]+-[0-9]+-[0-9]+$`) |
| `gap` | string? | gap id `<n>:<barrier>` |
| `barrier` | string? | one of `steps crossing kerb no_shelter rest_gap long_rest_gap surface dark slope steep obstruction no_tactile no_handrail silent_signal`; required when `verdict` is `missed` |
| `verdict` | `correct` \| `wrong` \| `missed` | |
| `note` | string? | ≤ 500 chars; control characters stripped |

```bash
curl -X POST localhost:8000/api/feedback -H 'content-type: application/json' \
  -d '{"town":"bedok","segment":"1-2-0","verdict":"missed","barrier":"kerb","note":"High kerb at the bus stop"}'
```

## Resident routes

### `GET /api/routes?town=<slug>`

### `POST /api/routes` → `201`

| Field | Type | Notes |
|---|---|---|
| `town` | string | slug |
| `destination_type` | string? | `hawker kopitiam bus fitness park supermarket mrt eldercare community clinic polyclinic` |
| `coords` | `[lng, lat][]` | 2 to 500 points, all inside Singapore's bounding box; rounded to 6 dp |

## Resident reports (the `/report` companion)

### `POST /api/reports` → `201`

| Field | Type | Notes |
|---|---|---|
| `lat`, `lng` | number? | inside Singapore. If missing, `address_hint` is required |
| `accuracy_m` | number? | GPS accuracy; capped at 100 km |
| `address_hint` | string? | ≤ 200 chars, e.g. "Blk 123 Ang Mo Kio Ave 3" |
| `category` | string | `steps no_shelter no_seat broken_path crossing dark blocked slope other` |
| `description` | string? | ≤ 1000 chars |
| `photo` | string? | `data:image/(jpeg\|png\|webp);base64,...`, ≤ 3 MB decoded, magic bytes checked |

Response: `{"id": 12, "town": "ang-mo-kio", "created": "2026-10-31T09:00:00Z"}`. `town` is found by point-in-polygon against the subzone map, or `null` outside a modelled town.

### `GET /api/reports?town=<slug>[&category=a,b][&since=YYYY-MM-DD]`

Reports in a town, without photos (`has_photo` says whether one exists).

### `GET /api/reports/recent?after=<id>&limit=50`

Newest reports from every town, newest first. Poll with the highest id you have seen to get only new ones (the site polls every 5 s).

### `GET /api/reports/{id}/photo`

The photo bytes (`Cache-Control: public, max-age=86400`), `404` if none.

### `GET /api/reports/clusters?town=<slug>[&category=...][&since=...]`

Reports grouped greedily: each report joins the first cluster whose centre is within 60 m.

Optional header: **`X-Anthropic-Key: sk-ant-...`** (the visitor's own key). When present and a cluster has no cached summary, the server asks Claude (`claude-opus-5-5`, structured output) to summarise that cluster in the background using that key for that one call. The key is never stored or logged, and no server key is ever used. Summaries are cached by the set of report ids, so everyone sees them once made.

```json
[{
  "id": "3f1c…", "lng": 103.85, "lat": 1.37, "count": 3,
  "categories": {"steps": 2, "no_seat": 1}, "report_ids": [4, 7, 9],
  "first": "2026-10-01T…Z", "last": "2026-10-20T…Z",
  "ai": {"title": "Steep steps at Blk 420 linkway", "issue": "…", "barrier": "steps", "severity": 3,
         "summary": "…", "suggested_fix": "…"},
  "ai_pending": false
}]
```

`ai` is `null` until summarised; `ai_pending` is `true` while a summary is being written. Clusters are sorted by `count × severity`.

## Lookups

### `GET /api/geocode?postal=<6 digits>`

Postal code to coordinates via OneMap's public search: `{"lat", "lng", "address", "town"}`. `404` if not found, `503` if OneMap is down. Rate limited like a POST.

### `GET /api/regions/locate?lat=..&lng=..`

`{"town": "ang-mo-kio", "name": "Ang Mo Kio"}` or nulls.

## Static data (`/data/…`)

Built by `pipeline/build.py`, served as files with `Cache-Control: no-cache`.

| File | Contents |
|---|---|
| `data/index.json` | build date, model parameters, destination types and weekly trip rates, barrier definitions, town list with totals |
| `data/subzones.json` | GeoJSON subzone polygons tagged with their town |
| `data/top-gaps.json` | the national worst gaps |
| `data/towns/<slug>/summary.json` | town totals |
| `data/towns/<slug>/segments.json` | GeoJSON walking segments with senior trips and barriers |
| `data/towns/<slug>/gaps.json` | ranked fixes |
| `data/towns/<slug>/routes.json` | modelled block-to-destination routes (encoded polylines), most trips first |
| `data/towns/<slug>/blocks.json`, `destinations.json` | HDB blocks with estimated seniors; destinations |
| `data/towns/<slug>/vision.json` | Street View photo-check results |

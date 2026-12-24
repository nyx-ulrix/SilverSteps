# Troubleshooting and FAQ

## Running it

**The map is blank or towns never load.**
The site needs `web/public/data/` (in the repo) and, for the API, the server. With `npm run dev`, also run the server on port 8000: Vite proxies `/api` there. If `/api/health` fails the site shows town data read-only and says saving is paused.

**"Corrections can't be saved right now."**
The API is down. Changes are kept on that device only. Check `GET /api/health`.

**Server log says `No database configured: using SQLite`.**
Expected locally. In production set `DATABASE_URL` (or `DEPLOYER_DB_<SOURCE>_URL`), otherwise every restart wipes corrections, routes and reports.

**`429 Too many submissions`.**
Each IP may send 30 submissions and postal code lookups, counted together, per 10 minutes. The limit is per process and resets on restart.

**`413 Request too large` when sending a report.**
Photos are capped at 3 MB. The `/report` page shrinks photos before upload; this only happens with a direct API call.

**Postal code lookup says it is unavailable.**
OneMap's public search did not answer within 8 s. Try again, or allow location or drop a pin instead.

**`npm run build` fails on types.**
Use Node 22+ and `npm ci` (not `npm install`) so the locked TypeScript 7 and Vite 8 versions are used.

## AI summaries

**I added my key but clusters still say "No AI summary yet".**
- Summaries are made for clusters that don't have one yet; the list refreshes every 10 s.
- The key must look like `sk-ant-…`. Anything else is ignored.
- If the key is invalid or out of credit the call fails quietly and the cluster stays unsummarised; check your key in the Anthropic console.

**Is my key safe?**
It is kept in your browser's `localStorage` and sent over HTTPS with cluster requests only. The server passes it to Anthropic for that call and never stores or logs it. Use **Remove key** to delete it, and prefer a key with a spending limit.

**Why can I see summaries without a key?**
Summaries are cached by the exact set of reports in a cluster, so once anyone has made one, everyone sees it. A new report in the cluster needs a new summary.

## The model

**Why does a path I know is fine show a barrier?**
OSM tags can be wrong or out of date, and Street View photos can be old. Mark it **Wrong**: it drops out of the ranking for everyone.

**Why is a barrier I know about missing?**
Many things (kerbs, lighting, shelter) are rarely tagged in OSM, and missing tags are never counted as barriers. Use **There's a barrier you missed** or send a report from `/report`.

**Are these real counts of seniors walking?**
No. They are modelled from public population and map data. See [Method](METHOD.md).

**Which towns are covered?**
Every planning area with HDB blocks: the town list is `web/public/data/index.json`.

## Data pipeline

**`FileNotFoundError` for `Singapore.osm.gz`.**
Download the map extract first. See [Rebuild the data](DEVELOPMENT.md#rebuild-the-data).

**The build says `0 towns to build`.**
Every town already has output. Set `REBUILD=1`, or the change won't show.

**OneMap rate limits.**
`build.py` caches every download in `pipeline/cache/` and skips blocks OneMap refused (`429`) so a later run can retry. Re-run; finished towns are skipped unless `REBUILD=1`.

**`PermissionError` writing a JSON file on Windows.**
Another program (dev server, file watcher) briefly locked it. `build.py` retries automatically; if it still fails, stop the dev server during the build.

**`vision.py` says a key is missing.**
It reads `.env` at the repo root: set `GOOGLE_MAPS_API_KEY` and `ANTHROPIC_API_KEY` there (these are for the offline pipeline only).

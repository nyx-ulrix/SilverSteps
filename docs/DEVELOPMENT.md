# Development

How to run, test, rebuild and deploy SilverSteps.

- [Run it locally](#run-it-locally)
- [Environment variables](#environment-variables)
- [Checks](#checks)
- [Rebuild the data](#rebuild-the-data)
- [Deploy](#deploy)
- [Add a destination type](#add-a-destination-type)
- [Add a barrier](#add-a-barrier)

## Run it locally

You need Node.js 22 or later and Python 3.12. The published data is already in the repository.

```bash
git clone https://github.com/nyx-ulrix/SilverSteps.git
cd SilverSteps
cd web && npm ci && npm run build && cd ..
python -m venv server/.venv
server/.venv/Scripts/pip install -r server/requirements.txt
cd server && .venv/Scripts/uvicorn app:app --port 8000
```

On macOS or Linux, use `bin` in place of `Scripts`. Open <http://localhost:8000>. Interactive API documentation is at `/docs`.

To work on the interface, keep the server running and start `npm run dev` in `web/`. Vite sends `/api` requests to port 8000.

## Environment variables

Copy `.env.example` to `.env` if you need any of these.

| Variable | Used by | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | Server | MariaDB or MySQL address |
| `DEPLOYER_DB_<SOURCE>_URL` | Server | Used when `DATABASE_URL` isn't set. Deployer supplies it |
| `STATIC_DIR` | Server | Folder of the built site, `web/dist` by default |
| `GOOGLE_MAPS_API_KEY` | Pipeline | Street View metadata and photos |
| `ANTHROPIC_API_KEY` | Pipeline | Photo checks |

With no database set, the server uses SQLite at `server/local.db`. The server never reads `ANTHROPIC_API_KEY`: summaries use the visitor's key.

## Checks

```bash
cd web && npm run check && npm run build && cd ..
server/.venv/Scripts/pip install pytest httpx
cd server && .venv/Scripts/python -m pytest -q
```

[Implementation](IMPLEMENTATION.md#testing) lists what they cover.

## Rebuild the data

You need this only to change the model or refresh its sources. Allow several gigabytes of memory and a long first run.

1. Install the pipeline's packages:

   ```bash
   python -m venv .venv
   .venv/Scripts/pip install osmnx geopandas scikit-learn anthropic requests
   ```

2. Download the [Singapore extract from BBBike](https://download.bbbike.org/osm/bbbike/Singapore/Singapore.osm.gz) and save it as `pipeline/cache/osm/Singapore.osm.gz`. The build stops without it.

3. Build:

   ```bash
   .venv/Scripts/python pipeline/build.py                 # towns that aren't built yet
   .venv/Scripts/python pipeline/build.py bedok bishan    # chosen towns
   REBUILD=1 .venv/Scripts/python pipeline/build.py       # everything again
   ```

The repository already holds every town, so set `REBUILD=1` to see a change. Government data and OneMap results are cached in `pipeline/cache/`. Delete `national.pkl` there to refresh the population and block data.

**Photo checks** are optional and need both pipeline keys:

```bash
cd pipeline
../.venv/Scripts/python streetview_refs.py          # links, not billed
../.venv/Scripts/python vision.py --dry-run         # see what would be checked
../.venv/Scripts/python vision.py --per-town 30     # billed by Google and Anthropic
cd ..
REBUILD=1 .venv/Scripts/python pipeline/build.py    # use the findings
```

`pipeline/run_all.sh` runs the whole refresh in order. `pipeline/run_rest.sh` continues from the photo checks.

## Deploy

The [`Dockerfile`](../Dockerfile) builds the site with Node and serves it from a Python image, on `$PORT` or 8000.

```bash
docker build -t silversteps .
docker run -p 8000:8000 -e DATABASE_URL="<your database address>" silversteps
```

- Set a database. Without one, everything residents add is lost on restart.
- Use `/api/health` as the health check.
- Don't set `ANTHROPIC_API_KEY`. It is ignored.

The live site runs this container on Deployer, the author's self-hosted deployment service. [`deploy/deployer.json`](../deploy/deployer.json) is its manifest.

## Add a destination type

1. Add it to `DEST_TYPES` in [`build.py`](../pipeline/build.py), with a label and a weekly trip rate.
2. Load its places in `build_town`. New OpenStreetMap tags also go in `FEATURE_TAGS`.
3. Add it to `Dest` in [`server/app.py`](../server/app.py).
4. Add its family to `FAMILY_OF` in [`MapView.tsx`](../web/src/MapView.tsx).
5. Rebuild the data.

## Add a barrier

1. Add it to `BARRIERS`, `RULES` and `PROFILES` in [`build.py`](../pipeline/build.py), and detect it in `build_town`.
2. Add it to `Barrier` in [`server/app.py`](../server/app.py).
3. Add an icon in [`Badge.tsx`](../web/src/Badge.tsx).
4. Rebuild the data.

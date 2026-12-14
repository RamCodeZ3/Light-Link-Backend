# Light Link Backend

Light Link is a TypeScript and Fastify API for exploring when the Sun and Earth
are visible from sites near the lunar south pole. It combines lunar terrain
with NASA/JPL Horizons ephemerides and serves visibility timelines, windows
when one or both bodies are visible, terrain heightmaps, and CSV and JSON
exports. The original prototype was created for the 2026 NASA Space Apps
Challenge during the team's November 14–15, 2026 hackathon.

## Data sources

- **Lunar terrain.** Digital elevation models (DEMs) from the Lunar Orbiter
  Laser Altimeter (LOLA) aboard Lunar Reconnaissance Orbiter provide the
  terrain for horizon masks and heightmaps. [NASA/GSFC LOLA data products](https://pgda.gsfc.nasa.gov/products/78).
- **Ephemerides.** NASA/JPL Horizons provides the azimuth and elevation of the
  Sun and Earth as seen from each lunar site. The backend compares those
  angles with the local horizon. [NASA/JPL Horizons API](https://ssd-api.jpl.nasa.gov/doc/horizons.html).
- **Precomputed sites.** The seven bundled sites come from the team's
  `datos/fase1` data package. The normalized data and its provenance are
  available in [data/sites](data/sites).

## Run locally

Use Node.js 22 or later. Run these commands from the repository root.

```bash
npm ci
npm run build
npm test
npm start
```

The API listens on `127.0.0.1:3000` by default. Set `HOST` and `PORT` to
override those settings. The seven bundled sites and their PNG heightmaps work
offline with Node.js alone. Custom sites also require PostgreSQL, Redis, Python,
LOLA GeoTIFFs, and access to NASA/JPL Horizons.

To reimport the team's original data package, run the following command with
Python 3.

```bash
python3 scripts/prepare_data.py --source drive-download-20261114T150317Z-1-001/datos/fase1
```

The import script validates finite values, hourly coverage, observer
compatibility, azimuth conventions, regularly spaced horizon masks, and 16-bit
PNG files up to 1.5 MB. It preserves metadata and SHA-256 hashes. The API uses
the imported angles and masks to compute visibility from the centers of the two
bodies. The source directory stays outside version control.

## REST API

| Endpoint | Response |
| --- | --- |
| `GET /health` | Service status |
| `GET /sites` | Bundled site IDs, coordinates, observer heights, and time coverage |
| `GET /sites/:site_id` | Full analysis for a site |
| `POST /analyses` | Analysis using parameters supplied in a JSON body |
| `GET /sites/:site_id/export?format=json` | Full analysis in JSON |
| `GET /sites/:site_id/export?format=csv` | Visibility windows in CSV |
| `GET /assets/heightmaps/:file` | Bundled 16-bit PNG heightmap |
| `GET /sites/:site_id/metadata` | Site metadata and processing status |
| `GET /sites/:site_id/heightmap` | Generated PNG heightmap for a custom site |

```bash
curl 'http://127.0.0.1:3000/sites/Site01?observer_height_m=5&step_hours=6'

curl -X POST http://127.0.0.1:3000/analyses \
  -H 'Content-Type: application/json' \
  -d '{"site_id":"Site01","start_utc":"2026-11-14T00:00:00Z","end_utc":"2026-11-16T00:00:00Z","step_hours":1}'
```

Optional parameters include `observer_height_m` (2 or 5, default 2),
`start_utc` and `end_utc` (UTC in `YYYY-MM-DDTHH:mm:ssZ` format, aligned to the
hour), and `step_hours` (an integer from 1 to 24, default 1). The start must
precede the end. The requested range must fit within the available data or the
limits for [custom site analysis](#custom-site-analysis). Fastify rejects unknown
parameters. Errors use the JSON shape `{ "error": "..." }`. Common codes include
`400` for invalid input, `404` for a missing site or resource, `422` for
insufficient coverage, and `500` for an internal error.

The analysis JSON includes `site_id`, `coordinates`, `target`, `horizon_mask`,
and an `ephemeris_timeline` of UTC samples containing angles and
`sun_visible`, `earth_visible`, and `co_visibility` flags. It also includes
`heightmap_url`, terrain metadata, observer height, visibility windows,
metrics, resolution, and provenance. See the [response schema](src/schema.ts).

## Visibility model and precision

- A body is visible when its center has an elevation strictly greater than
  the terrain horizon at its own azimuth. Equality counts as occluded. The API
  uses circular linear interpolation between neighboring horizon samples,
  including across the 360° boundary.
- The model holds each sampled condition until the next hour. Windows are
  half-open intervals clipped to the requested range, with flags for truncated
  boundaries. The API reports fractions of hourly samples and can miss events
  between samples. It leaves crossing times at hourly resolution.
- `step_hours` downsamples the returned timeline. Windows and metrics still
  use hourly samples. The timeline includes the requested end only when it
  falls on the selected step.
- The seven bundled sites have 1,464 hourly samples from
  `2026-11-01T00:00:00Z` through `2026-12-31T23:00:00Z`. Their horizon masks
  have 3,600 samples at 0.1° intervals. Each site has masks for 2 m and 5 m
  observer heights. The 5 m profile uses the bundled 2 m ephemerides, an
  approximation recorded in `resolution.height_method`.
- Four bundled heightmaps cover 16 km per side and three cover 20 km per
  side. Terrain metadata preserves vertical scale, orientation, and observer
  coordinates. The observer's position can differ from the center of the tile.
- Visibility describes geometric line of sight. Evaluating power, a
  communications link, or landing safety requires additional analysis. The
  bundled terrain and ephemeris products still need independent scientific
  validation.

## Accounts, missions, and caching

Users can register with a name, email, and password and sign in for a 24-hour
Bearer session. Mission owners can invite registered users by email. Accepting
an invitation grants access to that mission and its shared sites. The public
`GET /sites` catalog lists the seven bundled sites. Users can list their own
custom sites with `GET /me/sites`.

PostgreSQL stores accounts, sessions, missions, membership, invitations, and
personal sites. Redis caches generated terrain and ephemerides across accounts
while PostgreSQL stores each account's site name. Expired Redis data can be
regenerated on a later request.

Set `DATABASE_URL` for PostgreSQL and `REDIS_URL` for Redis. Apply the SQL
migrations in numerical order through `003_mission_invitations.sql`. The API
checks for that migration at startup when PostgreSQL is configured. Without
`DATABASE_URL`, account and mission routes return `503` and the bundled catalog
remains available. See the [VPS setup guide](deployment/DATABASE-VPS.md) for
database permissions and Redis configuration. An optional [Redis configuration
template](deployment/redis-cache.conf) is also available.

Custom site registration uses `POST /sites` with an
`Authorization: Bearer TOKEN` header, a name, and coordinates. Latitude must be
within −90° to 90°. East-positive longitude is accepted from −180° to 360° and
normalized to the range [0°, 360°). The API returns `201` for a new site in the
account and `200` when updating the name for the same coordinates.

`SITE_CACHE_TTL_SECONDS` accepts an integer from 1 to 2,592,000 and defaults to
86,400 seconds. A custom site starts in `pending_data` until the first
successful analysis publishes the scientific data and sets the state to
`ready`.

## Custom site analysis

Install the Python dependencies once with Python 3.12 or later.

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r python/requirements.txt
```

The server uses `.venv/bin/python` when available. Set `PYTHON_BIN` to select a
different interpreter. The original GeoTIFFs and regional DEM are stored outside
version control. Set the following variables if your data is in a different
location.

| Variable | Default |
| --- | --- |
| `LOLA_DEM_DIR` | `drive-download-20261114T150317Z-1-001/datos/crudos/lola_sitios_5m` |
| `LOLA_REGIONAL_DEM` | `drive-download-20261114T150317Z-1-001/datos/intermedios/dem_regional/ldem_64_sur_stereo_200m.tif` |

`LOLA_DEM_DIR` must contain the high-resolution `*_final_adj_5mpp_surf.tif`
files. Custom site analysis also uses the Redis settings above.

1. Sign in, register a site with `POST /sites`, and keep the returned `site_id`.
2. Request an analysis with `POST /analyses`, `GET /sites/:site_id`, or the
   export endpoint. Include the Bearer token.
3. On the first request, Python finds the site's ground elevation, builds a
   horizon mask with 360 samples at 1° intervals, generates a PNG heightmap,
   and queries Horizons for both bodies at the requested observer height.
4. TypeScript computes the visibility flags, windows, and metrics. Redis
   publishes the complete data and PNG together and sets the site status to
   `ready` with its available `coverage`.
5. Requests for the same height within the cached date range reuse the
   generated data. A different height or a range outside the cached coverage
   triggers generation. Redis keeps the latest product for each site.
   Changing `step_hours` alone reuses the cached product.

```bash
curl -X POST http://127.0.0.1:3000/analyses \
  -H 'Authorization: Bearer TOKEN' \
  -H 'Content-Type: application/json' \
  -d '{"site_id":"YOUR_SITE_ID","start_utc":"2026-11-14T00:00:00Z","end_utc":"2026-11-14T03:00:00Z","observer_height_m":2}'
```

The default range is `2026-11-01T00:00:00Z` through `2026-12-31T23:00:00Z`.
A custom analysis can span up to 62 days, or 1,489 hourly samples, with
hour-aligned UTC endpoints. Generation runs during the request and has a
240-second timeout. Identical requests on the same instance share the
calculation. A 300-second Redis lock prevents concurrent generation for one
site across instances. Each instance processes one site at a time.

Successful generation refreshes the cache TTL. A failed generation preserves
any previously cached product, and cache hits leave its expiration time in
place. The dynamic PNG is served at `heightmap_url` with `Cache-Control: no-store`.

| HTTP status | Meaning |
| --- | --- |
| `400` | Invalid dates, range longer than 62 days, or unsupported parameters |
| `409` | Another process is generating the site's data or the lock expired during generation |
| `422` | Insufficient terrain coverage |
| `429` | The instance is processing another site |
| `502` | Horizons failed or returned an incompatible or incomplete response |
| `503` | Redis, the DEM, or the Python environment is unavailable |
| `504` | Generation exceeded 240 seconds |

### Terrain coverage and scientific limits

Custom site generation requires a point at least 100 m inside a high-resolution
LOLA tile, continuous nearby data, and continuous terrain out to 150 km in every
direction. Requests outside that coverage return `422`. Add compatible local
GeoTIFFs to `LOLA_DEM_DIR` to extend high-resolution coverage.

The horizon calculation accounts for lunar curvature using spherical geodesics.
It samples the local DEM every 5 m, refined to 1 m within the first 500 m, and
uses a 100 m sampling step for the regional layer out to 150 km. The local DEM
takes precedence where available. The 1° angular resolution can miss narrow
peaks, and the transition between DEMs can introduce elevation discontinuities.
Convergence beyond 150 km has yet to be evaluated.

The generated 16-bit PNG is 512 × 512 pixels. It covers a square centered on the
observer, up to 20 km per side where terrain is available. The `heightmap`
metadata records the actual extent, orientation, and vertical scale.

The generator queries Horizons over HTTPS with a timeout and one retry. It
checks the lunar center and radius, MEAN_ME frame, observer coordinates and
height, time range, and sample count. For custom sites, Horizons is queried at
the requested height, including 5 m. The analysis records provider parameters,
retrieval time, and SHA-256 hashes. Compatibility between the MOON_ME/DE421
terrain data and the MEAN_ME ephemerides still needs independent validation and
site-specific uncertainty estimates.

## Project layout and tests

| Path | Purpose |
| --- | --- |
| [src/domain.ts](src/domain.ts) | Visibility calculations and window detection |
| [src/repository.ts](src/repository.ts) | Precomputed site loading |
| [src/app.ts](src/app.ts) | HTTP routes and input validation |
| [scripts/prepare_data.py](scripts/prepare_data.py) | Import and normalization of bundled site data |
| [data/sites](data/sites) and [public/heightmaps](public/heightmaps) | Bundled datasets and terrain PNGs |
| [python/analyse_site.py](python/analyse_site.py) | Custom site generation |
| [python/horizon](python/horizon) | Horizon calculation utilities |

```bash
npm run build
npm test
npm run test:python
TEST_POSTGRES=1 TEST_REDIS_SERVER_PATH=/path/to/redis-server npm test
TEST_POSTGRES=1 TEST_REDIS_SERVER_PATH=/path/to/redis-server npm run test:live
```

The TypeScript tests cover circular interpolation, horizon equality,
occlusion, short and truncated windows, both observer heights for the seven
bundled sites, API errors, and exports. Integration tests use isolated
PostgreSQL and Redis instances to check account access, mission invitations,
and cache behavior. Set `TEST_POSTGRES=1` with PostgreSQL's `initdb` and
`pg_ctl` available, and supply the Redis executable via
`TEST_REDIS_SERVER_PATH` to enable the corresponding tests.

The Python suite uses synthetic terrain and Horizons responses to test
geometry, coverage, missing data, and validation. The live smoke test
uses local DEMs and queries Horizons to check 2 m and 5 m heights, PNG
downloads, cache reuse, and rejection of sites outside coverage. It writes
its results to `/tmp/light-link-automatic-smoke.json`.

## Deployment

The project uses Vercel Container Runtime (beta) to run Node.js and Python
together. Git-based deployments download the DEMs from NASA and verify their
hashes during the build. Vercel CLI deployments can use a prepared local
package. See the [Vercel deployment guide](deployment/README.md) for
environment variables, external PostgreSQL and Redis, and deployment steps.

`npm run deploy:prepare` builds a smaller Hobby package with losslessly
compressed DEMs for Site01, Site04, and Site11. All seven bundled sites remain
available, while custom site generation is limited to the three included
regions. `npm run deploy:prepare:full` includes all seven DEMs and needs a
larger upload allowance. The deployment packages are excluded from Git.

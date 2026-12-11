# DrawMyTrain — Indian Railways Route Matcher

Draw a line on a map of India and DrawMyTrain finds the real trains that run along it.

The app compares your hand-drawn annotation with every train route in the
[Datameet Indian Railways dataset](https://github.com/datameet/railways). It ranks the closest matches, shows them on the map, and lists their stations and match scores. It also has a journey planner, nearby-railway lookup, track-alignment checks, and an MCP server so AI assistants such as Claude can use the same engine.

## Features

- **Draw and match.** Sketch one or more strokes on an interactive India map. The backend resamples them, matches them with a weighted Fréchet distance, and returns the top trains. The ranking accounts for train class, direction, and route length.
- **Routes gallery.** Browse the matched trains with their distance, major stops, train type, and match score. Matched routes are drawn on the map with station dots.
- **Stations near annotation.** A table of the stations along your drawn path.
- **Journey Planner.** Finds the fastest route between two station codes using Dijkstra's algorithm over a station graph weighted by travel time. It shows direct trains, total time, and stops.
- **Nearby railways.** Click a point to list the trains that pass near it. This uses an R-tree spatial index with a Haversine distance check.
- **Track alignment check.** Compares GPS coordinates with a reference route and reports the maximum deviation against a threshold.
- **Train search.** Prefix-trie autocomplete by train name, number, or type.
- **MCP server.** Exposes the engine as tools for Claude Desktop and other MCP clients.

## Tech stack

| Layer | Technologies |
|-------|--------------|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, TanStack Query, Vercel Analytics |
| Backend | Node.js 22, Express, `@modelcontextprotocol/sdk`, RBush |
| Algorithms | Discrete Fréchet distance, R-tree spatial index, Dijkstra (binary heap), prefix trie, LRU cache, projection scoring |
| Hosting | Vercel (frontend), Render (API + MCP server) |

## Project structure

```
src/
  pages/Index.tsx            Main page
  components/MapCanvas.tsx   Map, drawing tools, gallery, journey planner
  components/NearbyPopup.tsx Nearby-railways popup
  components/AlignmentBadge.tsx  Alignment check result
server/
  index.js          Express API and MCP mount
  matcher.js        Annotation-to-route matching and ranking
  frechet.js        Discrete Fréchet distance with deviation traceback
  spatial-index.js  R-tree index over routes, plus the train trie
  graph.js          Station graph and Dijkstra journey planner
  mcp-handler.js    MCP tool definitions
  trie.js, lru-cache.js, geo-utils.js   Supporting data structures
  data/prebuilt_routes.json.gz          Compact prebuilt route data
scripts/
  bootstrap-data.mjs  Downloads the raw Datameet files
  build-routes.mjs    Streams the raw files into prebuilt_routes.json
public/india-states.geojson  Base map
```

## Getting started

You need Node.js 22 and npm.

```sh
npm install

# Backend (http://localhost:5050)
npm run server

# Frontend (Vite dev server; /api requests are proxied to the backend)
npm run dev
```

Copy `.env.example` to `.env` and adjust the paths if needed. Without overrides, the server reads data from `runtime_data/`.

To rebuild the compact route file from the raw dataset, run:

```sh
npm run build-routes
```

### Other scripts

| Command | Description |
|---------|-------------|
| `npm run build` | Production frontend build to `dist/` |
| `npm run lint` | ESLint |
| `npm test` | Unit tests for the LRU cache, trie, and projection scorer (Node test runner) |

## REST API

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/health` | Service status and spatial-index readiness |
| `POST` | `/api/annotation` | Save the drawn annotation |
| `POST` | `/api/match` | Match an annotation to train routes |
| `POST` | `/api/match-last` | Match the last saved annotation |
| `GET` | `/api/nearby-segments?lat=&lon=&radius=&max=` | Trains near a point |
| `POST` | `/api/verify-alignment` | Check coordinates against a route (`route_id`, `inspection_coordinates`) |
| `GET` | `/api/routes/:trainNo` | Route details (`?geometry=true` includes coordinates) |
| `GET` | `/api/search-trains?q=&max=` | Search trains by name, number, or type |
| `GET` | `/api/journey?from=NDLS&to=MAS` | Fastest journey between two station codes |
| `POST` | `/mcp` | MCP endpoint (streamable HTTP) |

## MCP tools

| Tool | Description |
|------|-------------|
| `get_nearby_rail_segments` | Find trains near a coordinate |
| `verify_track_alignment` | Check GPS coordinates against a reference route |
| `search_trains` | Search trains by name, number, or type |
| `get_route_details` | Full route info with stations and geometry |
| `get_saved_annotation` | Read the user's last drawn annotation |

To connect Claude Desktop, add the server to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "railways-validation-engine": {
      "type": "streamableHttp",
      "url": "https://<your-render-service>.onrender.com/mcp",
      "headers": { "Authorization": "Bearer <MCP_AUTH_TOKEN>" }
    }
  }
}
```

Leave out `headers` if `MCP_AUTH_TOKEN` isn't set.

## Deployment

The frontend is deployed on Vercel as a static Vite build, with `VITE_API_BASE_URL` pointing at the backend. The backend runs on Render's free tier from `render.yaml`. It loads the gzipped prebuilt routes so it stays within the 512 MB memory limit. See [DEPLOY.md](DEPLOY.md) for the full steps and environment variables.

## Data

Train, station, and schedule data come from [datameet/railways](https://github.com/datameet/railways).

## License

See [LICENSE](LICENSE).

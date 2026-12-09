# SafeRoute - Emergency Route Intelligence Engine

**Team VORTEX** (Luqman, Ayesha, Uswa) - CloudForge AI Hackathon '26, Round 1

SafeRoute is a FastAPI backend that finds the best route for an emergency vehicle across a city
road network. The city is a graph: intersections are nodes and roads are edges with a distance.
People report incidents (accidents, obstructions, congestion, closures) on roads, and each one
makes that road more expensive to use, while a closure removes the road completely. Our own
Dijkstra's algorithm then finds the cheapest path. Every route request reads the incidents as
they are right now, so routes update the moment an incident is reported or resolved.

## How it works

1. **Graph** - `data/sample_graph.json` holds 10 nodes (A-J, e.g. A = Fire Station,
   F = City Hospital) and 17 two-way roads (R1-R17) with distances in km. `app/graph.py` loads it once.
2. **Incidents** - stored in memory (a Python dict). Each has a road, a type and a status
   (`active` or `resolved`). Only active incidents affect routing.
3. **Cost rule** - for each road:

   ```
   road cost = distance x (1 + sum of penalties of its ACTIVE incidents)
   ```

   | Incident type | Penalty | Effect on a 2 km road |
   |---|---|---|
   | `accident` | 1.0 | 4.0 |
   | `obstruction` | 0.5 | 3.0 |
   | `congestion` | 0.3 | 2.6 |
   | `closure` | - | road is **impassable** (skipped) |

   Penalties add up: an accident plus an obstruction makes a road cost distance x 2.5.
4. **Dijkstra** - `app/routing.py` is a hand-written Dijkstra using `heapq` (no networkx).
   It always expands the cheapest unfinished node, so the first time it reaches the destination
   it has the cheapest route. Closed roads are left out of the graph. Totals are rounded to 2 decimals.
5. **Response** - path, roads used, total distance, total cost, incidents on the route,
   and incidents avoided (active incidents on the plain shortest-by-distance path that we steered around).
   With `alternatives=true` it also returns a second-best route.

## Architecture

```mermaid
flowchart LR
    Client["Client (Swagger /docs or cURL)"] --> Main["FastAPI app<br/>app/main.py<br/>/, /graph, /route"]
    Main --> Routing["app/routing.py<br/>Dijkstra, find_route"]
    Main --> Incidents["app/incidents.py<br/>/incidents API, in-memory store"]
    Routing --> Graph["app/graph.py<br/>load_graph, road_cost, PENALTIES"]
    Incidents --> Graph
    Graph --> Data[("data/sample_graph.json")]
```

## Setup and run

Requires Python 3.10+.

**Windows**
```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

**Mac/Linux**
```
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Open **http://127.0.0.1:8000/docs** for the Swagger UI (http://127.0.0.1:8000/ redirects there).
Click any endpoint, then "Try it out" and "Execute".

## Run the tests

```
python -m pytest -v
```

- `tests/test_routing.py` - cost rule and Dijkstra
- `tests/test_incidents.py` - incidents API
- `tests/test_api.py` - the full demo story end to end over HTTP

## Endpoints

| Method | Path | Input | Success | Errors |
|---|---|---|---|---|
| GET | `/` | - | redirect to `/docs` | - |
| GET | `/graph` | - | all nodes and roads, each road with its active incidents | - |
| GET | `/route` | `origin`, `destination`, `alternatives` (bool, default false) | route | 404 unknown node, 404 no path, 422 missing param |
| POST | `/incidents` | `{"road_id", "type", "description"}` | 201 incident | 404 unknown road, 422 bad type |
| GET | `/incidents` | `status` = `active` (default), `resolved` or `all` | list of incidents | 422 |
| PATCH | `/incidents/{id}` | `{"status": "resolved"}` | updated incident | 404 unknown id, 422 |

Errors always look like `{"detail": "message"}`.

## Demo story (cURL)

Start the server first (`uvicorn app.main:app --reload`). Restarting the server clears all incidents.

**Windows (Command Prompt / cmd.exe)** - run the lines in order; steps match the Mac/Linux block below.
In PowerShell, use Swagger instead or call `cmd /c` with these lines, since PowerShell quotes differently.
```
curl "http://127.0.0.1:8000/route?origin=A&destination=F"

curl -X POST "http://127.0.0.1:8000/incidents" -H "Content-Type: application/json" -d "{\"road_id\": \"R2\", \"type\": \"accident\", \"description\": \"Two cars collided\"}"
curl "http://127.0.0.1:8000/route?origin=A&destination=F"

curl -X POST "http://127.0.0.1:8000/incidents" -H "Content-Type: application/json" -d "{\"road_id\": \"R5\", \"type\": \"closure\", \"description\": \"Road works\"}"
curl "http://127.0.0.1:8000/route?origin=A&destination=F"

curl -X PATCH "http://127.0.0.1:8000/incidents/1" -H "Content-Type: application/json" -d "{\"status\": \"resolved\"}"
curl -X PATCH "http://127.0.0.1:8000/incidents/2" -H "Content-Type: application/json" -d "{\"status\": \"resolved\"}"
curl "http://127.0.0.1:8000/route?origin=A&destination=F"
```

**Mac/Linux**
```bash
# 1. Fire Station (A) to City Hospital (F): A-B-C-F, cost 6.0
curl "http://127.0.0.1:8000/route?origin=A&destination=F"

# 2. Accident on R2 (B-C): route becomes A-D-E-F, cost 6.5
curl -X POST http://127.0.0.1:8000/incidents -H 'Content-Type: application/json' \
  -d '{"road_id": "R2", "type": "accident", "description": "Two cars collided"}'
curl "http://127.0.0.1:8000/route?origin=A&destination=F"

# 3. Closure on R5 (D-E): route becomes A-B-E-F, cost 7.0
curl -X POST http://127.0.0.1:8000/incidents -H 'Content-Type: application/json' \
  -d '{"road_id": "R5", "type": "closure", "description": "Road works"}'
curl "http://127.0.0.1:8000/route?origin=A&destination=F"

# 4. Resolve both incidents: A-B-C-F comes back
curl -X PATCH http://127.0.0.1:8000/incidents/1 -H 'Content-Type: application/json' -d '{"status": "resolved"}'
curl -X PATCH http://127.0.0.1:8000/incidents/2 -H 'Content-Type: application/json' -d '{"status": "resolved"}'
curl "http://127.0.0.1:8000/route?origin=A&destination=F"
```

Other useful calls: `curl "http://127.0.0.1:8000/graph"`, `curl "http://127.0.0.1:8000/incidents?status=all"`,
`curl "http://127.0.0.1:8000/route?origin=A&destination=F&alternatives=true"`.

## Edge cases handled

- **Unknown node** (`origin=Z`) -> 404 `Unknown node: Z`.
- **No possible path** (every road into the destination closed) -> 404
  `No route from A to F: all paths are blocked by closures`.
- **Origin equals destination** -> path `[origin]`, distance and cost 0.
- **Unknown road** when reporting -> 404 `Unknown road: R99`.
- **Bad incident type, bad status, missing query param, description over 200 chars** -> 422.
- **Unknown incident id** on PATCH -> 404 `Incident 99 not found`.
- **Resolved incidents** are ignored by routing; several incidents on one road add up.
- **Broken map data** (road to a missing node, distance <= 0) fails at load with a clear error.
- User mistakes never cause a 500.

## Project structure

```
vortex/
├── app/
│   ├── __init__.py
│   ├── main.py          # FastAPI app: /, /graph, /route, includes the incidents router
│   ├── graph.py         # load the map, PENALTIES, road_cost
│   ├── routing.py       # hand-written Dijkstra, find_route, errors
│   ├── incidents.py     # /incidents API and in-memory store
│   └── models.py        # Pydantic request/response schemas
├── data/
│   └── sample_graph.json  # 10 nodes, 17 roads
├── docs/                # scope, API contract, requirements, plans
├── tests/
│   ├── test_routing.py
│   ├── test_incidents.py
│   └── test_api.py
├── requirements.txt     # fastapi, uvicorn[standard], pytest, httpx
└── README.md
```

## Tech

Python 3.10+, FastAPI, Uvicorn, Pydantic, pytest, httpx. No database, no frontend, no networkx.

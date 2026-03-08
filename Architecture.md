# Architecture

A technical overview of AzerothPanel's design — stack, project layout, and key architectural decisions.

---

## Stack

| Layer | Technology |
|---|---|
| **Frontend** | React 18 + TypeScript 5.7, Vite 6, Tailwind CSS 3, Zustand 5, TanStack React Query v5, axios, Monaco Editor |
| **Backend** | Python 3.12, FastAPI 0.115, uvicorn, SQLAlchemy 2 (async), aiosqlite (SQLite), aiomysql (game DBs) |
| **Database (panel)** | SQLite (`data/panel.db`) — stores settings, users, instance config, backup records |
| **Database (game)** | MySQL / MariaDB — AzerothCore's `auth`, `world`, `characters` databases |
| **Serving** | nginx reverse proxy serving static frontend + proxying `/api` and `/ws` to backend |
| **Containerisation** | Docker Compose v2; backend runs with `network_mode: host` |
| **Host daemon** | `backend/ac_host_daemon.py` — runs **outside** Docker, owns AzerothCore process PIDs |

---

## Project Layout

```
.                          Root: Makefile, docker-compose.yml, nginx.conf, .env.example
backend/                   FastAPI application
  ac_host_daemon.py        Host-side daemon (TCP socket, runs outside Docker)
  requirements.txt         Pinned Python dependencies
  app/
    main.py                App factory: FastAPI instance, CORS, lifespan hooks, logging
    core/
      config.py            Pydantic BaseSettings (reads backend/.env)
      database.py          Async SQLAlchemy engine, SQLite init, migrations
      security.py          JWT create/verify, password hashing, get_current_user dependency
    models/
      panel_models.py      SQLAlchemy ORM models (PanelSettings, WorldServerInstance, …)
      schemas.py           Pydantic request/response schemas
    api/v1/
      router.py            Aggregates all endpoint routers under /api/v1
      endpoints/           One file per feature: auth, server, instances, logs,
                           players, database, installation, compilation,
                           settings, data_extraction, modules, configs, backup
    api/websockets/
      logs.py              WebSocket handler for live log tailing (/ws/logs)
    services/
      panel_settings.py    CRUD helpers for key/value panel settings
      azerothcore/
        server_manager.py  Daemon-aware process start/stop (falls back to subprocess)
        compiler.py        CMake/make runner, yields output lines
        installer.py       AzerothCore installation steps
        soap_client.py     HTTP SOAP client (httpx)
        module_manager.py  Git-based module install/remove
      backup/
        backup_manager.py  Backup scheduling, execution, and storage providers
      logs/
        log_manager.py     Log file discovery and tailing helpers
frontend/
  src/
    App.tsx                Route definitions (React Router v6)
    services/api.ts        axios API client — all HTTP calls go here
    store/index.ts         Zustand global store (auth token, server status)
    types/index.ts         Shared TypeScript type definitions
    pages/                 One .tsx per panel page
    components/            layout/ (Header, Sidebar, Layout) + ui/ (Button, Card, …)
  vite.config.ts           Dev proxy: /api → :8000, /ws → ws://localhost:8000
```

---

## Key Design Decisions

### Host Daemon

Because Docker containers cannot manage processes on the host OS, `ac_host_daemon.py` runs as a **systemd service** outside of Docker. The backend container communicates with it over a local TCP socket to start/stop AzerothCore processes. If the daemon is unavailable, the backend falls back to direct subprocess execution (e.g. during development without Docker).

### `network_mode: host`

The backend Docker container uses `network_mode: host` so that `127.0.0.1` inside the container resolves to the host machine. This is required to reach:
- The AzerothCore MySQL databases (typically on `127.0.0.1:3306`)
- The SOAP endpoint (`127.0.0.1:7878`)
- The host daemon socket

### Panel Settings in SQLite

Runtime configuration (AC paths, MySQL credentials, SOAP config) is stored in the `panel_settings` SQLite table as key/value pairs — not in environment variables. This allows administrators to change settings at runtime from the [[Settings]] page without restarting the container. Access via `await panel_settings.get_settings_dict()`.

### Schema Migrations

AzerothPanel has no separate migration tool. New SQLite columns are added via `ALTER TABLE … ADD COLUMN IF NOT EXISTS` statements in `backend/app/core/database.py:run_panel_db_migrations()`, which runs on every app startup. This is safe because the statements are guarded by `try/except`.

### WebSocket Log Streaming

The log viewer uses a WebSocket connection (`/ws/logs`) backed by `backend/app/api/websockets/logs.py`. The backend tails the selected log file and streams new lines to the browser in real time using `asyncio`.

### Frontend State

- **Zustand** stores the JWT auth token and coarse server status (needed by the header).
- **TanStack React Query** handles all API data fetching with automatic background refetching, caching, and loading/error states.

---

## Authentication Flow

```
1. POST /api/v1/auth/login  { username, password }
2. Backend verifies password hash (bcrypt)
3. Returns JWT (HS256, configurable expiry)
4. Frontend stores token in Zustand + localStorage
5. All subsequent requests include: Authorization: Bearer <token>
6. Backend validates token via get_current_user dependency on every protected route
```

---

## API Convention

- All REST endpoints live under `/api/v1/`
- One router file per feature in `backend/app/api/v1/endpoints/`
- All routers are aggregated in `backend/app/api/v1/router.py`
- Every request/response body has a matching Pydantic schema in `backend/app/models/schemas.py`
- Swagger UI available at `http://localhost:8000/docs` when running in dev

---

## Related Pages

- [[API-Reference]] — Complete REST endpoint reference
- [[Contributing]] — How to add new endpoints and pages
- [[Configuration]] — Environmental variables and settings

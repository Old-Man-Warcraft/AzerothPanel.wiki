# Contributing

Thank you for your interest in contributing to AzerothPanel! This page covers everything you need to set up a dev environment, follow project conventions, and submit a pull request.

---

## Table of Contents

1. [Code of Conduct](#code-of-conduct)
2. [Development Setup](#development-setup)
3. [Project Structure](#project-structure)
4. [Making Changes](#making-changes)
5. [Validation Checklist](#validation-checklist)
6. [Submitting a Pull Request](#submitting-a-pull-request)
7. [Reporting Bugs](#reporting-bugs)
8. [Requesting Features](#requesting-features)

---

## Code of Conduct

This project follows the [Contributor Covenant Code of Conduct](https://github.com/scarecr0w12/AzerothPanel/blob/main/CODE_OF_CONDUCT.md). By participating you agree to uphold it.

---

## Development Setup

### Prerequisites

| Tool | Minimum version |
|---|---|
| Git | 2.x |
| Docker & Docker Compose v2 | Latest stable |
| Node.js | 20 LTS |
| Python | 3.12 |

### 1. Fork and clone

```bash
git clone https://github.com/<your-username>/AzerothPanel.git
cd AzerothPanel
```

### 2. Environment files

```bash
cp .env.example .env
cp backend/.env.example backend/.env
```

Edit `backend/.env` — minimum required:

```dotenv
SECRET_KEY=<output of: openssl rand -hex 32>
PANEL_ADMIN_USER=admin
PANEL_ADMIN_PASSWORD=change_me
```

### 3. Backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Swagger UI: http://localhost:8000/docs

### 4. Frontend

```bash
cd frontend
npm install
npm run dev   # http://localhost:5173 with HMR
```

The Vite dev server proxies `/api` → `http://localhost:8000` and `/ws` → `ws://localhost:8000`.

### 5. Full stack (Docker)

```bash
make docker-up     # build & start
make docker-logs   # tail logs
make docker-down   # stop
```

---

## Project Structure

```
backend/app/
  api/v1/endpoints/   # one file per feature (auth, server, players, …)
  core/               # config, database, JWT security
  models/             # SQLAlchemy ORM models + Pydantic schemas
  services/           # business logic (server_manager, compiler, backup, …)

frontend/src/
  pages/              # one .tsx per panel page
  components/         # layout/ + ui/ shared components
  services/api.ts     # all axios HTTP calls
  store/index.ts      # Zustand global state
  types/index.ts      # shared TypeScript types
```

See [[Architecture]] for a full layout diagram and design explanation.

---

## Making Changes

### Adding a backend endpoint

1. Create or extend a file in `backend/app/api/v1/endpoints/`.
2. Add Pydantic request/response schemas to `backend/app/models/schemas.py`.
3. Register the new router in `backend/app/api/v1/router.py`.
4. For new SQLite columns, add an `ALTER TABLE … ADD COLUMN IF NOT EXISTS` block in `backend/app/core/database.py:run_panel_db_migrations()`.

### Adding a Python dependency

```bash
source backend/.venv/bin/activate
pip install <package>
pip freeze > backend/requirements.txt
```

Commit the updated `requirements.txt`.

### Adding a frontend page

1. Create `frontend/src/pages/MyPage.tsx`.
2. Register the route in `frontend/src/App.tsx`.
3. Add a nav link in `frontend/src/components/layout/Sidebar.tsx`.
4. Add API helpers in `frontend/src/services/api.ts`.
5. Add shared types in `frontend/src/types/index.ts`.

### Style guidelines

- **TypeScript**: strict mode — all types must be explicit. Avoid `any`.
- **Python**: PEP 8; async/await throughout; thin endpoint handlers (business logic in `services/`).
- **CSS**: Tailwind utility classes only — no custom CSS files unless unavoidable.
- Do **not** add docstrings, comments, or type annotations to code you didn't change.
- Do **not** add error handling for impossible code paths — trust framework guarantees.

---

## Validation Checklist

All of the following must pass before committing:

```bash
# TypeScript — zero errors required
cd frontend && npx tsc --noEmit

# Frontend production build
cd frontend && npm run build

# Python syntax check (from backend/ with venv active)
find app -name "*.py" | xargs python -m py_compile

# Docker Compose config validation
docker compose config --quiet
```

> **Note:** `npm run lint` is excluded — ESLint v9 is installed but has no config file. Do not run it.

---

## Submitting a Pull Request

1. Create a feature branch off `main`:
   ```bash
   git checkout -b feat/my-feature
   ```
2. Make your changes and validate (see checklist above).
3. Commit with a clear, imperative message:
   ```
   feat: add player character export to CSV
   fix: prevent worldserver restart race condition
   docs: update backup configuration reference
   ```
4. Push and open a PR against `main`. Fill in the PR template completely.
5. Make sure all CI checks pass before requesting review.

---

## Reporting Bugs

Use the [Bug Report issue template](https://github.com/scarecr0w12/AzerothPanel/issues/new/choose). Include:

- Steps to reproduce
- Expected vs. actual behaviour
- Relevant log output (`make docker-logs`)
- Your environment (OS, Docker version, AzerothCore version)

---

## Requesting Features

Use the [Feature Request issue template](https://github.com/scarecr0w12/AzerothPanel/issues/new/choose). Describe the problem you are solving, your proposed solution, and any alternatives you considered.

# Quick Start

Get AzerothPanel running in under 5 minutes using Docker Compose.

---

## Prerequisites

- Docker Engine 24.x and Docker Compose v2
- A running AzerothCore MySQL instance (auth, world, characters databases)
- AzerothCore compiled and installed on the host

---

## Steps

### 1. Clone the repository

```bash
git clone https://github.com/scarecr0w12/AzerothPanel.git
cd AzerothPanel
```

### 2. Create environment files

```bash
cp .env.example .env
cp backend/.env.example backend/.env
```

Open `backend/.env` and set the three required values:

```dotenv
SECRET_KEY=<run: openssl rand -hex 32>
PANEL_ADMIN_USER=admin
PANEL_ADMIN_PASSWORD=your_secure_password
```

### 3. Start the panel

```bash
make docker-up
```

Open **http://localhost** in your browser and log in with the credentials you just set.

### 4. Configure AzerothCore settings

Navigate to **Settings** in the sidebar and fill in:

| Setting | Description |
|---|---|
| AC Path | Absolute path to your AzerothCore install (e.g. `/opt/azerothcore`) |
| MySQL Host / Port | Typically `127.0.0.1` / `3306` |
| MySQL User / Password | Your AzerothCore MySQL credentials |
| SOAP Host / Port | AzerothCore SOAP endpoint — default `127.0.0.1:7878` |
| SOAP User / Password | A GM account in AzerothCore |

Save settings. The panel is now fully operational.

---

## What's Next?

- [[Server-Control]] — Start/stop worldserver and authserver
- [[Player-Management]] — Browse and manage players
- [[Log-Viewer]] — Watch server logs in real time
- [[Installation]] — Full installation options (manual, reverse proxy, updating)
- [[Configuration]] — All environment variables and settings reference

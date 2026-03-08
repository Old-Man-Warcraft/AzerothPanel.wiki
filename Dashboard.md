# Dashboard

The Dashboard is the first page you see after logging in. It gives a live overview of your AzerothCore server and panel status.

---

## Layout

### Server Status Cards

Four status cards displayed at the top:

| Card | What it shows |
|---|---|
| **Worldserver** | Running / Stopped, PID, uptime |
| **Authserver** | Running / Stopped, PID |
| **Online Players** | Number of players currently on the server (via SOAP) |
| **Server Info** | AzerothCore build info and revision (via SOAP) |

Status is polled automatically every 10 seconds. The indicator badge turns green when the service is running, red when stopped, and grey when unreachable.

### Quick-Action Buttons

Alongside each status card you'll find quick-access buttons to start/stop each service without navigating to [[Server-Control]].

### Recent Activity

A scrollable activity feed shows the last few significant panel events (server starts/stops, config saves, backups) with timestamps.

---

## Status Polling

The dashboard uses [TanStack React Query](https://tanstack.com/query) to keep status fresh:

- **Server status** – polled every 10 s via `GET /api/v1/server/status`
- **SOAP info** – polled every 30 s via `GET /api/v1/server/info`

If the worldserver is not running, SOAP calls will return a "cannot connect" message — this is expected and not an error.

---

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| All cards show grey "Unknown" | Panel cannot reach the backend — check `make docker-logs` |
| Player count always 0 | SOAP not configured or worldserver not running |
| Status never updates | Browser tab may have been backgrounded; refresh the page |

---

## Related Pages

- [[Server-Control]] — Start/stop servers
- [[Settings]] — Configure SOAP credentials and paths
- [[Log-Viewer]] — Live server logs

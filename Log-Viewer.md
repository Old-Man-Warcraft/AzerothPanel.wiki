# Log Viewer

The **Log Viewer** page streams AzerothCore log files in real time and lets you browse, search, and download log history.

---

## Log Sources

The panel discovers log files from the AzerothCore log directory. Common sources:

| Source | File |
|---|---|
| `worldserver` | `worldserver.log` |
| `authserver` | `authserver.log` |
| `dberror` | `DBErrors.log` |
| `gm` | `gm.log` (GM command log) |

The available sources depend on your AzerothCore logging configuration in `worldserver.conf` and `authserver.conf`.

---

## Real-Time Streaming

Click **Stream** (or the play icon) next to a log source to open a live WebSocket tail. New log lines appear automatically at the bottom of the view. Click **Stop** to disconnect the stream.

The WebSocket endpoint is `/ws/logs?source=<source>&token=<jwt>`.

---

## Historical View

Enter the number of lines to fetch in the **Lines** field and click **Load**. The panel fetches the last N lines from the log file. This uses the REST endpoint:

```
GET /api/v1/logs/{source}?lines=200
```

---

## Downloading Logs

Click **Download** to save the current log file to disk. The browser will prompt you to save the file. Useful for sending logs to support or archiving before a server wipe.

```
GET /api/v1/logs/{source}/download
```

---

## API Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v1/logs/sources` | List available log sources |
| `GET` | `/api/v1/logs/{source}` | Get last N lines (query param `lines`) |
| `GET` | `/api/v1/logs/{source}/size` | Get file size of a log source |
| `GET` | `/api/v1/logs/{source}/download` | Download log as file attachment |

### WebSocket

```
WS /ws/logs?source=worldserver&token=<jwt_token>
```

The server pushes new log lines as plain-text messages. The connection stays open until the client disconnects or the server restarts.

---

## Troubleshooting

**No log sources appear**
- Check that **AC Path** is set correctly in Settings.
- Verify the log directory exists under your AzerothCore installation.
- The worldserver or authserver must have been run at least once to create log files.

**Log stream disconnects frequently**
- Check that nginx (or your reverse proxy) is configured with a long `proxy_read_timeout` for WebSocket connections (see [[Installation]]).
- The panel uses automatic reconnect with exponential backoff on the frontend.

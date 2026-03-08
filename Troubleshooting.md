# Troubleshooting

Common issues and their solutions.

---

## Panel Won't Start

### "address already in use" on port 8000

```bash
# Find what is using the port
sudo lsof -i :8000
# or
sudo ss -tlnp | grep 8000
```

Kill the conflicting process or change the panel port.

### Docker containers exit immediately

```bash
make docker-logs   # view logs from all containers
```

Check for errors in the backend output. Common causes:
- `backend/.env` is missing or has incorrect values
- `PANEL_DB_URL` points to a directory that doesn't exist

---

## Can't Log In

### "Invalid credentials"

- Check `PANEL_ADMIN_USER` and `PANEL_ADMIN_PASSWORD` in `backend/.env`.
- These values are seeded into the database on **first startup only**. If you changed them after the database was created, you need to reset the password via the database:
  ```bash
  docker exec -it azerothpanel-backend bash
  python -c "
  from app.core.security import get_password_hash
  print(get_password_hash('new_password'))
  "
  # Then update the panel.db:
  sqlite3 /data/panel.db "UPDATE panel_users SET password_hash='<hash>' WHERE username='admin';"
  ```

### JWT expiry

Tokens expire after `ACCESS_TOKEN_EXPIRE_MINUTES` minutes (default 1440 = 24h). Simply log in again to get a new token.

---

## Frontend Shows "Network Error"

1. Ensure the backend is running on port 8000.
2. In development mode, check `vite.config.ts` proxy target matches `http://localhost:8000`.
3. In Docker mode, check nginx is running (`docker ps` — look for the frontend container).
4. Open browser DevTools → Network and inspect the failing request for more details.

---

## Server Control Issues

### Start/Stop buttons don't work

- Check that **Worldserver Binary** / **Authserver Binary** paths in Settings are correct and the files are executable.
- In Docker, the backend runs with `network_mode: host`, so it can reach the host's AzerothCore processes.

### Server starts but immediately stops

- Check the server log in [[Log-Viewer]] — the most common causes are missing data files or database errors.
- Ensure Data Extraction has been completed (see [[Data-Extraction]]).

---

## SOAP Issues

### Commands return "connection refused"

- Make sure the worldserver is **running**.
- Verify `SOAP.Enabled = 1` in `worldserver.conf`.
- Confirm the SOAP host/port/user/password in [[Settings]] match `worldserver.conf`.

### Commands return "authentication failed"

- The SOAP user account must exist in the `acore_auth` database and have GM level 3.
- Create it from the worldserver console:
  ```
  account create panelsoap mypassword
  account set gmlevel panelsoap 3 -1
  ```

---

## Database Connection Issues

### "Can't connect to MySQL server"

- Verify MySQL is running: `systemctl status mysql`
- Test the connection manually:
  ```bash
  mysql -h 127.0.0.1 -u azerothcore -p acore_auth
  ```
- Since the backend container uses `network_mode: host`, `127.0.0.1` resolves to the actual host machine.

### "Access denied for user"

- Confirm the MySQL username and password in [[Settings]] are correct.
- Check MySQL user has privileges on all three databases.
- Use the **Test Connection** button on the Settings page for instant feedback.

---

## Log Viewer Issues

### No log sources appear

- AzerothCore binaries must have been started at least once to create log files.
- Check that **AC Path** is set correctly in [[Settings]].

### Log stream disconnects constantly

- Ensure nginx (or your reverse proxy) has `proxy_read_timeout 3600s` for WebSocket connections.
- The frontend automatically reconnects with exponential backoff.

---

## Data Extraction Issues

### "Client path not found"

- Set `CLIENT_PATH` in root `.env` **before** running `make docker-up`.
- After changing `.env`, restart containers: `make docker-restart`

### Download fails

- Check that the panel server has outbound internet access.
- Try the extraction again — network glitches are transient.

---

## Compilation Issues

### CMake not found

Install build tools on the host:
```bash
sudo apt install -y cmake make clang
```

### Build fails with configure errors

Run cmake manually to see the full output:
```bash
cd /opt/azerothcore/build
cmake .. -DCMAKE_BUILD_TYPE=RelWithDebInfo
```

---

## General Debug Commands

```bash
# View all container logs
make docker-logs

# Check running containers
docker ps

# View backend logs only
docker logs azerothpanel-backend -f

# View nginx logs only
docker logs azerothpanel-frontend -f

# Connect to backend container
docker exec -it azerothpanel-backend bash

# Check panel SQLite database
sqlite3 /data/panel.db ".tables"
sqlite3 /data/panel.db "SELECT * FROM panel_settings;"
```

---

## See Also

- [[Installation]] — setup guide
- [[Configuration]] — environment variable reference
- [[Security]] — security hardening

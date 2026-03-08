# Settings

The **Settings** page is where you configure AzerothPanel's connections to AzerothCore. All values are stored in the panel's SQLite database and take effect immediately after saving — no restart required.

---

## AzerothCore Paths

| Field | Default | Description |
|---|---|---|
| **AC Path** | `/opt/azerothcore` | Root of the AzerothCore installation on the host. |
| **Build Dir** | `build` | CMake build directory, relative to AC Path. |
| **Data Dir** | `<AC_PATH>/data` | Directory containing DBC, Maps, VMaps, MMaps. |
| **Worldserver Binary** | `<AC_PATH>/bin/worldserver` | Full path to the worldserver executable. |
| **Authserver Binary** | `<AC_PATH>/bin/authserver` | Full path to the authserver executable. |

---

## MySQL — Auth Database

| Field | Default | Description |
|---|---|---|
| **Host** | `127.0.0.1` | MySQL server hostname. |
| **Port** | `3306` | MySQL port. |
| **User** | — | MySQL username with access to `acore_auth`. |
| **Password** | — | MySQL password. |
| **Database** | `acore_auth` | Auth database name. |

---

## MySQL — World Database

Same fields as Auth. Database name is usually `acore_world`.

---

## MySQL — Characters Database

Same fields as Auth. Database name is usually `acore_characters`.

---

## SOAP

| Field | Default | Description |
|---|---|---|
| **Host** | `127.0.0.1` | Must match `SOAP.IP` in `worldserver.conf`. |
| **Port** | `7878` | Must match `SOAP.Port` in `worldserver.conf`. |
| **User** | — | In-game account with GM level 3. |
| **Password** | — | Password for the SOAP account. |

SOAP must also be enabled in `worldserver.conf`:
```ini
SOAP.Enabled = 1
SOAP.IP      = 127.0.0.1
SOAP.Port    = 7878
```

---

## Testing Connections

Each MySQL section has a **Test Connection** button that immediately attempts to connect with the supplied credentials and reports success or the error.

The SOAP test runs `server info` via the SOAP interface.

---

## API Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v1/settings` | Get all current panel settings |
| `PUT` | `/api/v1/settings` | Update panel settings |
| `POST` | `/api/v1/settings/test-db` | Test a MySQL connection |

### GET /api/v1/settings response example

```json
{
  "ac_path": "/opt/azerothcore",
  "ac_build_dir": "build",
  "ac_data_path": "/opt/azerothcore/data",
  "worldserver_binary": "/opt/azerothcore/bin/worldserver",
  "authserver_binary": "/opt/azerothcore/bin/authserver",
  "db_auth_host": "127.0.0.1",
  "db_auth_port": 3306,
  "db_auth_user": "azerothcore",
  "db_auth_password": "***",
  "db_auth_name": "acore_auth",
  "db_world_host": "127.0.0.1",
  "db_world_port": 3306,
  "db_world_user": "azerothcore",
  "db_world_password": "***",
  "db_world_name": "acore_world",
  "db_characters_host": "127.0.0.1",
  "db_characters_port": 3306,
  "db_characters_user": "azerothcore",
  "db_characters_password": "***",
  "db_characters_name": "acore_characters",
  "soap_host": "127.0.0.1",
  "soap_port": 7878,
  "soap_user": "panelsoap",
  "soap_password": "***"
}
```

---

## See Also

- [[Configuration]] — environment variable reference
- [[Security]] — hardening recommendations
- [[Getting-Started]] — first-time setup walkthrough

# Installation Wizard

The **Installation** page guides you through running the AzerothCore data installation steps and editing server config files from the browser.

---

## Overview

After compiling AzerothCore for the first time, you must run several setup steps to populate the databases and prepare the server. The Installation Wizard automates these steps with live SSE progress output.

---

## Running the Installer

1. Navigate to **Installation** in the sidebar.
2. Ensure that:
   - AzerothCore has been compiled (see [[Compilation]])
   - MySQL credentials are configured in [[Settings]]
3. Click **Run Installer**.

Progress lines stream in real time. The installer runs the standard AzerothCore database import steps:
- Create databases if they don't exist
- Import base SQL files
- Apply database updates

The operation can take several minutes depending on your hardware.

---

## Installation Status

The status panel shows the current step and whether the last run succeeded or failed. You can re-run the installer safely — the SQL updates use `IF NOT EXISTS` guards and are idempotent.

---

## Editing Configuration Files In-Browser

The Installation page also provides an in-browser editor for `worldserver.conf` and `authserver.conf`. The key-value pairs are parsed and displayed as a form — you can edit values without knowing the exact file format.

### Worldserver configuration

Navigate to the **worldserver.conf** tab to view and edit all configuration keys. Common settings:

| Key | Description |
|---|---|
| `SOAP.Enabled` | Enable SOAP interface (`1` = enabled) |
| `SOAP.IP` | SOAP bind IP (use `127.0.0.1`) |
| `SOAP.Port` | SOAP port (default `7878`) |
| `Ra.Enable` | Enable Remote Access console |
| `MaxPlayerLevel` | Maximum character level |
| `GameType` | Server game type (PvP/PvE/RP) |
| `RealmZone` | Realm locale zone |
| `LoginDatabase.Info` | Auth DB connection string |
| `WorldDatabase.Info` | World DB connection string |
| `CharactersDatabase.Info` | Characters DB connection string |

### Authserver configuration

Navigate to the **authserver.conf** tab for auth-side settings.

> **After saving**, worldserver/authserver must be restarted for changes to take effect. Use [[Server-Control]] to restart them.

---

## API Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v1/installation/status` | Get latest installation status |
| `POST` | `/api/v1/installation/run` | Start the installer (SSE stream) |
| `GET` | `/api/v1/installation/config/worldserver` | Read worldserver.conf as key-value pairs |
| `PUT` | `/api/v1/installation/config/worldserver` | Write worldserver.conf key-value pairs |
| `GET` | `/api/v1/installation/config/authserver` | Read authserver.conf as key-value pairs |
| `PUT` | `/api/v1/installation/config/authserver` | Write authserver.conf key-value pairs |

---

## Troubleshooting

**Installer fails with "database access denied"**
- Check MySQL credentials in [[Settings]].
- The MySQL user must have `CREATE DATABASE` privileges for the initial import.

**Installer seems stuck**
- Check the [[Log-Viewer]] for worldserver/authserver logs.
- Check if MySQL is running: `systemctl status mysql`

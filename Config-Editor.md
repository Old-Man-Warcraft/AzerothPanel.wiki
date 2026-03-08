# Config Editor

The **Config Editor** page provides a syntax-highlighted, in-browser editor for `worldserver.conf`, `authserver.conf`, and any installed module configuration files.

---

## Overview

Instead of SSH-ing into the server to edit `.conf` files, the Config Editor lets you:
- View and edit any configuration file in the AzerothCore config directory
- Use Monaco Editor (the same editor powering VS Code) with syntax highlighting
- Save changes directly to disk

> **Important**: Changes to `worldserver.conf` and `authserver.conf` require a server **restart** to take effect. Use the [[Server-Control]] page to restart servers after saving.

---

## Available Files

The editor lists all `.conf` files found in the AzerothCore configuration directory:

- `worldserver.conf`
- `authserver.conf`
- Module configs (e.g. `mod-transmog.conf`, `mod-npc-bots.conf`)

Select a file from the dropdown to open it in the editor.

---

## Editing

The Monaco Editor supports:
- Syntax highlighting for `.conf` files
- Line numbers
- Find & Replace (`Ctrl+H`)
- Jump to line (`Ctrl+G`)
- Undo/Redo

After making changes, click **Save** to write the file to disk. A confirmation message appears at the bottom of the screen.

---

## Config File Format

AzerothCore uses a key = value format:

```ini
# This is a comment
SOAP.Enabled = 1
SOAP.IP = "127.0.0.1"
SOAP.Port = 7878

MaxPlayerLevel = 80
GameType = 0   # 0=Normal, 1=PvP, 6=RP, 8=RPPvP

# Database connection
LoginDatabase.Info = "127.0.0.1;3306;azerothcore;password;acore_auth"
```

---

## Common worldserver.conf Settings

| Key | Default | Description |
|---|---|---|
| `SOAP.Enabled` | `0` | Must be `1` for panel commands to work |
| `MaxPlayerLevel` | `80` | Maximum level players can reach |
| `GameType` | `0` | Game type (0=Normal, 1=PvP, 6=RP) |
| `RealmZone` | `1` | Realm locale (1=Development, 8=English US, etc.) |
| `PlayerLimit` | `100` | Max concurrent players |
| `Rate.XP.Kill` | `1` | Experience rate multiplier |
| `Rate.XP.Quest` | `1` | Quest XP rate multiplier |
| `Rate.Drop.Item.Poor` | `1` | Drop rate for grey (poor) items |
| `Motd` | `"..."` | Message of the Day shown on login |
| `AllowTwoSide.Accounts` | `0` | Allow players to have both faction characters |
| `GM.InGMList.Enable` | `1` | Show GMs in `/who` with a GM badge |

---

## API Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v1/configs` | List all available config files |
| `GET` | `/api/v1/configs/{filename}` | Read a config file's contents |
| `PUT` | `/api/v1/configs/{filename}` | Write updated contents to a config file |

---

## Safety Notes

- The editor writes **directly to the file** — there is no autosave or versioning.
- Back up config files before making major changes (use [[Backup-Restore]]).
- Check the [[Log-Viewer]] after restarting a server if it fails to start — syntax errors in `.conf` files are logged there.

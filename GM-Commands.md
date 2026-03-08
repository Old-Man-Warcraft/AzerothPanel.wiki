# GM Commands

The **GM Commands** feature lets you send any AzerothCore GM command directly from the panel browser — no in-game client or SSH session required. Commands are delivered to a running worldserver via the **SOAP** protocol.

---

## Prerequisites

SOAP must be enabled in your `worldserver.conf`:

```ini
SOAP.Enabled = 1
SOAP.IP      = 127.0.0.1
SOAP.Port    = 7878
```

And configured in AzerothPanel's [[Settings]] page:

| Setting | Value |
|---|---|
| SOAP Host | `127.0.0.1` (or remote host) |
| SOAP Port | `7878` |
| SOAP User | A GM account (Security level ≥ 3 recommended) |
| SOAP Password | That account's password |

The SOAP account must exist in the `account` table of the `auth` database and have a sufficient security level in `account_access`.

---

## Sending a Command

1. Navigate to **GM Commands** in the sidebar (or use the quick-send bar on the [[Dashboard]]).
2. Type any valid AzerothCore command in the input box — the leading `.` is optional.
3. Click **Send** or press Enter.
4. The server's response appears in the output area below.

Multiple commands can be sent in sequence; responses are shown in order.

---

## Commonly Used Commands

### Server management
| Command | Effect |
|---|---|
| `server info` | Show server revision and uptime |
| `server motd` | Show the current MOTD |
| `server motd set <text>` | Change the MOTD |
| `server announce <text>` | Broadcast a message to all online players |
| `server notify <text>` | Show a notification on all clients (blue text) |
| `server shutdown 30` | Scheduled shutdown in 30 seconds |
| `server restart 30` | Scheduled restart in 30 seconds |
| `server shutdown cancel` | Cancel a pending shutdown |

### Player management
| Command | Effect |
|---|---|
| `account online` | List online accounts |
| `kick <player>` | Kick a player |
| `ban account <account> <duration> <reason>` | Ban an account |
| `unban account <account>` | Remove an account ban |
| `character level <player> <level>` | Adjust a character's level |
| `send message <player> <text>` | Whisper a player as GM |
| `send items <player> <subject> <body> <itemid>:<count>` | Mail items to a player |
| `send money <player> <subject> <body> <copper>` | Mail gold to a player |

### Guild & groups
| Command | Effect |
|---|---|
| `guild create <player> <guildname>` | Create a guild led by the player |
| `guild delete <guildname>` | Delete a guild |

For the full AzerothCore command list see the [AzerothCore GM Commands wiki](https://www.azerothcore.org/wiki/gm-commands).

---

## How It Works

AzerothPanel sends an HTTP SOAP request in XML format to the worldserver. The worldserver executes the command with the security level of the SOAP account and returns the text output.

```
Browser  →  POST /api/v1/server/command  →  FastAPI backend
FastAPI  →  HTTP POST (XML SOAP)          →  worldserver :7878
worldserver  →  XML response              →  FastAPI
FastAPI  →  JSON { success, result }      →  Browser
```

The backend service is at `backend/app/services/azerothcore/soap_client.py`.

---

## Troubleshooting

| Error | Fix |
|---|---|
| "SOAP credentials not configured" | Fill in SOAP settings on the [[Settings]] page |
| "Cannot connect to worldserver SOAP endpoint" | Worldserver is not running, or `SOAP.Enabled = 0` in `worldserver.conf` |
| "SOAP error HTTP 401" | Wrong SOAP user/password |
| "SOAP error HTTP 403" | GM account security level is too low |
| Command executes but returns empty string | The command produces no output — this is normal for some commands (e.g. `server motd set`) |

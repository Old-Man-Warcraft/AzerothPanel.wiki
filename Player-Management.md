# Player Management

The **Player Management** page lets you view online players, browse accounts and characters, moderate players, and modify character statistics.

---

## Tabs

### Online Players

Displays all players currently connected to the world server, retrieved via SOAP. Shows character name, level, race, class, and current zone.

Actions available per player:
- **Kick** — immediately disconnects the player.
- **Announce** — sends a personal chat message.

### Accounts

Browse and search all registered accounts in the auth database. Supports:
- Search by username
- Paginated results (20 per page by default)
- View ban history
- **Ban account** (see below)
- **Unban account**

### Characters

Browse and search all characters across the characters database. Supports:
- Search by character name
- View character details (level, race, class, guild, last login)
- **Modify character** stats

---

## Banning Accounts

To ban an account, go to the Accounts tab, find the account, and click **Ban**. A dialog will prompt for:

| Field | Description |
|---|---|
| **Duration** | Ban duration in AzerothCore format: `30d`, `7d`, `permanent` |
| **Reason** | Reason logged in the ban record |

The ban is applied via SOAP (`ban account <name> <duration> <reason>`).

---

## Unbanning Accounts

Find the banned account in the Accounts list. A badge will indicate it is banned. Click **Unban** to remove the ban immediately.

---

## Kicking Players

Available on the Online Players tab. Kicking uses SOAP (`kick <name>`). The player is disconnected immediately; their character data is saved first.

---

## Modifying Characters

On the Characters tab, click a character row to open the modification panel. Available modifications:

| Stat | Description |
|---|---|
| **Level** | Change the character's level (1–80) |
| **Gold** | Add or set gold amount in copper |
| **Speed** | Set movement speed multiplier |
| **Phase** | Change the character's phase |

Modifications are applied via SOAP commands. **The character must be online** for most modifications to take effect.

---

## API Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v1/players/online` | List online players via SOAP |
| `GET` | `/api/v1/players/accounts` | List accounts (search, pagination) |
| `GET` | `/api/v1/players/characters` | List characters (search, pagination) |
| `GET` | `/api/v1/players/characters/{guid}` | Get a single character by GUID |
| `POST` | `/api/v1/players/ban` | Ban an account |
| `POST` | `/api/v1/players/unban/{account_id}` | Unban an account |
| `POST` | `/api/v1/players/kick/{player_name}` | Kick an online player |
| `POST` | `/api/v1/players/announce` | Send a message to all online players |
| `POST` | `/api/v1/players/modify` | Modify a character's stats |

### Example: Ban an account

```http
POST /api/v1/players/ban
Authorization: Bearer <token>
Content-Type: application/json

{
  "account_name": "badplayer",
  "duration": "30d",
  "reason": "Cheating"
}
```

See [[API-Reference]] for full details.

---

## Troubleshooting

**Online players list is empty even when players are online**
- SOAP must be running and credentials must be configured in Settings.
- Verify with a command like `server info` on the [[Server-Control]] page.

**Cannot modify characters**
- Most modifications require the character to be online.
- Check that SOAP is working.

# Security

This page covers hardening recommendations for production deployments.

---

## Hardening Checklist

- [ ] Set `SECRET_KEY` to a unique 32+ byte random value (`openssl rand -hex 32`).
- [ ] Change `PANEL_ADMIN_PASSWORD` from the default `admin`.
- [ ] Set `CORS_ALLOW_ALL=false` and list explicit origins in `CORS_ORIGINS` if the panel is reachable from untrusted machines.
- [ ] Place the panel behind a TLS-terminating reverse proxy (nginx, Caddy) if accessed over the internet.
- [ ] Restrict MySQL user permissions — the panel only needs read/write on `acore_auth` and `acore_characters`, and read on `acore_world`. It does **not** need `GRANT`, `CREATE`, or `DROP` privileges.
- [ ] Do **not** expose port `8000` (backend API) directly to the network; let nginx proxy it.
- [ ] Use a dedicated in-game GM account for SOAP with the minimum required level (3). Do not reuse your personal GM account.
- [ ] Put AzerothPanel on an internal network or VPN rather than the public internet if possible.

---

## Generating a Strong Secret Key

```bash
openssl rand -hex 32
```

Paste the output into `SECRET_KEY` in `backend/.env`.

---

## CORS Configuration

By default `CORS_ALLOW_ALL=true` — suitable for a LAN or development setup. For a production server exposed to the internet:

```dotenv
CORS_ALLOW_ALL=false
CORS_ORIGINS=["https://panel.example.com"]
```

---

## TLS with nginx

```nginx
server {
    listen 443 ssl http2;
    server_name panel.example.com;

    ssl_certificate     /etc/letsencrypt/live/panel.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/panel.example.com/privkey.pem;
    ssl_protocols       TLSv1.2 TLSv1.3;
    ssl_ciphers         HIGH:!aNULL:!MD5;

    # Redirect WebSocket upgrade
    location /ws/ {
        proxy_pass         http://127.0.0.1:80;
        proxy_http_version 1.1;
        proxy_set_header   Upgrade    $http_upgrade;
        proxy_set_header   Connection "upgrade";
        proxy_read_timeout 3600s;
    }

    location / {
        proxy_pass http://127.0.0.1:80;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

# Redirect HTTP → HTTPS
server {
    listen 80;
    server_name panel.example.com;
    return 301 https://$host$request_uri;
}
```

---

## MySQL Least-Privilege Setup

Create a dedicated MySQL user for the panel:

```sql
CREATE USER 'azerothpanel'@'127.0.0.1' IDENTIFIED BY 'strong_password';

-- Auth: read + write (bans, accounts)
GRANT SELECT, INSERT, UPDATE, DELETE ON acore_auth.* TO 'azerothpanel'@'127.0.0.1';

-- Characters: read + write (character viewing, modifications)
GRANT SELECT, INSERT, UPDATE, DELETE ON acore_characters.* TO 'azerothpanel'@'127.0.0.1';

-- World: read-only (database browser, creature lookups)
GRANT SELECT ON acore_world.* TO 'azerothpanel'@'127.0.0.1';

FLUSH PRIVILEGES;
```

---

## Database Query Safety

The Database Manager endpoint enforces a server-side read-only check. Queries containing `INSERT`, `UPDATE`, `DELETE`, `DROP`, or `TRUNCATE` are rejected with a 400 error before being executed.

---

## Panel Credential Storage

The admin password is stored as a **bcrypt hash** in the SQLite `panel.db` database. It is never stored in plain text.

JWT tokens are signed with HMAC-SHA256 using `SECRET_KEY`. Tokens are stateless — there is no server-side session store to compromise.

---

## See Also

- [[Configuration]] — full env-var reference
- [[Installation]] — reverse proxy setup

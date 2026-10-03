# Installation

**中文版：[安装与部署](安装与部署)**

## Option 1 — Docker (recommended)

The host only needs Docker. No Node, no Python, no MySQL:

```bash
curl -fsSLO https://raw.githubusercontent.com/yjscloud/ProxCenter/main/docker-compose.yml
docker compose up -d
```

The compose file starts the panel and a MySQL 8 container together. Sign in at
`http://<your-ip>:8080` as `admin` / `ProxCenter@2026`, then change that password.

### Changing the passwords

All three passwords live in `docker-compose.yml` — search for `★ 改这里`. The lines look like this:

```yaml
ADMIN_PASSWORD: ${ADMIN_PASSWORD:-ProxCenter@2026}
```

`:-` is compose's "use this default" marker: *"if `.env` or the environment provides
`ADMIN_PASSWORD`, use that; otherwise use what follows"*. The `-`, `$`, `{` and `}` are **syntax
only** — the password is the `ProxCenter@2026` part. Change only the segment between `:-` and the
closing `}`:

```yaml
ADMIN_PASSWORD: ${ADMIN_PASSWORD:-MyPassw0rd2026}
```

Three lines need it: `ADMIN_PASSWORD` (panel login), `DB_PASSWORD` (database) and
`MYSQL_ROOT_PASSWORD` (MySQL administrator). Then rerun `docker compose up -d`.

Alternatively, leave the compose file alone and put a `.env` beside it, writing the password itself
after the equals sign:

```
ADMIN_PASSWORD=MyPassw0rd2026
DB_PASSWORD=MyPassw0rd2026-db
MYSQL_ROOT_PASSWORD=MyPassw0rd2026-root
```

Environment variables and `.env` win over the defaults in `docker-compose.yml`.

> **Passwords only take effect on first initialisation.** `ADMIN_PASSWORD` is used only while the
> database has no administrator, and MySQL reads its password only when the data directory is
> empty. Changing them later means either `docker compose down -v` (**which wipes the data**) or an
> `ALTER USER` by hand — the commands are at the bottom of `docker-compose.yml`. To change the
> login password, use **Profile → Change password** inside the panel.
>
> **Leave `SECRET_KEY` alone.** It signs login JWTs and encrypts stored secrets; the container
> generates it on first start and keeps it in the `panel_data` volume. Changing it after you have
> data makes every stored PVE token and SMTP password undecryptable.

Upgrading: `docker compose pull && docker compose up -d`.

## Option 2 — bare metal (`deploy.sh`)

### Requirements

| Component | Version | Notes |
|---|---|---|
| Proxmox VE | 8.x / 9.x | one code path for both, no version branching |
| Python | 3.11 or newer | the backend |
| Node.js | 18 or newer | **only needed to build the frontend**; use `--skip-frontend` to reuse an existing `dist/` |
| MySQL | 8.x (MariaDB works too) | the panel only supports MySQL; create the database first, the panel creates the tables |

```sql
CREATE DATABASE proxcenter_panel CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### One command

```bash
git clone https://github.com/yjscloud/ProxCenter.git
cd ProxCenter
sudo ./deploy.sh
```

It asks nothing and runs straight through:

- installs missing system dependencies per distribution (only the missing ones);
- creates `.venv` and installs the backend dependencies;
- generates `backend/.env` with a random `SECRET_KEY`, database password and initial admin password;
- installs MariaDB if there is no local database, creates the database and user, and **verifies by
  connecting with the panel's own account**;
- builds the frontend into `dist/`;
- installs a systemd service, enables it at boot, calls `/api/health` and prints the panel URL plus
  the one-time initial admin password.

Defaults are port `8080`, database `proxcenter_panel`, user `proxcenter`. Pass your own values
instead — it still will not ask:

```bash
sudo ./deploy.sh --port 9000 --db-name proxcenter_panel \
                 --db-user proxcenter --db-password '<strong password>' \
                 --mysql-root-password '<MySQL root password>'
```

| Flag | Purpose |
|---|---|
| `--reconfigure` | Ask for each value (port, database, credentials, whether to install a database); defaults come from the existing `.env`, Enter keeps them |
| `--port PORT` | Change the listening port (written back to `.env`) |
| `--db-host` / `--db-port` / `--db-name` / `--db-user` / `--db-password` | Database credentials |
| `--mysql-root-password` | MySQL administrator password used to create the database and user (not needed for a passwordless local root) |
| `--skip-frontend` | Do not build the frontend, reuse the existing `dist/` |
| `--skip-deps` | Only check system dependencies, install nothing |
| `--no-systemd` | Prepare the environment and artifacts only, install no service (no root needed) |
| `--reset-db-password` | Align an existing database account's password with the value in `.env` (do not use it when the account is shared) |
| `--help` | All options and examples |

**It is idempotent.** Re-running never damages an existing configuration: when `.env` already
exists only the keys you passed on the command line are overwritten, and `SECRET_KEY` is never
touched — it is the encryption root for stored ciphertext, so replacing it makes every stored PVE
token and SMTP password undecryptable.

### Manual, for development

```bash
# backend
cd backend
python -m venv ../.venv && source ../.venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python -c "import secrets; print('SECRET_KEY=' + secrets.token_urlsafe(48))"
python -c "import secrets; print('ADMIN_PASSWORD=' + secrets.token_urlsafe(16))"
# put both into backend/.env — the backend refuses to start if they are too weak
python run.py                      # listens on 0.0.0.0:8080

# frontend (second terminal)
cd ..
npm install
npm run dev                        # http://localhost:5173, /api proxied to 8080
```

Generated API documentation is at <http://localhost:8080/api/docs>. To run the production shape in
the foreground — the backend serving `dist/` directly — use `./start-prod.sh` with a built `dist/`.

## systemd service

`deploy.sh` renders exactly this unit into `/etc/systemd/system/proxcenter.service`:

```ini
[Unit]
Description=ProxCenter - Proxmox VE 管理面板 (FastAPI :8080)
After=network-online.target
Wants=network-online.target
Before=nginx.service

[Service]
Type=simple
User=root
WorkingDirectory=/data/proxcenter/backend
Environment=PYTHONUNBUFFERED=1
ExecStart=/data/proxcenter/.venv/bin/python /data/proxcenter/backend/run.py
Restart=always
RestartSec=5
# graceful exit is slow; force it after 15s so restarts are not held up
TimeoutStopSec=15
KillSignal=SIGTERM
StandardOutput=append:/data/proxcenter/logs/panel.log
StandardError=append:/data/proxcenter/logs/panel.log

[Install]
WantedBy=multi-user.target
```

Adjust the paths to your installation directory. Then:

```bash
systemctl enable --now proxcenter
systemctl status proxcenter
journalctl -u proxcenter -f      # or: tail -f /data/proxcenter/logs/panel.log
```

## Nginx + HTTPS (required if it is reachable from the internet)

```nginx
server {
    listen 80;
    server_name panel.example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name panel.example.com;

    ssl_certificate     /etc/letsencrypt/live/panel.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/panel.example.com/privkey.pem;

    add_header Strict-Transport-Security "max-age=31536000" always;

    root /var/www/proxcenter/dist;
    index index.html;
    location / { try_files $uri $uri/ /index.html; }

    location /api/ {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        # these two lines are what make the VNC console work
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;

        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        # key: the backend uses this to know the outside is already https,
        # which together with FORCE_HTTPS stops a redirect loop
        proxy_set_header X-Forwarded-Proto $scheme;
        add_header Strict-Transport-Security "max-age=31536000" always;
        proxy_read_timeout 3600s;   # the console is a long-lived connection
        proxy_buffering off;
    }
}
```

Turn on forced HTTPS on the panel side too, otherwise reaching 8080 directly is still plaintext:

```bash
FORCE_HTTPS=true
FORWARDED_ALLOW_IPS=127.0.0.1   # do not widen this, or the public can forge X-Forwarded-Proto
```

## Upgrading

```bash
git pull && sudo ./deploy.sh                   # either side may have changed: rebuild + restart + self-check
git pull && sudo ./deploy.sh --skip-frontend   # backend only: reuse dist/, much faster
```

A frontend-only change can also be handled by building locally and copying `dist/` up, then
restarting the service.

## Passwords

- **To change one**: top-right user menu → **Profile** → change password. An administrator can also
  reset their own under **Settings → Users**.
- The **initial password** is printed once at the end of `deploy.sh`. Note it down and change it
  immediately.
- `ADMIN_PASSWORD` in `.env` is **only used to create the account when the database has none**. On a
  deployment that already has an administrator, changing it does nothing to the existing login.
- **Forgotten it?** With SMTP configured, the login page's "forgot password" flow sends a reset
  mail. Without a mail channel there is currently no command-line recovery path — open an
  [issue](https://github.com/yjscloud/ProxCenter/issues) and describe the situation.

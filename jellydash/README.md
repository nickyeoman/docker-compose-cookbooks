# Jellydash

## Overview

Jellydash is a self-hosted monitoring dashboard for Jellyfin, like Tautulli for Plex. It shows live sessions, play history, statistics, downloads and Jellyseerr requests, and it can send notifications.

## Project Details

- **Project Repository:** [themartz90/jellydash](https://github.com/themartz90/jellydash)
- **Container Image:** [ghcr.io/themartz90/jellydash](https://github.com/themartz90/jellydash/pkgs/container/jellydash)
- **Compose Example:** [docker-compose.yml](https://github.com/themartz90/jellydash/blob/main/docker-compose.yml)
- **Documentation:** [README](https://github.com/themartz90/jellydash#readme)
- **Reverse Proxy Port:** `80`

## Getting Started

1. Change `JELLYDASH_DB_PASSWORD`, `JELLYDASH_DB_ROOT_PASSWORD` and `AUTH_ADMIN_PASSWORD` (at least 8 characters).
2. Start the stack: `docker compose up -d`
3. Open http://localhost:8080 and log in with `AUTH_ADMIN_USER` / `AUTH_ADMIN_PASSWORD`.
4. Enter the Jellyfin URL and an admin API key on the setup screen (Jellyfin: **Dashboard → API Keys**).

## Environment Variable Notes

    JELLYDASH_URL – public URL (e.g. https://jellydash.example.com); used in notification links
    JELLYDASH_TRUSTED_PROXIES – IPs/CIDRs of the reverse proxy (e.g. the proxy network subnet)
    JELLYDASH_FORCE_HTTPS – true when served only over HTTPS
    AUTH_ENABLED – login gate; upstream defaults to false, this stack turns it on
    JELLYFIN_URL / JELLYFIN_API_TOKEN – optional; if set, the browser setup screen is skipped
    JELLYFIN_LINK_URL – browser-facing Jellyfin URL, no trailing /web
    JELLYSEER_URL / JELLYSEER_API_TOKEN – optional; the Requests page is hidden until set
    VAPID_* – Web Push keys; generate with `docker compose exec jellydash php bin/console.php push:vapid`
    NTFY_URL / NTFY_TOPIC / NTFY_TOKEN – ntfy base URL (no topic), topic and token

Upstream also supports Telegram, Pushover, Discord, Gotify and SABnzbd variables; add them to `environment` if needed (see the upstream compose file). Download clients are set up under Settings.

## Volume Notes

    /data/jellydash/db – MariaDB data (back this up)
    /data/jellydash/uploads – uploaded files
    /data/jellydash/cache, runtime-cache – artwork and history sample queue
    /data/jellydash/logs, sessions – logs and login sessions

## Network Notes

Requires proxy network. The database joins `internal` only.

`JELLYFIN_URL` must be reachable from inside the container. If Jellyfin is on the `proxy` network, use `http://jellyfin:8096`.

## Docker Run

Jellydash needs a database, so `compose.yaml` is the easier route. With an existing MariaDB reachable on the `proxy` network:

```bash
docker run -d \
  --name=jellydash \
  -e DB_HOST=YOUR_DB_HOST \
  -e DB_DRIVER=mysqli \
  -e DB_NAME=jellydash \
  -e DB_USER=jellydash \
  -e DB_PASS=ChangeThisPassword \
  -e APP_TIMEZONE=America/Vancouver \
  -p 8080:80 \
  -v /data/jellydash/uploads:/var/www/html/public/uploads \
  -v /data/jellydash/runtime-cache:/var/www/html/var/cache \
  --network proxy \
  --restart unless-stopped \
  ghcr.io/themartz90/jellydash:latest
```

## Additional Notes / Gotchas

- **Set the DB password before the first start.** MariaDB creates the user only on first init; changing it later means resetting `/data/jellydash/db`.
- **Env changes need a recreate**, not a restart: `docker compose up -d --force-recreate jellydash`.
- **Web Push needs HTTPS** (and iOS 16.4+ with the app added to the home screen).
- Upstream also offers a SQLite-only variant without MariaDB; this stack uses MariaDB.

## Dockhand Stack, Deploy from Git

- **Cookbooks Repository**
- **stackname:** jellydash
- **Compose file path:** jellydash/compose.yaml
- **Additional env file (optional):** jellydash/sample.env

Load `jellydash/sample.env` into the Environment variables in Dockhand, then create the Stack.

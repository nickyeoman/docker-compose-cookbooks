# Grocy

## Overview

Grocy is a self-hosted groceries and household manager: what's in stock,
due dates, shopping lists, recipes, meal plans, chores and batteries.

## Project Details

-   **Project Repository:** [github.com/grocy/grocy](https://github.com/grocy/grocy)
-   **Container Image:** [ghcr.io/bbx0/grocy](https://github.com/bbx0/container-grocy)
-   **Compose Example:** [Quick Start](https://github.com/bbx0/container-grocy#quick-start)
-   **Documentation:** [grocy.info](https://grocy.info/)
-   **Reverse Proxy Port:** `8080`

## Getting Started

1. Copy `sample.env` to `.env` and set `TZ` and `GROCY_CURRENCY`
2. Start the container: `docker compose up -d`
3. Open `http://<host>:9283` and sign in as `admin` with password `admin`
4. **Change that password right away** (user menu, top right)
5. In Nginx Proxy Manager, add a proxy host → `grocy:8080` and request an
   SSL certificate

## Environment Variable Notes

    TZ – timezone; decides when "today" starts for due dates and chores
    GROCY_CURRENCY – three-letter code (default CAD)
    GROCY_LOCALE – default language (default en)
    GROCY_PORT – host port (default 9283)

Any setting in Grocy's
[config-dist.php](https://github.com/grocy/grocy/blob/release/config-dist.php)
can be added to the compose file with `GROCY_` in front, such as
`GROCY_FEATURE_FLAG_BATTERIES=false` to hide a section.

## Volume Notes

    ${VOL_PATH}/grocy/data → /data – SQLite database, pictures, plugins and
      config.php. Back it up with the container stopped
    /usr/share/zoneinfo – the host's timezone data, read-only. On Debian it
      comes from the tzdata package

## Network Notes

Requires proxy network.

## Docker Run

```bash
docker run -d \
  --name=grocy \
  --restart=unless-stopped \
  --network=proxy \
  --read-only \
  --tmpfs /tmp \
  -e TZ=America/Vancouver \
  -e GROCY_CURRENCY=CAD \
  -p 9283:8080 \
  -v /data/grocy/data:/data \
  -v /usr/share/zoneinfo:/usr/share/zoneinfo:ro \
  ghcr.io/bbx0/grocy:latest \
  multirun "php-fpm -d date.timezone=America/Vancouver" "nginx -e stderr -c /etc/nginx/nginx.conf"
```

## Additional Notes / Gotchas

-   **Image choice:** Grocy has no official image any more, and LinuxServer
    stopped updating theirs in December 2026. This one is run by one
    volunteer, but it's built on the official PHP image and follows new
    Grocy releases.
-   **Updates:** the container upgrades the database when it starts and keeps
    a copy of the old one in `data/backups`. You can't go back to an older
    version.
-   **Barcode scanning with a phone camera** only works over HTTPS.

### Moving from the LinuxServer Image

1. Stop the old container and back up `/data/grocy/config`.
2. Copy the data to the new folder:
   ```bash
   cp -a /data/grocy/config/data /data/grocy/data
   ```
3. Start this stack. In Nginx Proxy Manager, change the port from `80` to
   `8080`.
4. Check your stock and pictures, then delete `/data/grocy/config`.

## Dockhand Stack, Deploy from Git

-   Cookbooks Repository
-   stackname: grocy
-   Compose file path: grocy/compose.yaml
-   Additional env file (optional): grocy/sample.env

Then "Load" grocy/sample.env into the Environment variables in dockhand.

Create the Stack

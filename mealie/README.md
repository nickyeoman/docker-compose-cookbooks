# Mealie

## Overview

Mealie is a self-hosted recipe manager and meal planner. Import recipes
from any website by URL, plan meals on a calendar, and build shopping
lists, shared across your household. This stack runs Mealie with its
built-in SQLite database.

## Project Details

-   **Project Repository:** [github.com/mealie-recipes/mealie](https://github.com/mealie-recipes/mealie)
-   **Container Image:** [ghcr.io](https://github.com/mealie-recipes/mealie/pkgs/container/mealie)
-   **Documentation:** [docs.mealie.io](https://docs.mealie.io/)
-   **Reverse Proxy Port:** `9000`

## Getting Started

1. Copy `sample.env` to `.env` and set `MEALIE_BASE_URL`
2. In Nginx Proxy Manager, add a proxy host → `mealie:9000` and request
   an SSL certificate
3. Start the container: `docker compose up -d`
4. Open `https://<your-domain>` and sign in with the default admin
   `changeme@example.com` / `MyPassword`; change the email and
   password immediately (or follow the first-run setup wizard if shown)
5. Invite household members from the admin panel

## Environment Variable Notes

    MEALIE_BASE_URL – public URL; used in share links and emails
    MEALIE_ALLOW_SIGNUP – show a public sign-up page (default false)
    MEALIE_PUID / MEALIE_PGID – owner of the data files (default 1000)
    MEALIE_MAX_WORKERS – web workers (default 1)
    MEALIE_SMTP_* – optional mail for invitations and password resets;
      MEALIE_SMTP_AUTH_STRATEGY is TLS, SSL or NONE
    MEALIE_OPENAI_API_KEY – optional; enables AI features
    MEALIE_PORT – host port for direct access (default 9000)
    TZ – timezone for meal plans (default America/Vancouver)

Recipe display options (public recipes, nutrition, comments...) are set
per household in the web UI, not by env vars. Full list:
[backend configuration](https://docs.mealie.io/documentation/getting-started/installation/backend-config/).

## Volume Notes

-   `${VOL_PATH:-/data}/mealie` → `/app/data` — SQLite database, recipe
    images, and backups. Back it up. Mealie can also make backups itself
    (Admin → Backups, stored in `backups/`), which are the easiest way to
    move to a new server.

## Network Notes

Requires proxy network.

## Docker Run

```bash
docker run -d \
  --name=mealie \
  --restart=unless-stopped \
  --network=proxy \
  -e BASE_URL=https://mealie.example.com \
  -e ALLOW_SIGNUP=false \
  -e TZ=America/Vancouver \
  -p 9000:9000 \
  -v /data/mealie:/app/data \
  ghcr.io/mealie-recipes/mealie:latest
```

## Additional Notes / Gotchas

-   Since v1, Mealie runs on port **9000** inside the container (old
    0.x images used 80).
-   SQLite is fine for a household. For many users, Mealie also supports
    Postgres (`DB_ENGINE=postgres` plus `POSTGRES_*` vars) — add a
    database service on the `internal` network if you need it.
-   Some recipe sites block scraping; paste the recipe or HTML instead,
    or use the OpenAI import.
-   Read the release notes before major upgrades; take a Mealie backup
    first.

## Dockhand Stack, Deploy from Git

-   Cookbooks Repository
-   stackname: mealie
-   Compose file path: mealie/compose.yaml
-   Additional env file (optional): mealie/sample.env

Then "Load" mealie/sample.env into the Environment variables in dockhand.

Create the Stack

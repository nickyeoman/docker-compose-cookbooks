# Wallabag

## Overview

Wallabag is a self-hosted read-it-later application: save web pages,
tag them, and read them later (including offline via the Android/iOS
apps after sync). This stack runs Wallabag with a MariaDB database.

## Project Details

-   **Project Repository:** [github.com/wallabag/wallabag](https://github.com/wallabag/wallabag)
-   **Container Image:** [Docker Hub](https://hub.docker.com/r/wallabag/wallabag)
-   **Compose Example:** [github.com/wallabag/docker](https://github.com/wallabag/docker)
-   **Documentation:** [doc.wallabag.org](https://doc.wallabag.org/)
-   **Reverse Proxy Port:** `80`

## Getting Started

1. Copy `sample.env` to `.env`; set `WALLABAG_DOMAIN`, `WALLABAG_SECRET`
   and the database passwords
2. In Nginx Proxy Manager, add a proxy host → `wallabag:80` and request
   an SSL certificate
3. Start the containers: `docker compose up -d` (first start creates the
   database and runs the install; watch `docker compose logs -f wallabag`
   until it finishes)
4. Open `https://<your-domain>` and sign in with the default
   `wallabag` / `wallabag` account — change its password immediately
   (Config → User information / Password)
5. For the browser extension or mobile apps, create an API client under
   **API clients management** and enter its client ID and secret in the app

## Environment Variable Notes

    WALLABAG_DOMAIN – public base URL; must match exactly how users
      reach the site, or logins, images and app sync break
    WALLABAG_SERVER_NAME – display name of the instance
    WALLABAG_SECRET – Symfony secret for sessions/CSRF; set a random
      value (openssl rand -hex 32)
    WALLABAG_REGISTRATION – allow public sign-up (default false)
    WALLABAG_CONFIRMATION – require email confirmation for sign-ups
      (needs working mail)
    WALLABAG_DB_NAME / WALLABAG_DB_USER / WALLABAG_DB_PASSWORD –
      database name and credentials; created on first start
    WALLABAG_MYSQL_ROOT_PASSWORD – MariaDB root password; the wallabag
      container uses it to create the database and user on first start
    WALLABAG_MAILER_DSN / WALLABAG_FROM_EMAIL – SMTP for password
      resets; null://null (default) disables mail
    WALLABAG_PORT – host port for direct access (default 8082)

See the [parameter documentation](https://doc.wallabag.org/en/admin/parameters.html)
for the full list of `SYMFONY__ENV__` settings.

## Volume Notes

-   `${VOL_PATH:-/data}/wallabag/images` → `/var/www/wallabag/web/assets/images`
    — images downloaded from saved articles
-   `${VOL_PATH:-/data}/wallabag/db` → `/var/lib/mysql` — MariaDB data
    (articles, tags, users). Back up with
    `docker exec wallabag-wallabag-db-1 mariadb-dump -uroot -p<root-password> wallabag > wallabag.sql`

## Network Notes

Requires proxy network. The database is only attached to the stack's
`internal` network.

## Docker Run

Not recommended — Wallabag needs its MariaDB companion. Use the
compose file.

## Additional Notes / Gotchas

-   The default login after install is `wallabag` / `wallabag` — change it.
-   `SYMFONY__ENV__` variables are written into Wallabag's config on
    startup; after changing one, recreate the container
    (`docker compose up -d --force-recreate`).
-   **After pulling a new image, run the database migrations.** They don't
    run on their own. It is safe to run when there is nothing to do:
    `docker compose exec --user nobody wallabag php bin/console doctrine:migrations:migrate --env=prod --no-interaction`
-   Changing `WALLABAG_DOMAIN` later breaks existing app/API logins —
    re-enter the server URL in the apps.
-   Database credentials are only applied on first start; changing them
    afterwards needs a manual change in MariaDB.
-   Some sites block fetching or need a login; for those use the browser
    extension, which sends the page content directly.
-   [Geek Cookbook recipe](https://geek-cookbook.funkypenguin.co.nz/recipes/wallabag/)

## Dockhand Stack, Deploy from Git

-   Cookbooks Repository
-   stackname: wallabag
-   Compose file path: wallabag/compose.yaml
-   Additional env file (optional): wallabag/sample.env

Then "Load" wallabag/sample.env into the Environment variables in dockhand.

Create the Stack

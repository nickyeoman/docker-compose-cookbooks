# Monica Personal CRM

## Overview

Monica is an open-source personal relationship manager. It keeps track of contacts,
conversations, reminders, birthdays and notes about the people in your life.
This stack runs Monica 4 (the official `monica` image), a cron container for
reminders, and MariaDB.

## Project Details

-   **Project Repository:** [github.com/monicahq/monica](https://github.com/monicahq/monica)
-   **Container Image:** [Docker Hub](https://hub.docker.com/_/monica)
-   **Documentation:** [Docker install docs](https://github.com/monicahq/docker)
-   **Reverse Proxy Port:** `80`

## Getting Started

1. Copy `sample.env` to `.env`. Set `MONICA_APP_URL`, the database
   passwords, and `MONICA_APP_KEY` to exactly 32 characters
   (`openssl rand -hex 16`). The placeholder is too short — Monica
   won't start until you replace it
2. In Nginx Proxy Manager, add a proxy host → `monica:80` and request an
   SSL certificate
3. Start the stack: `docker compose up -d` (first start runs the
   database migrations; watch `docker compose logs -f monica`)
4. Open `https://<your-domain>` and register — the first account is the
   admin. With `MONICA_DISABLE_SIGNUP=true` nobody else can sign up;
   invite others from Settings → Users

## Environment Variable Notes

    MONICA_APP_URL – public URL; must match the proxy host or links,
      assets and login redirects break
    MONICA_APP_KEY – 32-character encryption key. Set once; changing it
      makes encrypted data unreadable and logs everyone out
    MONICA_DISABLE_SIGNUP – block public registration after the first
      account (default true)
    MONICA_DB_PASSWORD / MONICA_MYSQL_ROOT_PASSWORD – database
      credentials; only applied when the database is first created
    MONICA_MAIL_* – SMTP for reminders and invitations. Default `log`
      writes mail to storage/logs instead of sending
    MONICA_IMAGE / MONICA_DB_IMAGE – images (default monica:latest,
      mariadb:11)
    MONICA_PORT – host port for direct access (default 8081)

APP_ENV and APP_TRUSTED_PROXIES are fixed in the compose file. All Monica
settings are shared by the app and cron containers via a YAML anchor.

## Volume Notes

    ${VOL_PATH}/monica/storage – uploaded photos, documents, avatars,
      exports and logs
    ${VOL_PATH}/monica/db – MariaDB data. Back up with
      docker exec monica-monica-db-1 mariadb-dump -uroot -p<root-password> monica > monica.sql

## Network Notes

Requires proxy network. MariaDB and the cron container only join the
`internal` network.

## Docker Run

Not practical — Monica needs MariaDB and a separate cron container.
Use the compose file.

## Additional Notes / Gotchas

-   The `monica-cron` container runs Laravel's scheduler. Without it,
    reminder emails and birthday notifications never go out.
-   `APP_TRUSTED_PROXIES=*` is required behind NPM, otherwise Monica
    generates `http://` links and forms fail on the https site.
-   This is Monica 4 (stable). Monica 5 ("Chandler") is a separate
    rewrite not published as the official image; don't mix them.
-   Updates run database migrations automatically on start; back up
    the database before pulling a new image.

## Dockhand Stack, Deploy from Git

-   Cookbooks Repository
-   stackname: monica
-   Compose file path: monica/compose.yaml
-   Additional env file (optional): monica/sample.env

Then "Load" monica/sample.env into the Environment variables in dockhand.

Create the Stack

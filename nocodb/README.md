# NocoDB

## Overview

NocoDB is an open-source Airtable alternative: spreadsheet-style tables
with grid, kanban, gallery, form and calendar views, linked records,
automations and a REST API. This stack runs NocoDB with Postgres (its
metadata and data) and Redis (cache).

## Project Details

-   **Project Repository:** [github.com/nocodb/nocodb](https://github.com/nocodb/nocodb)
-   **Container Image:** [Docker Hub](https://hub.docker.com/r/nocodb/nocodb)
-   **Compose Example:** [quickstart](https://github.com/nocodb/nocodb/tree/develop/docker-compose/examples/quickstart-demo)
-   **Documentation:** [nocodb.com/docs](https://nocodb.com/docs/self-hosting/environment-variables)
-   **Reverse Proxy Port:** `8080`

## Getting Started

1. Copy `sample.env` to `.env`; set `NOCODB_SITE_URL`,
   `NOCODB_JWT_SECRET` (`openssl rand -hex 32`) and `NOCODB_DB_PASSWORD`
   (letters and digits only)
2. In Nginx Proxy Manager, add a proxy host → `nocodb:8080`, enable
   **Websockets Support**, and request an SSL certificate
3. Start the stack: `docker compose up -d`
4. Open `https://<your-domain>` and sign up straight away — the first
   account becomes super admin. Invite everyone else from Team & Settings

## Environment Variable Notes

    NOCODB_SITE_URL – public URL; used in invitation and reset emails
    NOCODB_JWT_SECRET – signs login tokens; set it, or NocoDB generates
      a new one and logs everyone out on each recreate
    NOCODB_DB_PASSWORD – Postgres password, embedded in the NC_DB URL,
      so avoid characters like @ / ? & (first start only)
    NOCODB_INVITE_ONLY – only invited users can sign up (default true)
    NOCODB_DISABLE_TELEMETRY – default true
    NOCODB_SMTP_* – optional mail for invites and password resets
    NOCODB_PORT – host port for direct access (default 8092)

The admin account is created in the browser on first visit rather than
with `NC_ADMIN_EMAIL`/`NC_ADMIN_PASSWORD`, which need a strong password
and fail startup otherwise. Full list:
[environment variables](https://nocodb.com/docs/self-hosting/environment-variables).

## Volume Notes

    ${VOL_PATH}/nocodb/db – Postgres: all bases, tables and users. Back up with:
      docker exec nocodb-nocodb-db-1 pg_dump -U nocodb nocodb > nocodb.sql
    ${VOL_PATH}/nocodb/data → /usr/app/data – uploaded attachments
    ${VOL_PATH}/nocodb/redis – cache

## Network Notes

Requires proxy network. Postgres and Redis only join `internal`.

## Docker Run

Not practical — this stack uses Postgres and Redis. (NocoDB can run alone
on SQLite with `-v /data/nocodb/data:/usr/app/data`, but that isn't
recommended for real use.)

## Additional Notes / Gotchas

-   Sign up right after the first start: until the first account exists,
    anyone who reaches the page can become super admin.
-   NocoDB can also connect to external databases as data sources; those
    containers must share a network with `nocodb`.
-   Upstream's quickstart adds a separate worker container
    (`NC_WORKER_CONTAINER=true`) for heavy jobs; not needed for small
    installs.
-   Pin `NOCODB_IMAGE` to a version for controlled upgrades; upgrades run
    migrations on start.

## Dockhand Stack, Deploy from Git

-   Cookbooks Repository
-   stackname: nocodb
-   Compose file path: nocodb/compose.yaml
-   Additional env file (optional): nocodb/sample.env

Then "Load" nocodb/sample.env into the Environment variables in dockhand.

Create the Stack

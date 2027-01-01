# Paperless

## Overview

Paperless-ngx turns scans, PDFs, Office files and email into a searchable
document archive. This stack runs it with MariaDB, Redis, and Tika and
Gotenberg for Office files and email.

## Project Details

-   **Project Repository:** [github.com/paperless-ngx/paperless-ngx](https://github.com/paperless-ngx/paperless-ngx)
-   **Container Image:** [ghcr.io/paperless-ngx/paperless-ngx](https://github.com/paperless-ngx/paperless-ngx/pkgs/container/paperless-ngx)
-   **Compose Example:** [docker-compose.mariadb-tika.yml](https://github.com/paperless-ngx/paperless-ngx/blob/main/docker/compose/docker-compose.mariadb-tika.yml)
-   **Documentation:** [docs.paperless-ngx.com](https://docs.paperless-ngx.com/)
-   **Reverse Proxy Port:** `8000`

## Getting Started

1. Copy `sample.env` to `.env`. Set `PAPERLESS_URL`, both database passwords
   and `PAPERLESS_SECRET_KEY` (`openssl rand -hex 32`)
2. Start the stack: `docker compose up -d`. The first start can take several
   minutes; watch the logs
3. In Nginx Proxy Manager, add a proxy host → `paperless-webserver:8000`, turn
   on **Websockets Support** and request an SSL certificate
4. Open your address and create the first user, who becomes the admin. Do this
   right away, because anyone who gets there first can

## Environment Variable Notes

    PAPERLESS_URL – public address, no trailing slash
    PAPERLESS_SECRET_KEY – signs logins; Paperless won't start without one.
      Changing it signs everyone out
    PAPERLESS_MARIADB_* – database name, user and passwords (first start only)
    PAPERLESS_OCR_LANGUAGE – language of your documents (default eng), such as
      eng+fra for two
    PAPERLESS_CONSUMER_DELETE_DUPLICATES – 1 rejects files that are already in
      Paperless; 0 (default) keeps them and marks them as duplicates
    PAPERLESS_PORT – host port (default 8000)
    TZ – timezone

All options are in the
[configuration docs](https://docs.paperless-ngx.com/configuration/).

## Volume Notes

    ${VOL_PATH}/paperless/media – your documents
    ${VOL_PATH}/paperless/data – search index and settings
    ${VOL_PATH}/paperless/db – MariaDB database
    ${VOL_PATH}/paperless/consume – drop files here to import them; they are
      removed once imported
    ${VOL_PATH}/paperless/export – backups made by the exporter
    ${VOL_PATH}/paperless/redis – task queue

The simplest full backup is the exporter. Copy the `export` folder somewhere
safe afterwards:

```bash
docker compose exec paperless-webserver document_exporter ../export
```

## Network Notes

Requires proxy network. Only Paperless itself joins `proxy`. The database,
Redis, Tika and Gotenberg stay on `internal`.

## Docker Run

Not practical: Paperless needs the database, Redis, Tika and Gotenberg. Use
Compose.

## Additional Notes / Gotchas

-   **Upgrading from version 2:** go to 2.20.15 first, back up, then move to
    version 3. Read the
    [migration guide](https://docs.paperless-ngx.com/migration-v3/) if you
    changed OCR, consumer or database settings. The search index is rebuilt on
    the first start.
-   **Archiving email:** add the account under **Mail**, then a mail rule. See
    the `stalwart` stack for a mail server to go with it.
-   **MariaDB** upgrades its own files when the image moves to a new version.
    Run the exporter before big updates.

## Dockhand Stack, Deploy from Git

-   Cookbooks Repository
-   stackname: paperless
-   Compose file path: paperless/compose.yaml
-   Additional env file (optional): paperless/sample.env

Then "Load" paperless/sample.env into the Environment variables in dockhand.

Create the Stack

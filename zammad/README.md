# Zammad

## Overview

Zammad is a helpdesk and ticketing system: email, web form, chat,
phone and social channels in one shared inbox, with SLAs, macros,
a knowledge base and reporting. This stack follows the official
[zammad-docker-compose](https://github.com/zammad/zammad-docker-compose)
layout: Zammad's app, websocket, scheduler and nginx containers, plus
Postgres, Elasticsearch, Redis and Memcached.

## Project Details

-   **Project Repository:** [github.com/zammad/zammad](https://github.com/zammad/zammad)
-   **Container Image:** [ghcr.io/zammad/zammad](https://github.com/zammad/zammad/pkgs/container/zammad)
-   **Compose Example:** [zammad-docker-compose](https://github.com/zammad/zammad-docker-compose)
-   **Documentation:** [docs.zammad.org](https://docs.zammad.org/en/latest/install/docker-compose.html)
-   **Reverse Proxy Port:** `8080` (on `zammad-nginx`)

## Getting Started

Zammad is heavy: plan for **at least 4 GB RAM** (Elasticsearch alone
takes 1–2 GB) and 2+ CPU cores.

1. Prepare the host (once):
   ```bash
   # Elasticsearch won't start without this
   echo 'vm.max_map_count=262144' | sudo tee /etc/sysctl.d/99-elasticsearch.conf
   sudo sysctl --system
   # Elasticsearch runs as uid 1000
   sudo mkdir -p /data/zammad/elasticsearch
   sudo chown -R 1000:1000 /data/zammad/elasticsearch
   ```
2. Copy `sample.env` to `.env` and set `ZAMMAD_DB_PASSWORD`
3. In Nginx Proxy Manager, add a proxy host → `zammad-nginx:8080`, enable
   **Websockets Support**, and request an SSL certificate
4. Start the stack: `docker compose up -d`. `zammad-init` creates the
   database and search index, then exits — this takes several minutes on
   first start (`docker compose logs -f zammad-init`)
5. Open `https://<your-domain>` and run the setup wizard: admin account,
   organization name, system URL (use your https domain), and email channel

## Environment Variable Notes

    ZAMMAD_DB_PASSWORD – Postgres password; only applied when the
      database is first created
    ZAMMAD_ELASTICSEARCH_ENABLED – search index (default true). Without
      it, search and reporting are very limited
    ZAMMAD_ELASTICSEARCH_JAVA_OPTS – Elasticsearch heap (default 1 GB);
      keep -Xms and -Xmx equal
    ZAMMAD_SERVER_SCHEME – scheme Zammad assumes for links (default
      https, for use behind NPM); http only for direct LAN access
    ZAMMAD_TRUSTED_PROXIES – proxies trusted for real client IPs, in
      Ruby array syntax; add your NPM network's subnet if logs show the
      proxy's IP instead of users'
    ZAMMAD_BACKUP_TIME / ZAMMAD_BACKUP_HOLD_DAYS – nightly backup time
      and retention (default 03:00, 10 days)
    ZAMMAD_*_IMAGE – Zammad and backing-service images
    ZAMMAD_PORT – host port for direct access (default 8080)

Hostnames, ports and the database name/user are fixed in the compose
file and shared by all Zammad containers through the `x-zammad-env`
YAML anchor.

## Volume Notes

    ${VOL_PATH}/zammad/storage – attachments and uploaded files
    ${VOL_PATH}/zammad/postgresql – Postgres data (all tickets, users,
      settings)
    ${VOL_PATH}/zammad/elasticsearch – search index; owned by uid 1000.
      Can be rebuilt from the database
    ${VOL_PATH}/zammad/redis – sessions and job queue
    ${VOL_PATH}/zammad/backup – nightly backups from zammad-backup
      (database dump + files). Copy these off the host

## Network Notes

Requires proxy network. Only `zammad-nginx` joins `proxy`; everything
else stays on the `internal` network. Live ticket updates use WebSockets
through `zammad-nginx`, so Websockets Support must be on in NPM.

## Docker Run

Not practical — Zammad runs as ten cooperating containers. Use the
compose file.

## Additional Notes / Gotchas

-   `zammad-init` is a one-shot container: it runs migrations on every
    start and then exits. "Exited (0)" is normal. It intentionally uses
    `restart: on-failure` instead of the stack's restart policy.
-   Elasticsearch exiting with "max virtual memory areas
    vm.max_map_count is too low" means step 1 of Getting Started was
    skipped.
-   Pin `ZAMMAD_IMAGE` to a version (e.g. `ghcr.io/zammad/zammad:6.5.0`)
    for controlled upgrades, and read the release notes first; upgrades
    run database migrations automatically via `zammad-init`.
-   Postgres and Elasticsearch major-version upgrades are not just a tag
    change; follow Zammad's upgrade docs.
-   Restore from backup:
    [docs](https://docs.zammad.org/en/latest/appendix/backup-and-restore/index.html).

## Dockhand Stack, Deploy from Git

-   Cookbooks Repository
-   stackname: zammad
-   Compose file path: zammad/compose.yaml
-   Additional env file (optional): zammad/sample.env

Then "Load" zammad/sample.env into the Environment variables in dockhand.

Create the Stack

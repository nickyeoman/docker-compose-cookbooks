# Activepieces

## Overview

Activepieces is an open-source automation platform (a Zapier/Make
alternative): build flows from triggers and actions across hundreds of
apps ("pieces"), with branching, loops, code steps, webhooks and AI
steps. This stack follows the upstream layout: an app container, worker
container(s) that run the flows, Postgres (with pgvector) and Redis.

## Project Details

-   **Project Repository:** [github.com/activepieces/activepieces](https://github.com/activepieces/activepieces)
-   **Container Image:** [ghcr.io](https://github.com/activepieces/activepieces/pkgs/container/activepieces)
-   **Compose Example:** [docker-compose.yml](https://github.com/activepieces/activepieces/blob/main/docker-compose.yml)
-   **Documentation:** [activepieces.com/docs](https://www.activepieces.com/docs)
-   **Reverse Proxy Port:** `80`

## Getting Started

1. Copy `sample.env` to `.env`. Set `ACTIVEPIECES_FRONTEND_URL` and
   generate the secrets:
   ```bash
   openssl rand -hex 16   # ACTIVEPIECES_ENCRYPTION_KEY (must be 32 chars)
   openssl rand -hex 32   # ACTIVEPIECES_JWT_SECRET
   ```
   The `ChangeThisPassword` placeholder is not a valid encryption key, so
   Activepieces won't start until you replace it
2. In Nginx Proxy Manager, add a proxy host → `activepieces:80`, enable
   **Websockets Support** (the flow builder uses them), and request an
   SSL certificate
3. Start the stack: `docker compose up -d` (first start runs migrations)
4. Open `https://<your-domain>` and sign up. The first account becomes
   the platform admin

## Environment Variable Notes

    ACTIVEPIECES_FRONTEND_URL – public https URL; webhooks and OAuth
      callbacks are built from it, so external services must reach it
    ACTIVEPIECES_ENCRYPTION_KEY – 32 hex chars; encrypts stored
      connections (API keys, OAuth tokens). Never change after first start
    ACTIVEPIECES_JWT_SECRET – signs login tokens; changing it logs
      everyone out
    ACTIVEPIECES_DB_PASSWORD – Postgres password (first start only)
    ACTIVEPIECES_WORKERS – number of worker containers (default 1)
    ACTIVEPIECES_EXECUTION_MODE – how code steps run; UNSANDBOXED
      (default) runs them directly in the worker. Sandbox modes need
      extra privileges — see the docs
    ACTIVEPIECES_WEBHOOK_TIMEOUT / _FLOW_TIMEOUT – seconds (30 / 600)
    ACTIVEPIECES_POLL_INTERVAL – minutes between polling triggers (5)
    ACTIVEPIECES_TELEMETRY – initial telemetry setting (false here)
    ACTIVEPIECES_PORT – host port for direct access (default 8080)

Hostnames and the database name/user are fixed in the compose file and
shared by app and worker via the `x-activepieces-env` anchor. Full list:
[environment variables](https://www.activepieces.com/docs/install/configuration/environment-variables).

## Volume Notes

    ${VOL_PATH}/activepieces/postgres – flows, runs, connections. Back
      up with: docker exec activepieces-activepieces-postgres-1 pg_dump -U postgres activepieces > activepieces.sql
    ${VOL_PATH}/activepieces/redis – job queue
    ${VOL_PATH}/activepieces/cache – downloaded pieces and build cache;
      shared by app and workers, safe to delete

## Network Notes

Requires proxy network. Workers, Postgres and Redis only join `internal`.
Webhook triggers need the public URL reachable from the internet, so
don't put the whole host behind an Access List or `tinyauth`; protect
the app with its own login instead.

## Docker Run

Not practical — Activepieces needs app, worker, Postgres and Redis
containers. Use the compose file.

## Additional Notes / Gotchas

-   With `UNSANDBOXED`, code steps run with the worker's full access;
    only let trusted users build flows.
-   Pin `ACTIVEPIECES_IMAGE` and read the release notes before upgrading;
    releases are frequent and run migrations on start.
-   Flows run in the worker container(s), not the app; if no worker is
    running, flows queue up and never execute.
-   Webhook calls are cut off at `ACTIVEPIECES_WEBHOOK_TIMEOUT`; behind
    Cloudflare the hard limit is 30 seconds.

## Dockhand Stack, Deploy from Git

-   Cookbooks Repository
-   stackname: activepieces
-   Compose file path: activepieces/compose.yaml
-   Additional env file (optional): activepieces/sample.env

Then "Load" activepieces/sample.env into the Environment variables in dockhand.

Create the Stack

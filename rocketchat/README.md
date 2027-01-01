# Rocket.Chat

## Overview

Rocket.Chat is a self-hosted team chat platform: channels, direct
messages, threads, video calls, file sharing, integrations and mobile
apps. This stack follows the official
[rocketchat-compose](https://github.com/RocketChat/rocketchat-compose)
layout: Rocket.Chat, MongoDB as a single-node replica set, and NATS.
The monitoring (Prometheus/Grafana) and Traefik parts are left out;
Nginx Proxy Manager handles TLS.

## Project Details

-   **Project Repository:** [github.com/RocketChat/Rocket.Chat](https://github.com/RocketChat/Rocket.Chat)
-   **Container Image:** `registry.rocket.chat/rocketchat/rocket.chat`
-   **Compose Example:** [rocketchat-compose](https://github.com/RocketChat/rocketchat-compose)
-   **Documentation:** [docs.rocket.chat](https://docs.rocket.chat/docs/deploy-with-docker-docker-compose)
-   **Reverse Proxy Port:** `3000`

## Getting Started

1. Create the MongoDB folder owned by uid 1001 (the MongoDB user):
   ```bash
   sudo mkdir -p /data/rocketchat/mongodb
   sudo chown -R 1001:1001 /data/rocketchat/mongodb
   ```
2. Copy `sample.env` to `.env`; set `ROCKETCHAT_ROOT_URL`
3. In Nginx Proxy Manager, add a proxy host → `rocketchat:3000`, enable
   **Websockets Support** (required), request an SSL certificate, and
   add `client_max_body_size 100M;` in the Advanced tab for file uploads
4. Start the stack: `docker compose up -d`. `rocketchat-mongodb-init`
   sets up the replica set and exits; Rocket.Chat may restart a few times
   until MongoDB is ready (`docker compose logs -f rocketchat`)
5. Open `https://<your-domain>` and complete the setup wizard (admin
   user, organisation, workspace registration)

## Environment Variable Notes

    ROCKETCHAT_ROOT_URL – public https URL; must match the proxy host
    ROCKETCHAT_IMAGE – pin an exact release (default 9.1.3)
    ROCKETCHAT_MONGODB_IMAGE – default 8.0, the version Rocket.Chat
      releases are built for, supported until 2029
    ROCKETCHAT_REG_TOKEN – optional cloud registration token
    ROCKETCHAT_PORT – host port for direct access (default 8093)

MongoDB and NATS URLs are fixed in the compose file. Almost all other
settings are managed in Administration → Workspace → Settings.

## Volume Notes

    ${VOL_PATH}/rocketchat/mongodb – all data: messages, users, settings
      and, by default, uploaded files (stored in MongoDB GridFS). Owned by
      uid 1001. Back up with:
      docker exec rocketchat-rocketchat-mongodb-1 mongodump --archive > rocketchat.archive

To keep uploads on disk instead, set Administration → File Upload →
Storage Type to FileSystem and mount a folder into the `rocketchat`
container.

## Network Notes

Requires proxy network. MongoDB and NATS only join `internal`. Chat runs
over WebSockets, so Websockets Support in NPM is mandatory.

## Docker Run

Not practical — Rocket.Chat needs MongoDB (as a replica set) and NATS.
Use the compose file.

## Additional Notes / Gotchas

-   `rocketchat-mongodb-init` exiting with code 0 is normal; it is safe on
    every start (it skips if the replica set exists). It intentionally
    uses `restart: on-failure`.
-   **Don't run anything older than 9.1.3** (or the patched 8.5.8, 8.6.7,
    8.7.5, 8.8.5, 8.9.4, 9.0.3). A
    [critical flaw](https://github.com/RocketChat/Rocket.Chat/security/advisories/GHSA-c4hh-x6mf-88r9)
    lets anyone take over accounts without logging in, and it is being
    exploited. If an older version was reachable from the internet,
    upgrading isn't enough: review admin accounts, then reset admin
    passwords and 2FA and revoke their sessions and access tokens.
-   **Started on MongoDB 8.2?** This stack used to default to it, but it
    no longer gets updates. Its data can't be opened by 8.0, so set
    `ROCKETCHAT_MONGODB_IMAGE` to `8.3-ubi8` instead. Back up first.
-   **MongoDB won't start / permission denied** — the data folder isn't
    owned by uid 1001.
-   Plans: workspaces on the Starter plan are limited to 50 users (per
    Rocket.Chat's pricing page at the time of writing); check it for
    current limits and what the Community edition includes.
-   The old Hubot bot container was dropped; Rocket.Chat now uses Apps
    and integrations from the Marketplace instead.

## Dockhand Stack, Deploy from Git

-   Cookbooks Repository
-   stackname: rocketchat
-   Compose file path: rocketchat/compose.yaml
-   Additional env file (optional): rocketchat/sample.env

Then "Load" rocketchat/sample.env into the Environment variables in dockhand.

Create the Stack

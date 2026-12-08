# Directus

## Overview

Directus turns a SQL database into a headless CMS: an admin app
("Studio") for editing content plus instant REST and GraphQL APIs, with
roles, permissions, file storage, flows and webhooks. This stack runs
Directus with MariaDB and Redis (cache).

## Project Details

-   **Project Repository:** [github.com/directus/directus](https://github.com/directus/directus)
-   **Container Image:** [Docker Hub](https://hub.docker.com/r/directus/directus)
-   **Documentation:** [directus.com/docs](https://directus.com/docs/self-hosting/deploying)
-   **Reverse Proxy Port:** `8055`

## Getting Started

1. Create the upload and extension folders, owned by the container's
   `node` user (uid 1000):
   ```bash
   sudo mkdir -p /data/directus/{uploads,extensions}
   sudo chown -R 1000:1000 /data/directus/uploads /data/directus/extensions
   ```
2. Copy `sample.env` to `.env`; set `DIRECTUS_PUBLIC_URL`,
   `DIRECTUS_SECRET` (`openssl rand -hex 32`), the admin email/password
   and database passwords
3. In Nginx Proxy Manager, add a proxy host → `directus:8055` and request
   an SSL certificate (enable **Websockets Support** if you turn on
   `DIRECTUS_WEBSOCKETS_ENABLED`)
4. Start the stack: `docker compose up -d` (first start creates the
   schema and admin user)
5. Open `https://<your-domain>` and sign in with the admin email and
   password

## Environment Variable Notes

    DIRECTUS_PUBLIC_URL – public https URL; required for SSO, password-
      reset links and licence activation
    DIRECTUS_SECRET – signs access tokens; changing it logs everyone out
    DIRECTUS_ADMIN_EMAIL / _PASSWORD – first admin, created only when
      the database is empty; change the password in the Studio after
    DIRECTUS_DB_PASSWORD / _ROOT_PASSWORD – MariaDB credentials, only
      applied when the database is first created
    DIRECTUS_WEBSOCKETS_ENABLED – realtime subscriptions (default false)
    DIRECTUS_EMAIL_TRANSPORT / DIRECTUS_SMTP_* – email for password
      resets and invites; set transport to smtp to actually send
    DIRECTUS_PORT – host port for direct access (default 8055)

Full reference: [configuration](https://directus.com/docs/configuration/general).

## Volume Notes

    ${VOL_PATH}/directus/uploads – uploaded files (uid 1000)
    ${VOL_PATH}/directus/extensions – custom extensions (uid 1000)
    ${VOL_PATH}/directus/db – MariaDB data: all content, users,
      permissions. Back up with:
      docker exec directus-directus-db-1 mariadb-dump -uroot -p<root-password> directus > directus.sql

Directus can also export/import its schema with
`npx directus schema snapshot` inside the container.

## Network Notes

Requires proxy network. MariaDB and Redis only join `internal`.

## Docker Run

Not practical — Directus needs MariaDB and Redis. Use the compose file.

## Additional Notes / Gotchas

-   **Upload errors (EACCES)** — the uploads folder isn't owned by uid
    1000; see Getting Started step 1.
-   **Reset a password** — from the host:
    `docker compose exec directus npx directus users passwd --email admin@example.com --password 'NewPassword'`
-   **Licence:** Directus uses the Monospace Sustainable Core License —
    free for individuals and organisations under $5M annual revenue and
    fewer than 50 employees; larger organisations need a paid licence.
-   Directus officially recommends Postgres; MariaDB (`DB_CLIENT=mysql`)
    is supported. Switching later means migrating data, so choose first.
-   Major versions can include breaking changes; pin the tag and read the
    release notes before upgrading.

## Dockhand Stack, Deploy from Git

-   Cookbooks Repository
-   stackname: directus
-   Compose file path: directus/compose.yaml
-   Additional env file (optional): directus/sample.env

Then "Load" directus/sample.env into the Environment variables in dockhand.

Create the Stack

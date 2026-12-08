# Outline

## Overview

Outline is a fast, collaborative team knowledge base: nested documents,
real-time editing, Markdown shortcuts, search, and sharing. This stack
runs Outline with Postgres, Redis, and local file storage for
attachments.

## Project Details

-   **Project Repository:** [github.com/outline/outline](https://github.com/outline/outline)
-   **Container Image:** [outlinewiki/outline](https://hub.docker.com/r/outlinewiki/outline)
-   **Documentation:** [Hosting docs](https://docs.getoutline.com/s/hosting)
-   **Reverse Proxy Port:** `3000`

## Getting Started

Outline has **no username/password login**. You need an OIDC provider
(e.g. this repo's `authentik`) before anyone can sign in.

1. Create the attachments folder owned by Outline's user (uid 1001):
   ```bash
   sudo mkdir -p /data/outline/data && sudo chown 1001:1001 /data/outline/data
   ```
2. In your OIDC provider, create an OAuth2/OIDC application for Outline
   with redirect URI `https://<outline-domain>/auth/oidc.callback`.
   Note the client ID, secret and endpoint URLs
3. Copy `sample.env` to `.env`; set `OUTLINE_URL`, the three secrets
   (`openssl rand -hex 32` each), and the `OUTLINE_OIDC_*` values
4. In Nginx Proxy Manager, add a proxy host → `outline:3000`, enable
   **Websockets Support** (needed for live editing), and request an SSL
   certificate
5. Start the stack: `docker compose up -d` (first start runs the
   database migrations)
6. Open `https://<outline-domain>` and click **Continue with SSO**. The
   first user to sign in creates the workspace and becomes admin

## Environment Variable Notes

    OUTLINE_URL – public URL; must match the proxy host exactly or
      sign-in callbacks and live editing fail
    OUTLINE_SECRET_KEY – encrypts stored data; never change it after
      first start
    OUTLINE_UTILS_SECRET / OUTLINE_DB_PASSWORD – utility secret and
      database password (DB password only applied on first start)
    OUTLINE_OIDC_* – OIDC login. AUTH/TOKEN/USERINFO URIs come from your
      provider (Authentik shows them on the provider page);
      DISPLAY_NAME is the button label
    OUTLINE_SMTP_* – optional mail for invitations and notifications.
      With SMTP set, invited users can also sign in by email link
    OUTLINE_UPLOAD_MAX_SIZE – attachment limit in bytes (default 250 MB)
    OUTLINE_DEFAULT_LANGUAGE – UI language for new users (default en_US)
    OUTLINE_PORT – host port for direct access (default 3000)

Other providers (Google, Slack, Microsoft, GitHub) use their own env
vars — see the [hosting docs](https://docs.getoutline.com/s/hosting).

## Volume Notes

    ${VOL_PATH}/outline/data – attachments and images; must be owned by
      uid 1001 (Outline's container user)
    ${VOL_PATH}/outline/db – Postgres data (all documents). Back up with
      docker exec outline-outline-db-1 pg_dump -U outline outline > outline.sql

Redis only holds queues and cache; it has no volume. Outline can also
export everything as Markdown or JSON (Settings → Export).

## Network Notes

Requires proxy network. Postgres and Redis only join the `internal`
network. Outline must be able to reach your OIDC provider's public URL
(server-to-server token exchange).

## Docker Run

Not practical — Outline needs Postgres and Redis. Use the compose file.

## Additional Notes / Gotchas

-   **"EACCES: permission denied" on upload** — the data folder isn't
    owned by uid 1001; see Getting Started step 1.
-   **Sign-in loops or "authentication failed"** — `OUTLINE_URL` doesn't
    match the proxy domain, or the redirect URI registered at the
    provider is wrong. It must be exactly `<OUTLINE_URL>/auth/oidc.callback`.
-   The OIDC provider must return an `email` claim; users without one
    can't sign in.
-   Anyone who can sign in through your provider can join the workspace.
    Limit who can use the Outline app in the provider, or restrict
    allowed domains in Outline's Settings → Security.
-   Postgres major version upgrades (e.g. 16 → 17) need a dump and
    restore; don't just change the image tag.

## Dockhand Stack, Deploy from Git

-   Cookbooks Repository
-   stackname: outline
-   Compose file path: outline/compose.yaml
-   Additional env file (optional): outline/sample.env

Then "Load" outline/sample.env into the Environment variables in dockhand.

Create the Stack

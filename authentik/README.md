# Authentik

## Overview

Identity provider and SSO platform supporting OIDC, SAML, LDAP, and proxy authentication.

## Project Details

-   **Project Repository:** [goauthentik/authentik](https://github.com/goauthentik/authentik)
-   **Container Image:** [ghcr.io/goauthentik/server](https://github.com/goauthentik/authentik/pkgs/container/server)
-   **Compose Example:** [compose.yml](https://docs.goauthentik.io/compose.yml)
-   **Documentation:** [docs.goauthentik.io](https://docs.goauthentik.io/install-config/install/docker-compose/)
-   **Reverse Proxy Port:** `9000`

## Getting Started

1. Create the folders. authentik runs as user `1000` and can't write to root-owned ones:

   ```bash
   mkdir -p /data/authentik/data /data/authentik/certs /data/authentik/custom-templates
   chown -R 1000:1000 /data/authentik/data /data/authentik/certs /data/authentik/custom-templates
   ```

2. Replace both `ChangeThisPassword` values. The commands to generate them are in `sample.env`
3. Start the stack: `docker compose up -d`. The first start takes a few minutes
4. In NPM, add a proxy host → `http://server:9000` with SSL and **Websockets Support** enabled
5. Open it and set the password for the default admin user, `akadmin`

## Environment Variable Notes

    PG_DB – default: authentik
    PG_USER – default: authentik
    AUTHENTIK_TAG – default: 2026.11.1
    PG_PASS – required, 99 characters at most
    AUTHENTIK_SECRET_KEY – required; signs sessions, so keep a copy
    AUTHENTIK_PORT_HTTP – default: 9000
    AUTHENTIK_PORT_HTTPS – default: 9443

## Volume Notes

/var/lib/postgresql/data – host path /data/authentik/db (users, apps, settings, sessions)
    /data – host path /data/authentik/data (uploaded icons and branding, exports)
    /templates – host path /data/authentik/custom-templates
    /certs – host path /data/authentik/certs

Back up all of them, plus `AUTHENTIK_SECRET_KEY`.

## Network Notes

Requires proxy network. `server` joins `proxy` and `internal`; `worker` and `postgresql` join `internal` only.

## Docker Run

Not practical. authentik needs a server, a worker and a database, so use the compose file.

## Additional Notes / Gotchas

### Upgrading from 2026.8.3 or older

The storage folder moved from `/media` to `/data` in 2025.12, and this stack was still using the old one. Files uploaded since then are only inside the containers, so copy them out **before** you recreate them:

```bash
mkdir -p /data/authentik/data
docker compose cp server:/data/. /data/authentik/data/
docker compose cp worker:/data/. /data/authentik/data/
```

If `/data/authentik/data/media` is empty and the old `/data/authentik/media` has files, copy those in as well:

```bash
mkdir -p /data/authentik/data/media
cp -a /data/authentik/media/. /data/authentik/data/media/
```

Then fix the owner, back up the database and start the new version:

```bash
chown -R 1000:1000 /data/authentik/data
docker compose exec postgresql pg_dump -U authentik authentik > authentik.sql
docker compose up -d --remove-orphans
```

### Other notes

-   **Upgrade one release at a time**, in order, and read the [release notes](https://docs.goauthentik.io/releases/) for each. Going back to an older version isn't supported, so back up the database first.
-   **Redis is gone.** authentik stopped using it in 2025.10. `--remove-orphans` removes the old container, and `/data/authentik/redis` can be deleted.
-   **Endless loading or login errors behind a proxy:** authentik only trusts proxy headers from private addresses. If NPM connects from a public one, add it to `AUTHENTIK_LISTEN__TRUSTED_PROXY_CIDRS`.
-   **No Docker socket.** The official compose file gives the worker access to it so it can start outposts (LDAP, RADIUS, separate proxies) by itself. It is left out here because it means root access to the host. Start outposts by hand if you need them.

## Dockhand Stack, Deploy from Git

Cookbooks Repository
stackname: authentik
Compose file path: authentik/compose.yaml
Additional env file (optional): authentik/sample.env

Then "Load" authentik/sample.env into the Environmental variables in dockhand

Create the Stack

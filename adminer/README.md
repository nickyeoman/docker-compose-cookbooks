# Adminer

## Overview

Adminer is a database manager in a single PHP file. It handles MySQL,
MariaDB, PostgreSQL, SQLite and more from one login page, with no
database or state of its own: each user signs in with real database
credentials. A lighter, multi-database alternative to `phpmyadmin`.

## Project Details

-   **Project Repository:** [github.com/vrana/adminer](https://github.com/vrana/adminer)
-   **Container Image:** [Docker Hub](https://hub.docker.com/_/adminer)
-   **Documentation:** [adminer.org](https://www.adminer.org/)
-   **Reverse Proxy Port:** `8080`

## Getting Started

1. Copy `sample.env` to `.env`; set `ADMINER_DEFAULT_SERVER` to the
   database container you manage most often
2. Make sure Adminer can reach that database: see Network Notes
3. In Nginx Proxy Manager, add a proxy host → `adminer:8080`, request an
   SSL certificate, and protect it (Access List or `tinyauth`)
4. Start the container: `docker compose up -d`
5. Open `https://<your-domain>`, pick the **System** (MySQL, PostgreSQL…),
   and sign in with the database's user and password

## Environment Variable Notes

    ADMINER_DEFAULT_SERVER – server pre-filled on the login page
      (default mariadb); you can type any other reachable host
    ADMINER_DESIGN – optional bundled theme (e.g. dracula, pepa-linha)
    ADMINER_PORT – host port for direct access (default 8087)

More options (plugins): [image documentation](https://hub.docker.com/_/adminer).

## Volume Notes

No persistent volumes. Sessions and uploads live in memory at `/tmp` (up
to 256 MB), so logins end when the container restarts. Keep the `noexec`
option: it stops anyone from running a file they upload.

## Network Notes

Requires proxy network. Adminer can only reach databases on a network it
shares. Databases in this repo sit on their stack's private `internal`
network, so attach Adminer to that network as an external one (find its
name with `docker network ls`, usually `<stack>_internal`):

```yaml
    networks:
      - proxy
      - wallabag_internal

networks:
  proxy:
    external: true
  wallabag_internal:
    external: true
```

Then log in with the database's service name (e.g. `wallabag-db`) as the
server. One-off alternative:
`docker network connect wallabag_internal adminer-adminer-1` (lost on
recreate).

## Docker Run

```bash
docker run -d \
  --name=adminer \
  --restart=unless-stopped \
  --network=proxy \
  --tmpfs /tmp:rw,noexec,nosuid,size=256M \
  -e ADMINER_DEFAULT_SERVER=mariadb \
  -p 8087:8080 \
  adminer:latest
```

## Additional Notes / Gotchas

-   **Run 6.3.4 or newer.** Older versions let anyone who can open the
    login page run code on the server
    ([GHSA-ppcf-545x-q33p](https://github.com/vrana/adminer/security/advisories/GHSA-ppcf-545x-q33p)).
    The version is shown next to the Adminer name on the page.
-   Security fixes come out often, so pull the image regularly, or stop the
    stack when you aren't using it.
-   The login page lets anyone try passwords against every database
    Adminer can reach. Don't expose it without an Access List,
    `tinyauth`, or a VPN, and attach only the networks you need.
-   Adminer refuses logins with an empty password by design.
-   SQLite files need a mount and a password file first. See
    [Open SQLite Databases in Adminer](docs/sqlite.md).
-   Large imports are limited to 128 MB by the image, and by NPM's
    `client_max_body_size`; for big dumps use the database CLI instead.

## Dockhand Stack, Deploy from Git

-   Cookbooks Repository
-   stackname: adminer
-   Compose file path: adminer/compose.yaml
-   Additional env file (optional): adminer/sample.env

Then "Load" adminer/sample.env into the Environment variables in dockhand.

Create the Stack

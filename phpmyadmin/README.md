# phpMyAdmin

## Overview

phpMyAdmin is a web-based MySQL/MariaDB database administration tool. This stack runs phpMyAdmin with no database of its own: it connects to
MariaDB/MySQL containers in your other stacks, and every user signs in
with their own database credentials.

## Project Details

-   **Project Repository:** [github.com/phpmyadmin/phpmyadmin](https://github.com/phpmyadmin/phpmyadmin)
-   **Container Image:** [Docker Hub](https://hub.docker.com/_/phpmyadmin)
-   **Documentation:** [phpmyadmin.net/docs](https://www.phpmyadmin.net/docs/)
-   **Reverse Proxy Port:** `80`

## Getting Started

1. Copy `sample.env` to `.env`; set `PHPMYADMIN_PMA_HOST` to the database
   container you manage most often
2. Make sure phpMyAdmin can reach that database: see Network Notes
3. In Nginx Proxy Manager, add a proxy host → `phpmyadmin:80`, request an
   SSL certificate, and preferably add an Access List (see Gotchas)
4. Start the container: `docker compose up -d`
5. Open `https://<your-domain>` and sign in with a database user and
   password (e.g. root and the stack's `MYSQL_ROOT_PASSWORD`)

## Environment Variable Notes

    PHPMYADMIN_PMA_HOST – default server shown on the login page
      (default mariadb)
    PHPMYADMIN_PMA_ARBITRARY – 1 (default) adds a "Server" field to the
      login page so you can connect to any reachable database; 0 locks
      it to PMA_HOST
    PHPMYADMIN_ABSOLUTE_URI – full public URL with trailing slash; set
      it if redirects after login go to the wrong host/scheme
    PHPMYADMIN_UPLOAD_LIMIT – max import file size (default 200M)
    PHPMYADMIN_PORT – host port for direct access (default 8086)

Full list: [image documentation](https://hub.docker.com/_/phpmyadmin).

## Volume Notes

No persistent volumes required — phpMyAdmin keeps no state of its own.

## Network Notes

Requires proxy network. phpMyAdmin can only reach databases on a network
it shares. In this repo databases sit on their own stack's private
`internal` network, so either:

-   **Attach phpMyAdmin to that network** (recommended). Find its name
    with `docker network ls` (usually `<stack>_internal`, e.g.
    `wallabag_internal`) and add it to `compose.yaml`:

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

    Then use the database's service name (e.g. `wallabag-db`) as the server.
-   **Or** connect a running container by hand:
    `docker network connect wallabag_internal phpmyadmin-phpmyadmin-1`
    (lost when the container is recreated).

## Docker Run

```bash
docker run -d \
  --name=phpmyadmin \
  --restart=unless-stopped \
  --network=proxy \
  -e PMA_ARBITRARY=1 \
  -e PMA_HOST=mariadb \
  -e UPLOAD_LIMIT=200M \
  -p 8086:80 \
  phpmyadmin:latest
```

## Additional Notes / Gotchas

-   Don't set `PMA_USER` / `PMA_PASSWORD`: they log everyone who opens
    the page straight in as that user, with no password prompt.
-   The login page is a target for password guessing against your
    databases. Put an NPM Access List (or `tinyauth` forward auth) in front
    of it, or don't expose it publicly and use the host port over a VPN.
-   With `PMA_ARBITRARY=1`, anyone who reaches the page can try to log in
    to any database on the networks phpMyAdmin is attached to — attach
    only the networks you need.
-   Imports larger than `UPLOAD_LIMIT` fail; raise it, and NPM's
    `client_max_body_size`, for big dumps.
-   Lighter alternative for many database types: `adminer_dev`.

## Dockhand Stack, Deploy from Git

-   Cookbooks Repository
-   stackname: phpmyadmin
-   Compose file path: phpmyadmin/compose.yaml
-   Additional env file (optional): phpmyadmin/sample.env

Then "Load" phpmyadmin/sample.env into the Environment variables in dockhand.

Create the Stack

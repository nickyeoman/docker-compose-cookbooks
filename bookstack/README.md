# Bookstack

## Overview

BookStack is a self-hosted wiki platform for organizing and storing documentation in a simple, book/chapter/page structure. This Docker Compose stack allows easy deployment with persistent storage.

## Project Details

-   **Project Repository:** [BookStackApp/BookStack](https://github.com/BookStackApp/BookStack)
-   **Container Image:** [Docker Hub](https://hub.docker.com/r/solidnerd/bookstack)
-   **Compose Example:** [Compose](https://github.com/solidnerd/docker-bookstack/blob/master/docker-compose.yml)
-   **Documentation:** [Docs](https://www.bookstackapp.com/docs/)
-   **Reverse Proxy Port:** `8080`

## Getting Started

1. Generate an app key and set it as `BOOKSTACK_APP_KEY`, including the `base64:` part:
   ```bash
   echo "base64:$(openssl rand -base64 32)"
   ```
2. Set `BOOKSTACK_APP_URL` to your public URL without a trailing slash, and change the passwords
3. Start the stack: `docker compose up -d`
4. In NPM, add a proxy host → `http://bookstack:8080` with SSL enabled
5. Sign in with `admin@admin.com` / `password`, then **change the email and password right away**

## Environment Variable Notes

    BOOKSTACK_APP_KEY – must be replaced, see Getting Started
    BOOKSTACK_APP_TIMEZONE – default: America/Vancouver
    BOOKSTACK_APP_URL – default: http://localhost:8080
    BOOKSTACK_DB_DATABASE – default: bookstack
    BOOKSTACK_DB_PASSWORD – default: ChangeThisPassword
    BOOKSTACK_DB_USERNAME – default: dbuser
    BOOKSTACK_REVISION_LIMIT – default: false
    BOOKSTACK_PORT – default: 8080
    MARIADB_ROOT_PASSWORD – default: ChangeThisPassword

## Volume Notes

    /var/www/bookstack/storage/uploads – host path /data/bookstack/uploads
    /var/www/bookstack/public/uploads – host path /data/bookstack/public
    /var/lib/mysql – host path /data/bookstack/db

## Network Notes

Requires proxy network. `bookstack` joins `proxy` and `internal`; `mariadb` joins `internal` only.

## Docker Run

BookStack needs a MariaDB or MySQL database, so compose is easier. With a database already on the `proxy` network:

```bash
docker run -d \
  --name bookstack \
  --restart unless-stopped \
  --network proxy \
  -p 8080:8080 \
  -e APP_KEY=ChangeThisPassword \
  -e APP_URL=https://wiki.example.com \
  -e DB_HOST=YOUR_DB_HOST:3306 \
  -e DB_DATABASE=bookstack \
  -e DB_USERNAME=dbuser \
  -e DB_PASSWORD=ChangeThisPassword \
  -v /data/bookstack/uploads:/var/www/bookstack/storage/uploads \
  -v /data/bookstack/public:/var/www/bookstack/public/uploads \
  solidnerd/bookstack:latest
```

## Additional Notes / Gotchas

-   **Keep a copy of `BOOKSTACK_APP_KEY`.** It encrypts stored data such as two-factor secrets, so don't change it on a running install.
-   **Updating:** back up the database, then pull the new image. Database changes run on their own at startup.
-   **MariaDB can't be downgraded.** `MARIADB_IMAGE` defaults to `latest`, which moves to new major versions. To stay on one version, pin it to the one you run now or newer.
-   **Changed the URL?** Update `BOOKSTACK_APP_URL`, then fix links stored in the database:
    `docker compose exec bookstack php artisan bookstack:update-url OLD_URL NEW_URL`

## Dockhand Stack, Deploy from Git

Cookbooks Repository
stackname: bookstack
Compose file path: bookstack/compose.yaml
Additional env file (optional): bookstack/sample.env

Then "Load" bookstack/sample.env into the Environmental variables in dockhand

Create the Stack

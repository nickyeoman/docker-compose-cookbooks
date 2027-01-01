# HedgeDoc

## Overview

HedgeDoc is a Markdown editor that several people can type in at the same time, in the browser. Use it for shared notes, documents and slides. This stack runs HedgeDoc with a PostgreSQL database.

## Project Details

-   **Project Repository:** [GitHub](https://github.com/hedgedoc/hedgedoc)
-   **Container Image:** [Quay.io](https://quay.io/repository/hedgedoc/hedgedoc)
-   **Compose Example:** [Compose](https://docs.hedgedoc.org/setup/docker/)
-   **Documentation:** [Docs](https://docs.hedgedoc.org/)
-   **Reverse Proxy Port:** `3000`

## Getting Started

1. Set your domain and replace both `ChangeThisPassword` values from `sample.env`.
2. Start the stack: `docker compose up -d`
3. In NPM, point your domain at `hedgedoc` port `3000` and turn on **Websockets Support**. Live editing needs it.
4. Open your domain, select **Sign In**, enter an email and password, and select **Register**.
5. Once everyone has an account, set `HEDGEDOC_EMAIL_REGISTER=false` and redeploy. Until then, anyone who can reach the site can sign up.

## Environment Variable Notes

-   `HEDGEDOC_DOMAIN` – your domain, without `https://`
-   `HEDGEDOC_SSL` – `true` when NPM serves it over HTTPS
-   `HEDGEDOC_ADDPORT` – leave `false` behind NPM. `true` adds `:3000` to every link, so it only works with `HEDGEDOC_PORT=3000`.
-   `HEDGEDOC_DB_PASSWORD` – database password. Set it before the first start; changing it later doesn't change it in the database.
-   `HEDGEDOC_SESSION_SECRET` – protects sign-in sessions. Changing it signs everyone out.
-   `HEDGEDOC_ALLOW_ANONYMOUS` – `true` lets people create notes without signing in
-   `HEDGEDOC_DEFAULT_PERMISSION` – who can open new notes. The note's owner can change it for each note.

    | Value | Signed-in users | Everyone else |
    |---|---|---|
    | `editable` (default) | edit | read |
    | `limited` | edit | no access |
    | `protected` | read | no access |
    | `locked` | read | read |
    | `private` | no access | no access |

-   `HEDGEDOC_ALLOW_FREEURL` – lets signed-in users choose a note's address, such as `/meeting-notes`
-   `HEDGEDOC_EMAIL_LOGIN` – sign-in with email and password
-   `HEDGEDOC_EMAIL_REGISTER` – lets new people sign up

## Volume Notes

-   `${VOL_PATH:-/data}/hedgedoc/db` – PostgreSQL database with all notes and their history
-   `${VOL_PATH:-/data}/hedgedoc/uploads` – uploaded images

Back up both. For the database:

```bash
docker compose exec -T hedgedoc-db pg_dump -U hedgedoc hedgedoc > hedgedoc.sql
```

## Network Notes

Requires the external `proxy` network. The database is only on the `internal` network.

## Docker Run

HedgeDoc needs a database, so use the compose file for real use. To try it out with nothing saved:

```bash
docker run --rm -p 3002:3002 \
  -e CMD_DB_URL=sqlite::memory: \
  -e CMD_DOMAIN=localhost \
  -e CMD_URL_ADDPORT=true \
  -e CMD_PORT=3002 \
  quay.io/hedgedoc/hedgedoc:1.12.3
```

Then open http://localhost:3002.

## Additional Notes / Gotchas

-   **"Limited" means everyone signed in:** anyone with an account and the link can open and edit a `limited` note. Use `private` for anything sensitive.
-   **Images are public:** anyone with an image's link can open it, even if the note is private.
-   **Adding people with sign-up off:** this asks for a password:

    ```bash
    docker compose exec hedgedoc bin/manage_users --add name@example.com
    ```

-   **Forgotten passwords:** HedgeDoc doesn't send emails. Set a new one with `bin/manage_users --reset name@example.com`.
-   **Updating:** the version is pinned because 1.12.1 and 1.12.2 were withdrawn for breaking databases. Back up, read the [release notes](https://github.com/hedgedoc/hedgedoc/releases), then change `HEDGEDOC_IMAGE`. Don't run anything older than 1.12.3, which has security fixes.
-   **PostgreSQL:** moving to a new major version (18 to 19) needs a dump and restore, not just a new tag.
-   **Coming from `hedgedoc_dev`:** that version kept its SQLite database outside the mounted folder. If you have one running, download your notes before you remove the container.

## Dockhand Stack, Deploy from Git

Cookbooks Repository
stackname: hedgedoc
Compose file path: hedgedoc/compose.yaml
Additional env file (optional): hedgedoc/sample.env

Then "Load" hedgedoc/sample.env into the Environmental variables in dockhand

Create the Stack

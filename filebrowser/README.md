# FileBrowser Quantum

## Overview

FileBrowser Quantum is a web file manager: browse, upload, download,
preview, search and share files in a host folder from the browser, with
multiple users and permissions. It is an actively maintained fork of the
original FileBrowser, with indexed search, multiple sources and OIDC.

## Project Details

-   **Project Repository:** [github.com/gtsteffaniak/filebrowser](https://github.com/gtsteffaniak/filebrowser)
-   **Container Image:** [ghcr.io/gtsteffaniak/filebrowser](https://github.com/gtsteffaniak/filebrowser/pkgs/container/filebrowser) (also `gtstef/filebrowser` on Docker Hub)
-   **Documentation:** [filebrowserquantum.com](https://filebrowserquantum.com/en/docs/getting-started/docker/)
-   **Reverse Proxy Port:** `80`

## Getting Started

1. Prepare the folders (the container runs as uid 1000) and the config:
   ```bash
   sudo mkdir -p /data/filebrowser/data /data/storage
   sudo cp config/config.yaml /data/filebrowser/data/config.yaml
   sudo chown -R 1000:1000 /data/filebrowser /data/storage
   ```
2. Copy `sample.env` to `.env`; set `FILEBROWSER_FILES` (folder to
   browse) and `FILEBROWSER_ADMIN_PASSWORD`
3. In Nginx Proxy Manager, add a proxy host → `filebrowser:80` and request
   an SSL certificate. For large uploads add `client_max_body_size 0;`
   in the Advanced tab
4. Start the container: `docker compose up -d`
5. Open `https://<your-domain>` and sign in as `admin` with your password

## Environment Variable Notes

    FILEBROWSER_FILES – host folder exposed as the /srv source
      (default /data/storage)
    FILEBROWSER_ADMIN_PASSWORD – password for user "admin"; re-applied
      on every start while set. If unset, a random one is printed once
      in the logs
    FILEBROWSER_PORT – host port for direct access (default 8088)
    TZ – timezone (default America/Vancouver)

Everything else (sources, user defaults, OIDC/proxy auth) lives in
`config.yaml`; see the [configuration docs](https://filebrowserquantum.com/en/docs/configuration/).

## Volume Notes

    ${FILEBROWSER_FILES} → /srv – the files users browse
    ${VOL_PATH}/filebrowser/data → /home/filebrowser/data – config.yaml,
      database.sqlite (users, shares, settings) and cache. Back up
      config.yaml and database.sqlite

`config/config.yaml` in this repo is a starting template; the running
copy is the one in the data folder.

## Network Notes

Requires proxy network.

## Docker Run

```bash
docker run -d \
  --name=filebrowser \
  --restart=unless-stopped \
  --network=proxy \
  -e FILEBROWSER_ADMIN_PASSWORD=ChangeThisPassword \
  -p 8088:80 \
  -v /data/storage:/srv \
  -v /data/filebrowser/data:/home/filebrowser/data \
  ghcr.io/gtsteffaniak/filebrowser:stable
```

## Additional Notes / Gotchas

-   **Permission denied / empty listing** — the files or data folder
    aren't owned by uid 1000. Either `chown` them, or run as another user
    with `user: "UID:GID"` and chown to match.
-   **Random admin password** — if `FILEBROWSER_ADMIN_PASSWORD` is unset:
    `docker compose logs filebrowser 2>&1 | grep -m1 -i "initial admin password"`.
-   New users get the `userDefaults` permissions from `config.yaml`
    (read-only in the template); grant more per user in Settings.
-   Pin a version (e.g. `2.0-stable`) for controlled upgrades; v1 → v2
    changed the database (see the docs' migration notes).

## Dockhand Stack, Deploy from Git

-   Cookbooks Repository
-   stackname: filebrowser
-   Compose file path: filebrowser/compose.yaml
-   Additional env file (optional): filebrowser/sample.env

Then "Load" filebrowser/sample.env into the Environment variables in dockhand.

Create the Stack

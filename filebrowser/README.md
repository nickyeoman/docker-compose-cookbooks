# FileBrowser Quantum

## Overview

FileBrowser Quantum is a web file manager: browse, upload, download,
preview, search and share files in a host folder from the browser, with
multiple users and permissions. It is an actively maintained fork of the
original FileBrowser, which was archived in September 2026 and no longer
gets security fixes.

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
      and database.sqlite (users, shares, settings). Back up both, with
      the container stopped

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
  ghcr.io/gtsteffaniak/filebrowser:2-stable
```

## Additional Notes / Gotchas

-   **Permission denied / empty listing** — the files or data folder
    aren't owned by uid 1000. Either `chown` them, or run as another user
    with `user: "UID:GID"` and chown to match.
-   **Random admin password** — if `FILEBROWSER_ADMIN_PASSWORD` is unset:
    `docker compose logs filebrowser 2>&1 | grep -m1 -i "initial admin password"`.
-   New users can view and download only. Change the starting point with
    `defaultPermissions` in `config.yaml`, or per user in Settings.
-   **Won't start, `unknown field` in the logs** — `config.yaml` is from
    version 1. See below.
-   **Login limits:** FileBrowser sees every visitor as NPM's address, so too
    many wrong passwords can lock out everyone for a while. To fix it, add
    the `proxy` network's subnet to `http.trustedProxies` in `config.yaml`.
    Find it with `docker network inspect proxy`.
-   **Updates:** the `2-stable` tag gets every version 2 update but won't
    jump to version 3.

### Upgrading from Version 1

Version 2 uses a new database and a new config format, and won't start with
the old ones.

1. Stop the container and copy the whole `/data/filebrowser/data` folder
   somewhere safe.
2. Rename the old database:
   ```bash
   mv /data/filebrowser/data/database.db /data/filebrowser/data/database.db.old
   ```
3. Replace `config.yaml` with the new template, or convert your own with the
   [config migration tool](https://filebrowserquantum.com/en/docs/getting-started/v2/config-migration/).
4. Add this under `server:` in `config.yaml`:
   ```yaml
     database:
       migrateFrom: "/home/filebrowser/data/database.db.old"
   ```
5. Start the container and check your users, shares and permissions.
6. Remove the `database:` lines and restart.

More detail: [migration guide](https://filebrowserquantum.com/en/docs/getting-started/v2/migration/).

## Dockhand Stack, Deploy from Git

-   Cookbooks Repository
-   stackname: filebrowser
-   Compose file path: filebrowser/compose.yaml
-   Additional env file (optional): filebrowser/sample.env

Then "Load" filebrowser/sample.env into the Environment variables in dockhand.

Create the Stack

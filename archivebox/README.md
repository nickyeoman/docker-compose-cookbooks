# ArchiveBox

## Overview

ArchiveBox is a self-hosted app that lets you preserve content from websites in a variety of formats.

## Project Details

-   **Project Website:** [ARCHIVEBOX](https://archivebox.io/)
-   **Container Image:** [Docker Hub](https://hub.docker.com/r/archivebox/archivebox/tags)
-   **Compose Example:** [Compose](https://github.com/ArchiveBox/ArchiveBox/blob/v0.9.77/docker-compose.yml)
-   **Documentation:** [Docs](https://github.com/ArchiveBox/ArchiveBox/wiki)
-   **Reverse Proxy Port:** `5797`

## Getting Started

1. Start the container: `docker compose up -d`. It creates the collection on first start
2. In NPM, add a proxy host → `http://archivebox:5797` with SSL enabled, and set `ARCHIVEBOX_BASE_URL` to that address
3. Open `/admin/` on your domain, or http://HOST_IP:8000/admin/, **right away** to create the first admin and finish the setup wizard

## Environment Variable Notes

ARCHIVEBOX_IMAGE – default: archivebox/archivebox:0.9.77
    ARCHIVEBOX_PORT – default: 8000; host port for direct access
    ARCHIVEBOX_BASE_URL – public URL, for example https://archive.example.com; blank uses the address you open it with
    ARCHIVEBOX_PUBLIC_ADD_VIEW – default: False; True lets anyone submit URLs
    ARCHIVEBOX_ARCHIVEDOTORG_ENABLED – default: True; also submits your URLs to archive.org. Set to False to keep them private
    PUID / PGID – optional, for NFS and similar mounts; the owner of the data folder is used otherwise

## Volume Notes

/data – host path /data/archivebox (database, settings and all archived pages)

Keep it on a fast local disk.

## Network Notes

Requires proxy network

## Docker Run

```bash
docker run -d \
  --name archivebox \
  --restart unless-stopped \
  --network proxy \
  --shm-size 1gb \
  -p 8000:5797 \
  -e PUBLIC_ADD_VIEW=False \
  -v /data/archivebox:/data \
  archivebox/archivebox:0.9.77
```

## Additional Notes / Gotchas

### Upgrading from 0.7

This stack used to run the `stable` tag, which is still on 0.7.4. Versions before 0.9.0 have a [known flaw](https://github.com/ArchiveBox/ArchiveBox/security/advisories/GHSA-cr45-98w9-gwqx) where an archived page can act as the signed-in admin.

The upgrade changes the database and moves files, so **back up everything first**. With `ARCHIVEBOX_IMAGE` still on the old version:

```bash
docker compose down
tar czf archivebox-backup.tar.gz -C /data archivebox
```

Then set `ARCHIVEBOX_IMAGE` to the new version and run:

```bash
docker compose pull
docker compose run --rm archivebox init
docker compose run --rm archivebox update --migrate-only
docker compose up -d
docker compose exec archivebox archivebox status
```

To go back, restore the backup along with the old image. See the [upgrade guide](https://github.com/ArchiveBox/ArchiveBox/wiki/Upgrading).

### Other notes

-   **Port 8000 inside the container still works**, so an existing NPM host pointing at `archivebox:8000` keeps working. Use `5797` for new ones.
-   **Scripts in archived pages are turned off** on normal domains, for safety. Full playback needs wildcard DNS and a wildcard certificate; see [SERVER_SECURITY_MODE](https://github.com/ArchiveBox/ArchiveBox/wiki/Configuration#server_security_mode).

## Dockhand Stack, Deploy from Git

Cookbooks Repository
stackname: archivebox
Compose file path: archivebox/compose.yaml
Additional env file (optional): archivebox/sample.env

Then "Load" archivebox/sample.env into the Environmental variables in dockhand

Create the Stack

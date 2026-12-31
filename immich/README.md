# Immich

## Overview

Self-hosted photo and video management solution with a mobile app,
machine-learning powered search, and face recognition. This stack runs the
Immich server, a machine-learning service, Valkey (Redis), and Immich's
Postgres image with the VectorChord extension.

## Project Details

-   **Project Repository:** [GitHub](https://github.com/immich-app/immich)
-   **Container Image:** [ghcr.io](https://github.com/immich-app/immich/pkgs/container/immich-server)
-   **Compose Example:** [Docs](https://docs.immich.app/install/docker-compose/)
-   **Documentation:** [Docs](https://docs.immich.app/)
-   **Reverse Proxy Port:** `2283`

## Getting Started

1. Copy `sample.env` to `.env` and set `IMMICH_DB_PASSWORD` (letters and
   digits only)
2. In Nginx Proxy Manager, add a proxy host → `immich-server:2283`,
   enable **Websockets Support**, request an SSL certificate, and add
   this in the Advanced tab so large videos upload:

       client_max_body_size 50000M;
       proxy_request_buffering off;
       proxy_read_timeout 600s;
       proxy_send_timeout 600s;
       send_timeout 600s;

3. Start the stack: `docker compose up -d` (first start downloads ML models
   and takes a few minutes)
4. Open `https://<your-domain>` and create the admin account — the first
   user to sign up becomes admin, so do this right away
5. In the mobile app, use `https://<your-domain>` as the server URL

### GPU acceleration (optional)

`compose.yaml` runs on the CPU only. To use a GPU for video transcoding and
machine learning, deploy `compose-gpu.yaml` instead. It uses the same env vars
and data, so you can switch either way. The file defaults to NVIDIA.

1. Install the NVIDIA driver and Container Toolkit on the host (once per host;
   skip it if another GPU stack such as Ollama already works):

       sudo pacman -S nvidia-container-toolkit        # Arch
       sudo nvidia-ctk runtime configure --runtime=docker
       sudo systemctl restart docker

2. Start it: `docker compose -f compose-gpu.yaml up -d`
3. Machine learning uses the GPU automatically. For transcoding, go to
   **Administration → Settings → Video Transcoding → Hardware Acceleration**
   and set the acceleration API to **NVENC**
4. To confirm, run `nvidia-smi` on the host while a Smart Search or
   transcoding job is running

**Intel/AMD:** in `compose-gpu.yaml`, remove both `deploy` blocks and uncomment
the `devices` lines (plus `group_add` for AMD). Then set:

| GPU | `IMMICH_ML_TAG_SUFFIX` | Acceleration API |
|---|---|---|
| Intel | `-openvino` | Quick Sync |
| AMD | `-rocm` | VAAPI |

For ARM boards and WSL2, see Immich's
[ML](https://docs.immich.app/features/ml-hardware-acceleration) and
[transcoding](https://docs.immich.app/features/hardware-transcoding) docs.

### Guides

-   [Using the Android app](docs/android-app.md)
-   [Multiple users with their own library, and sharing](docs/multiple-users.md)
-   [Upgrading](docs/upgrading.md)
-   [Storing photos on a NAS (NFS)](docs/nfs.md)
-   [Using Claude with Immich](docs/claude-usage.md)

## Environment Variable Notes

See the [environment variable documentation](https://docs.immich.app/install/environment-variables).

    IMMICH_VERSION – tag for server and ML images (default v4, the
      latest 4.x). Pin a full version (v4.0.1) for controlled upgrades;
      server and ML must always be the same version
    VOL_DB – base path for the database (default: same as VOL_PATH). Must
      be a local disk, so set it when VOL_PATH is on NFS or SMB
    VOL_CACHE – base path for regenerable data (default /var/cache);
      exclude from backups
    IMMICH_ML_TAG_SUFFIX – GPU build of the ML image: -cuda (default),
      -openvino or -rocm. Only used by compose-gpu.yaml
    IMMICH_REDIS_IMAGE / IMMICH_POSTGRES_IMAGE – backing images; only
      change when the Immich release notes say to
    IMMICH_DB_PASSWORD / _USERNAME / _DATABASE_NAME – Postgres
      credentials, shared by the server and database; only applied when
      the database is first created
    IMMICH_DB_STORAGE_TYPE – SSD (default) or HDD; tunes Postgres I/O
    IMMICH_PORT – host port mapped to the server's port 2283 (default 8000)
    TZ – used for photo timestamps without timezone info

## Volume Notes

    ${VOL_PATH}/immich/upload → /data – photo/video library, thumbnails
      and encoded video. Back this up
    ${VOL_DB}/immich/postgres – database (albums, faces, metadata).
      Must be on a local disk, not a network share. Immich writes daily
      DB dumps to upload/backups — back those up with the library
    ${VOL_PATH}/immich/import → /import – files for an external library
    ${VOL_CACHE}/immich/server → /cache – server cache (re-downloadable
      data); safe to delete, best on an SSD
    ${VOL_CACHE}/immich/machine-learning → /cache – ML models; safe to
      delete, they download again when needed

## Network Notes

Requires proxy network. Valkey, Postgres, and the machine-learning service
only join the `internal` network.

## Docker Run

Not practical for this stack — Immich needs the server, machine-learning,
Valkey, and Postgres containers together. Use the compose file.

## Additional Notes / Gotchas

-   **Upgrading from v3 or `immich_dev`:** don't just redeploy; the default
    database moved from Postgres 14 to 19. Follow
    [Upgrading](docs/upgrading.md)
-   **NFS:** Postgres won't run reliably from a network share. If `VOL_PATH`
    is on NFS, set `VOL_DB` to a local path; see
    [Using Immich with NFS](docs/nfs.md)
-   **Caches moved to `VOL_CACHE`:** they used to be in `${VOL_PATH}/immich/cache`
    and `${VOL_PATH}/immich/model-cache`. After redeploying, delete those two
    folders; Immich downloads the data again
-   **Importing existing photos:** see
    [Import existing photos per user](docs/multiple-users.md#3-import-existing-photos-per-user)
-   **Embedding and custom maps:** v4's security headers block showing Immich
    in a frame on another site (e.g. a dashboard) and custom map styles. To
    change them, mount your own JSON file and add `IMMICH_HELMET_FILE` to the
    server environment in `compose.yaml`
-   **Env changes not applying:** run `docker compose up -d --force-recreate`

## Dockhand Stack, Deploy from Git

-   Cookbooks Repository
-   stackname: immich
-   Compose file path: immich/compose.yaml (or immich/compose-gpu.yaml for
    GPU acceleration)
-   Additional env file (optional): immich/sample.env

Then "Load" immich/sample.env into the Environment variables in dockhand.

Create the Stack

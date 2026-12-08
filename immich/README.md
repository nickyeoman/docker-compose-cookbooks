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
   enable **Websockets Support**, request an SSL certificate, and set
   `client_max_body_size 50000M;` in the Advanced tab so large videos upload
3. Start the stack: `docker compose up -d` (first start downloads ML models
   and takes a few minutes)
4. Open `https://<your-domain>` and create the admin account — the first
   user to sign up becomes admin, so do this right away
5. In the mobile app, use `https://<your-domain>` as the server URL

## Environment Variable Notes

See the [environment variable documentation](https://docs.immich.app/install/environment-variables).

    IMMICH_VERSION – tag for server and ML images (default v3, the
      latest 3.x). Pin a full version (v3.4.2) for controlled upgrades;
      server and ML must always be the same version
    IMMICH_ML_TAG_SUFFIX – -cuda, -rocm, -openvino, -armnn or -rknn
      for hardware-accelerated ML; also uncomment the extends block
      and copy hwaccel.ml.yml from the Immich release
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
    ${VOL_PATH}/immich/postgres – database (albums, faces, metadata).
      Must be on a local disk, not a network share. Immich writes daily
      DB dumps to upload/backups — back those up with the library
    ${VOL_PATH}/immich/import → /import – files for an external library
    ${VOL_PATH}/immich/model-cache – ML models; safe to delete

## Network Notes

Requires proxy network. Valkey, Postgres, and the machine-learning service
only join the `internal` network.

## Docker Run

Not practical for this stack — Immich needs the server, machine-learning,
Valkey, and Postgres containers together. Use the compose file.

## Additional Notes / Gotchas

### Upgrading from the old immich_dev stack

This stack changed three things; read the Immich release notes for
every version you skip before upgrading:

-   **Library mount:** the library is now mounted at `/data` (upstream
    default) instead of `/usr/src/app/upload`. The host folder is the same
-   **Database image:** `tensorchord/pgvecto-rs` was replaced by
    `ghcr.io/immich-app/postgres` (VectorChord). It still ships pgvecto.rs,
    and Immich migrates the vector indexes on first start. Back up the
    `postgres` folder first
-   **Redis → Valkey:** drop-in; Redis holds only the job queue

If you are several major versions behind, check the release notes for
any required intermediate versions before jumping to v3.

### Import

1. Go to Administration → External Libraries
1. Add the path `/import`
1. Place your files in `${VOL_PATH}/immich/import`
1. Run the External Libraries job (Administration → Jobs)

### Upgrades

Releases: https://github.com/immich-app/immich/releases — the default
`v3` follows 3.x automatically. To pin, set e.g. `IMMICH_VERSION=v3.4.2`.
Major versions can contain breaking changes; always read the notes.

### Env changes not applying

If the env file doesn't work after a change, try running `docker compose up -d --force-recreate`.

## Dockhand Stack, Deploy from Git

-   Cookbooks Repository
-   stackname: immich
-   Compose file path: immich/compose.yaml
-   Additional env file (optional): immich/sample.env

Then "Load" immich/sample.env into the Environment variables in dockhand.

Create the Stack

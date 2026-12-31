# Upgrading Immich

[← Back to README](../README.md)

`VOL_DB` is the database's base path. If you haven't set it, it is the same as
`VOL_PATH`.

## Routine upgrades

The default `IMMICH_VERSION=v4` follows 4.x automatically: pull the images
and redeploy. To control upgrades yourself, pin a version, e.g.
`IMMICH_VERSION=v4.0.1`.

Read the [release notes](https://github.com/immich-app/immich/releases)
first, especially for major versions, and have a backup. Downgrading is not
supported.

## Upgrading an existing v3 install to v4

New installs can skip this. v4 moves the default database from Postgres 14
to 19. The normal `19` image refuses to start on a Postgres 14 folder (your
data is not touched), so the first start needs the `-upgrade` image. Read
the [v4 migration guide](https://immich.app/blog/v4-migration) first.

1. Update the mobile apps to v3 or v4 — v2 apps can't connect to a v4 server
2. Stop the stack and back up `${VOL_DB}/immich/postgres`. The upgrade
   copies the database, so have free space for a second copy
3. Set `IMMICH_VERSION=v4` and
   `IMMICH_POSTGRES_IMAGE=ghcr.io/immich-app/postgres:19-vectorchord1.5.0-upgrade`
4. Start the stack and wait for `Major upgrade 14 -> 19 complete` in
   `docker compose logs -f immich-postgres`. Immich logs connection errors
   until then, and afterwards rebuilds its search indexes
5. Check that photos load and smart search works, then remove `-upgrade`
   from the image tag and start the stack again
6. Delete `${VOL_DB}/immich/postgres/14.bak` once you're happy; it is
   the rollback copy

To delay the Postgres upgrade, keep `IMMICH_POSTGRES_IMAGE` on
`ghcr.io/immich-app/postgres:14-vectorchord0.4.3-pgvectors0.2.0`; v4 still
supports it.

## Upgrading from the old immich_dev stack

Don't jump straight to Postgres 19: the old database uses pgvecto.rs, which
the 19 image does not include.

1. Back up the `postgres` folder and read the release notes for every
   version you skip, including any required intermediate versions
2. Start this stack with `IMMICH_VERSION=v3` and
   `IMMICH_POSTGRES_IMAGE=ghcr.io/immich-app/postgres:14-vectorchord0.4.3-pgvectors0.2.0`.
   Immich migrates the vector indexes on first start
3. Once that works, follow [the v3 to v4 steps](#upgrading-an-existing-v3-install-to-v4)

The library is now mounted at `/data` instead of `/usr/src/app/upload` (same
host folder), and Redis was replaced by Valkey (drop-in; it holds only the
job queue).

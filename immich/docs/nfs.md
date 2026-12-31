# Using Immich with NFS

[← Back to README](../README.md)

Photos can live on a NAS. The database can't: **Postgres must be on a local disk**.

| Folder | On NFS? |
|---|---|
| `${VOL_DB}/immich/postgres` | **No** |
| `${VOL_PATH}/immich/upload` | Yes |
| `${VOL_PATH}/immich/import` | Yes |
| `${VOL_CACHE}/immich/...` | Keep local; it is there for speed |

On NFS, Postgres often fails at startup with an error like `chown: Operation not permitted` or `data directory has wrong ownership`, because the NAS remaps the root user. Don't work around it with looser permissions: even if Postgres starts, file locking and dropped connections can corrupt the database. The same goes for SMB shares.

## Setup

`VOL_PATH` can point at the NAS as long as `VOL_DB` points at a local disk. If `VOL_DB` is blank, the database goes under `VOL_PATH`.

1. Add the share to `/etc/fstab` on the Docker host (use your own NAS address and paths):

       192.168.1.10:/export/data  /mnt/nas  nfs  rw,hard,_netdev  0  0

2. Mount it, and check that it shows as `nfs` or `nfs4`:

       sudo mkdir -p /mnt/nas
       sudo mount /mnt/nas
       findmnt /mnt/nas

3. Make Docker wait for the share at boot. Run `sudo systemctl edit docker` and add:

       [Unit]
       RequiresMountsFor=/mnt/nas

4. Set the paths in `.env` (or in Dockhand's environment variables):

       VOL_PATH=/mnt/nas
       VOL_DB=/data
       VOL_CACHE=/var/cache

5. Start the stack

## Moving an existing install

Changing a path doesn't move any files. If `VOL_DB` points at an empty folder, Immich starts with a new, empty database.

1. Stop the stack
2. Copy the database to the local disk:

       sudo mkdir -p /data/immich
       sudo cp -a /mnt/nas/immich/postgres /data/immich/

3. Set `VOL_DB=/data` and start the stack
4. Check that your photos and albums load before removing the old copy

If Postgres never started properly from NFS, skip the copy and start with an empty local folder.

## Gotchas

| Problem | Cause and fix |
|---|---|
| Immich can't write to `/data` | The server runs as root, which most NFS exports remap to an unprivileged user (`root_squash`). Give that user write access to the export, or set `no_root_squash` for the Docker host only |
| Immich won't start and reports a missing `.immich` file | Usually the share isn't mounted, so Immich sees an empty folder. Mount it and restart the stack. Don't create the file by hand |
| New files in an external library don't appear | Automatic library watching doesn't work reliably over NFS. Use the scheduled scan or click **Scan** |

Immich's daily database dumps go to `upload/backups`, so they land on the NAS too. That covers losing the local disk, but the NAS still needs its own backup.

More: [Immich requirements](https://docs.immich.app/install/requirements)

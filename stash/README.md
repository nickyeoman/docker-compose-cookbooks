# Stash

## Overview

Stash is a self-hosted organizer for an adult video and image library. It scans your files, pulls metadata and streams them in the browser. In this setup Whisparr fills the library and Stash reads the same folder.

## Project Details

- **Project Repository:** [stashapp/stash](https://github.com/stashapp/stash)
- **Container Image:** [stashapp/stash](https://hub.docker.com/r/stashapp/stash)
- **Compose Example:** [Upstream docker-compose.yml](https://github.com/stashapp/stash/blob/develop/docker/production/docker-compose.yml)
- **Documentation:** [docs.stashapp.cc](https://docs.stashapp.cc/)
- **Reverse Proxy Port:** `9999`

## Getting Started

1. If `/data/media/adult` doesn't exist yet, create it as described in the [Whisparr README](../whisparr/README.md), so it has the right owner
2. Start the container: `docker compose up -d`
3. Open http://localhost:9999 and follow the setup wizard. Use `/data` as the library path
4. **Set a username and password** under **Settings → Security**. Stash has no login until you do, so do this before adding the proxy host

## Environment Variable Notes

| Variable | Description |
|---|---|
| `VOL_PATH` | Base path for Stash's own data (default: `/data`) |
| `STASH_CONTENT_PATH` | Library folder on the host, mounted at `/data` in the container (default: `/data/media/adult`, same as Whisparr's root folder) |
| `STASHAPP_IMAGE` | Container image (default: `stashapp/stash:latest`) |
| `STASHAPP_RESTART` | Restart policy (default: `unless-stopped`) |
| `STASHAPP_PORT` | Published port for the web UI (default: `9999`). Not used by `compose-dlna.yaml` |

## Volume Notes

| Volume | Purpose |
|---|---|
| `${VOL_PATH:-/data}/stash/root` → `/root/.stash` | Config and SQLite database. **Back this up**, and keep it on a local disk (not NFS/SMB) |
| `${VOL_PATH:-/data}/stash/metadata` → `/metadata` | Metadata exports |
| `${VOL_PATH:-/data}/stash/generated` → `/generated` | Previews, sprites and thumbnails. Can get large, but can be regenerated |
| `${VOL_PATH:-/data}/stash/cache` → `/cache` | Temporary cache, safe to delete |
| `${STASH_CONTENT_PATH:-/data/media/adult}` → `/data` | Your library |

## Network Notes

Requires an external `proxy` network. Create it once with:

```bash
docker network create proxy
```

`compose-dlna.yaml` uses host networking instead, because DLNA discovery relies on multicast. Point the reverse proxy at the host's IP on port `9999`.

## Docker Run

```bash
docker run -d \
  --name=stash \
  -e STASH_CACHE=/cache/ \
  -e STASH_GENERATED=/generated/ \
  -e STASH_METADATA=/metadata/ \
  -e STASH_STASH=/data/ \
  -p 9999:9999 \
  -v /data/stash/cache:/cache \
  -v /data/stash/generated:/generated \
  -v /data/stash/metadata:/metadata \
  -v /data/stash/root:/root/.stash \
  -v /data/media/adult:/data \
  --network proxy \
  --restart unless-stopped \
  stashapp/stash:latest
```

## Additional Notes / Gotchas

- **Don't put the library in `/data/stash`.** Stash keeps its own files there and would scan its previews as content.
- **Whisparr imports:** schedule a library scan (or scan manually) so new files show up.

## Dockhand Stack, Deploy from Git

- **Cookbooks Repository**
- **stackname:** stash
- **Compose file path:** stash/compose.yaml
- **Additional env file (optional):** stash/sample.env

Load `stash/sample.env` into the Environment variables in Dockhand, then create the Stack.

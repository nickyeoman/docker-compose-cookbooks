# spotDL

## Overview

spotDL is a command-line music downloader that finds Spotify tracks on YouTube and downloads them with album art, lyrics, and metadata. This stack runs the optional web UI, providing a browser interface where you can paste Spotify links to download tracks, albums, or playlists.

## Project Details

- **Project Repository:** [https://github.com/spotDL/spotify-downloader](https://github.com/spotDL/spotify-downloader)
- **Container Image:** [spotdl/spotify-downloader](https://hub.docker.com/r/spotdl/spotify-downloader)
- **Reverse Proxy Port:** `8800`

## Getting Started

The container runs as user `1000`. If Docker creates the music folder it's owned by root and downloads fail, so create it first:

```bash
sudo mkdir -p /data/spotdl/music
sudo chown -R 1000:1000 /data/spotdl/music
```

Start the container with `docker compose up -d`, then open http://localhost:8800 in your browser:

1. Find a Spotify track, album, or playlist URL
2. Paste it into the spotDL web UI
3. Click download — spotDL finds the song on YouTube and saves it as an MP3 with full metadata

Downloaded files appear in the `/music` volume.

## Environment Variable Notes

| Variable | Description |
|---|---|
| `SPOTDL_IMAGE` | Container image (default: `spotdl/spotify-downloader:latest`) |
| `SPOTDL_RESTART` | Restart policy (default: `unless-stopped`) |
| `SPOTDL_PORT` | Published port for the web UI (default: `8800`) |
| `VOL_PATH` | Base path for persistent data volumes (default: `/data`) |

## Volume Notes

| Volume | Purpose |
|---|---|
| `${VOL_PATH:-/data}/spotdl/music` | Downloaded music files |

## Network Notes

Requires an external `proxy` network. Create it once with:

```bash
docker network create proxy
```

## Docker Run

```bash
docker run -d \
  --name=spotdl \
  -p 8800:8800 \
  -v ${VOL_PATH:-/data}/spotdl/music:/music \
  --network proxy \
  --restart unless-stopped \
  spotdl/spotify-downloader:latest \
  web --host 0.0.0.0 --keep-alive --web-use-output-dir
```

## Additional Notes / Gotchas

- **No login.** Anyone who can reach the port can start downloads. Before exposing it through the proxy, add an access list or other authentication.
- **The `web` flags matter.** `--host 0.0.0.0` makes the UI reachable from outside the container (the default is `localhost`), `--keep-alive` stops it exiting when no browser is connected, and `--web-use-output-dir` saves to `/music` instead of a temporary session folder.
- **Settings don't persist.** There is no config volume, so spotDL's defaults apply (MP3, 128 kbps). Add flags to `command` to change them, e.g. `--format` and `--bitrate`.

## Dockhand Stack, Deploy from Git

- **Cookbooks Repository**
- **stackname:** spotdl
- **Compose file path:** spotdl/compose.yaml
- **Additional env file (optional):** spotdl/sample.env

Load `spotdl/sample.env` into the Environment variables in Dockhand, then create the Stack.

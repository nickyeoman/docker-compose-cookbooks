# Lidarr

## Overview

Lidarr is a music collection manager for Usenet and BitTorrent users. It automatically monitors specified artists, searches for new releases (or upgrades to existing tracks), and sends them to your download client. After download, Lidarr renames and organizes the files into your music library and can notify your media server of the new content.

## Project Details

- **Project Repository:** [https://lidarr.audio/](https://lidarr.audio/)
- **Container Image:** [ghcr.io/hotio/lidarr](https://hotio.dev/containers/lidarr/)
- **Reverse Proxy Port:** `8686`

## Getting Started

### Prepare the shared media folder (once per host)

All media apps run as user `1000` and share `/data/media`. If Docker creates the folder itself it's owned by root, and the apps fail with *"Folder '/media/' is not writable by user 'hotio'"*. Create it with the right owner before first start:

```bash
sudo mkdir -p /data/media/{downloads/prowlarr,movies,shows,music,books}
sudo chown -R 1000:1000 /data/media
sudo chmod -R u+rwX,g+rwX /data/media
```

Check with `ls -ln /data/media` — the owner should be `1000 1000`.

Open http://localhost:8686 in your browser and complete the initial setup wizard:

1. **Choose your UI language**
2. **Add a download client** — select qBittorrent, enter its host/port/credentials
3. **Add an indexer** — or connect to Prowlarr for automatic indexer sync

Once the wizard finishes, Lidarr displays **"No artists found"**. To populate your library:

- Go to **Settings → Media Management** and add a **Root Folder** (e.g., `/media/music`) — this is where your organized music library will live
- Click **Add an artist** and search by name — Lidarr fetches metadata, discography, and album art
- Lidarr cross-references your Root Folder for any existing files and matches them to the artist's catalog

### Download flow

qBittorrent downloads to `/media/downloads/prowlarr` → Lidarr picks it up, renames/tags the files, and moves them into `<Root Folder>/Artist Name/Album/`

### Spotify playlist import

Lidarr doesn't natively import Spotify playlists. Use a community tool like [SpotifyToLidarr](https://github.com/Claudemirovsky/SpotifyToLidarr) or set up a **List** (Settings → Lists) from Last.fm or MusicBrainz to auto-add artists based on your listening habits.

## Environment Variable Notes

| Variable | Description |
|---|---|
| `LIDARR_IMAGE` | Container image (default: `ghcr.io/hotio/lidarr:release`). Use `ghcr.io/hotio/lidarr:pr-plugins` for plugins such as Tubifarry |
| `LIDARR_RESTART` | Restart policy (default: `unless-stopped`) |
| `LIDARR_PORT` | Published port for the web UI (default: `8686`) |
| `VOL_PATH` | Base path for persistent data volumes (default: `/data`) |
| `LIDARR_MEDIA` | Shared media root on the host (default: `/data/media`), mounted at `/media`. Must be the same folder qBittorrent, Sonarr, Radarr and Jellyfin use |
| `TZ` | Container timezone (default: `America/Vancouver`) |

## Volume Notes

| Volume | Purpose |
|---|---|
| `${VOL_PATH:-/data}/lidarr/config` | Application configuration and database |
| `${LIDARR_MEDIA:-/data/media}` → `/media` | Shared media root: downloads in `/media/downloads`, library in `/media/music` |

## Network Notes

Requires an external `proxy` network. Create it once with:

```bash
docker network create proxy
```

## Docker Run

```bash
docker run -d \
  --name=lidarr \
  -e PUID=1000 \
  -e PGID=1000 \
  -e UMASK=002 \
  -e TZ=America/Vancouver \
  -p 8686:8686 \
  -v ${VOL_PATH:-/data}/lidarr/config:/config \
  -v ${LIDARR_MEDIA:-/data/media}:/media \
  --network proxy \
  --restart unless-stopped \
  ghcr.io/hotio/lidarr:release
```

## Additional Notes / Gotchas

- **One shared media folder.** qBittorrent, Sonarr, Radarr, Lidarr and Jellyfin all use `/data/media` on the host, mounted at `/media`, so a download has the same path in every container: no Remote Path Mapping needed, and imports can use hardlinks. Enable **Settings → Media Management → Use Hardlinks instead of Copy**.
- **Layout:** `/data/media/downloads/prowlarr` (qBittorrent category `prowlarr`), `/data/media/music` (Lidarr root, Jellyfin's `/music` library).
- In the qBittorrent download client settings, set **Category** to `prowlarr`.
- **Older missing items aren't searched on their own.** Lidarr mostly waits for new uploads after the first search. Use **Wanted → Missing** to search the backlog. Do it in batches, because each search uses up indexer queries.
- **A whole album ripped as one FLAC/APE file can't be imported.** Remove it with **Blocklist** ticked and search again, or split it first.
- **Thin search results?** An indexer that has reached its **Query Limit** in Prowlarr is skipped without a warning. Check Prowlarr's **History** first.
- **Copy files into `/data/media` without changing ownership.** Plain `rsync -a` run as root can carry root ownership over and break imports. Use `rsync -rtv --no-owner --no-group SOURCE/ /data/media/` as user `1000`.
- **Notifications:** ntfy is built in under **Settings → Connect**. Useful events are grab, import/upgrade, health issue, manual interaction required and application update.
- **API access:** send the key from **Settings → General** in an `X-Api-Key` header, and never commit it: `curl -s -H "X-Api-Key: YOUR_API_KEY" http://localhost:8686/api/v1/health`

### Tubifarry plugin (download from YouTube)

[Tubifarry](https://github.com/TypNull/Tubifarry) lets Lidarr search Spotify's catalog and download the audio from YouTube (it can also use Soulseek via slskd). Lidarr then tags and imports the albums like any other download.

1. Back up `${VOL_PATH:-/data}/lidarr/config`. The plugins image is a pre-release branch of Lidarr.
2. Set `LIDARR_IMAGE=ghcr.io/hotio/lidarr:pr-plugins` (in Dockhand or `sample.env`) and redeploy.
3. In Lidarr, go to **System → Plugins**, install `https://github.com/TypNull/Tubifarry` and restart Lidarr when asked.
4. **Settings → Indexers → Add**, then choose **Tubifarry** (under **Other**, at the bottom of the list).
5. **Settings → Download Clients → Add**, then choose the Tubifarry YouTube client and set its download path to `/media/downloads/tubifarry` so it stays on the shared media disk.

- Check the Tubifarry release notes for the minimum Lidarr version it needs.
- YouTube audio is lossy at the source. Converting it to FLAC changes the format only; it adds no detail.
- To go back, set `LIDARR_IMAGE` to `ghcr.io/hotio/lidarr:release` again. If the config won't load, restore the backup, since the plugins branch may have upgraded the database.

## Dockhand Stack, Deploy from Git

- **Cookbooks Repository**
- **stackname:** lidarr_dev
- **Compose file path:** lidarr_dev/compose.yaml
- **Additional env file (optional):** lidarr_dev/sample.env

Load `lidarr_dev/sample.env` into the Environment variables in Dockhand, then create the Stack.

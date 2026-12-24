# arrStack

## Overview

Bazarr, Jellyseerr, Lidarr, Prowlarr (with FlareSolverr), Radarr and Sonarr grouped into one stack for easier maintenance. The services are the same as in the individual stacks, with the same variables, ports and data folders. Use either this stack or the individual ones on a host, **never both at once**.

## Project Details

| App | Purpose | Reverse Proxy Port | Setup guide |
|---|---|---|---|
| [Bazarr](https://www.bazarr.media/) | Subtitles | `6767` | [bazarr](../bazarr/README.md) |
| [Jellyseerr](https://github.com/seerr-team/seerr) | Media requests | `5055` | [jellyseerr](../jellyseerr/README.md) |
| [Lidarr](https://lidarr.audio/) | Music | `8686` | [lidarr](../lidarr/README.md) |
| [Prowlarr](https://prowlarr.com/) | Indexers | `9696` | [prowlarr](../prowlarr/README.md) |
| [Radarr](https://radarr.video/) | Movies | `7878` | [radarr](../radarr/README.md) |
| [Sonarr](https://sonarr.tv/) | TV shows | `8989` | [sonarr](../sonarr/README.md) |

qBittorrent and Jellyfin are not included. Run them from their own stacks on the same `proxy` network.

## Getting Started

### New install

1. Create the shared media folder. The media apps run as user `1000` and can't write to it if it's owned by root:

   ```bash
   sudo mkdir -p /data/media/{downloads/prowlarr,movies,shows,music,books}
   sudo chown -R 1000:1000 /data/media
   sudo chmod -R u+rwX,g+rwX /data/media
   ```

2. Start the stack: `docker compose up -d`
3. Set up the apps in this order, following the guides linked above: Prowlarr, then Radarr, Sonarr and Lidarr, then Bazarr and Jellyseerr.

### Moving from the individual stacks

Settings and databases carry over, because the data folders are the same.

1. Back up the `config` folders listed under Volume Notes.
2. Copy any values you changed (`VOL_PATH`, images, ports, `*_MEDIA`) into this stack's environment. The variable names are the same.
3. Stop and remove all six individual stacks, **keeping their data folders**. Two copies of an app on one database can corrupt it.
4. Start this stack and check each app.

The apps still reach each other by the same names (`http://sonarr:8989` and so on), so their connections keep working. NPM hosts that use those names or the host ports also keep working. Hosts that point at a full container name such as `sonarr-sonarr-1` need updating.

## Environment Variable Notes

    VOL_PATH – base path for app config (default /data)
    TZ – timezone (default America/Vancouver)
    <APP>_IMAGE – container image
    <APP>_RESTART – restart policy (default unless-stopped)
    <APP>_PORT – published web UI port
    BAZARR_MEDIA, LIDARR_MEDIA, RADARR_MEDIA, SONARR_MEDIA – parent of the shared media folder; /media is appended, so /data means /data/media. Keep all four the same
    FLARESOLVERR_LOG_LEVEL – use debug when troubleshooting

## Volume Notes

    /data/bazarr/config – Bazarr settings and database (back this up)
    /data/jellyseerr/config – Jellyseerr settings and database (back this up)
    /data/lidarr/config – Lidarr settings and database (back this up)
    /data/prowlarr/config – Prowlarr settings and database (back this up)
    /data/radarr/config – Radarr settings and database (back this up)
    /data/sonarr/config – Sonarr settings and database (back this up)
    /data/media – shared media library and downloads, mounted at /media

## Network Notes

Requires proxy network. FlareSolverr joins `internal` only, and Prowlarr reaches it at `http://flaresolverr:8191/`.

## Docker Run

Use `compose.yaml` for the group. For a single app, see the `docker run` example in its own README.

## Additional Notes / Gotchas

- **Update one app** without touching the rest: `docker compose pull sonarr && docker compose up -d sonarr`
- **Stopping the stack stops all six apps.** To restart one, use `docker compose restart sonarr`.
- **Keep the copies in sync.** A change to an individual stack's `compose.yaml` doesn't reach this one; make it in both places.
- **Stack name must be lowercase.** Compose doesn't allow capitals in project names, so use `arrstack` in Dockhand even though the folder is `arrStack`.

### Running tips

- **Older missing items aren't searched on their own.** Sonarr, Radarr and Lidarr mostly wait for new uploads after the first search. Use **Wanted → Missing** to search the backlog. Do it in batches, because each search uses up indexer queries.
- **Requested movies may just be waiting.** If a movie's **Minimum Availability** is `Released`, Radarr doesn't search for it until then.
- **Indexer limits fail quietly.** Once an indexer reaches its **Query Limit** in Prowlarr, searches skip it. If results look thin, check Prowlarr's **History** and the indexer's limits first. Test searches count too.
- **Use Prowlarr tags to control which app gets which indexer.** For example, tag Lidarr and your music indexers `music`. An app with tags only receives indexers that share one, so keep slow indexers away from apps that don't need them.
- **Set a default language profile in Bazarr** (**Settings → Languages**) for both series and movies. Items without a profile get no subtitles. Existing items need it assigned with the mass editor.
- **Lidarr can't import a whole album ripped as one FLAC/APE file.** Remove it with **Blocklist** ticked and search again, or split it first.
- **Copy files into `/data/media` without changing ownership.** Plain `rsync -a` run as root can carry root ownership over and break imports. Use `rsync -rtv --no-owner --no-group SOURCE/ /data/media/` as user `1000`.
- **Unmonitor before re-encoding.** If you compress a file yourself, unmonitor it in Radarr or Sonarr first, or an upgrade may overwrite it.

### Notifications with ntfy

Sonarr, Radarr, Lidarr and Prowlarr have ntfy built in under **Settings → Connect** (**Settings → Notifications** in Prowlarr), and Jellyseerr has it under **Settings → Notifications**. Useful events are grab, import/upgrade, health issue, manual interaction required and application update.

Bazarr uses an Apprise URL instead: `ntfys://:TOKEN@ntfy.example.com/TOPIC`

### API access for scripts

Each app's API key is in its settings, usually under **General**. Treat keys like passwords and never commit them.

| App | API path | Authentication |
|---|---|---|
| Sonarr, Radarr | `/api/v3` | `X-Api-Key` header |
| Lidarr, Prowlarr | `/api/v1` | `X-Api-Key` header |
| Bazarr | `/api` | `X-API-KEY` header; writes are form-encoded, not JSON |
| Jellyseerr | `/api/v1` | `X-Api-Key` header; docs at `/api-docs` |

```bash
curl -s -H "X-Api-Key: YOUR_API_KEY" http://localhost:8989/api/v3/health
```

## Dockhand Stack, Deploy from Git

- **Cookbooks Repository**
- **stackname:** arrstack
- **Compose file path:** arrStack/compose.yaml
- **Additional env file (optional):** arrStack/sample.env

Load `arrStack/sample.env` into the Environment variables in Dockhand, then create the Stack.

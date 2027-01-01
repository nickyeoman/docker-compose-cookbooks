# n8n

## Overview

n8n (say "n-eight-n") automates work between apps. You connect steps in a
visual editor, and it runs them on a schedule or when something happens.

## Project Details

-   **Project Repository:** [github.com/n8n-io/n8n](https://github.com/n8n-io/n8n)
-   **Container Image:** [n8nio/n8n](https://hub.docker.com/r/n8nio/n8n)
-   **Compose Example:** [Install using Docker Compose](https://docs.n8n.io/deploy/host-n8n/install-options/install-using-docker-compose)
-   **Documentation:** [docs.n8n.io](https://docs.n8n.io/)
-   **Reverse Proxy Port:** `5678`

## Getting Started

1. Create the folders. n8n runs as user `1000` and can't start without them:
   ```bash
   sudo mkdir -p /data/n8n/data /data/n8n/files
   sudo chown -R 1000:1000 /data/n8n
   ```
2. Copy `sample.env` to `.env` and set your address:
   ```
   N8N_HOST=n8n.example.com
   N8N_PROTOCOL=https
   N8N_EDITOR_BASE_URL=https://n8n.example.com
   N8N_WEBHOOK_URL=https://n8n.example.com
   ```
3. Start the container: `docker compose up -d`
4. In Nginx Proxy Manager, add a proxy host → `n8n:5678` with scheme `http`,
   turn on **Websockets Support** and request an SSL certificate
5. Open your address and create the owner account right away, because the first
   visitor gets it

## Environment Variable Notes

    N8N_HOST / N8N_PROTOCOL – your domain, and https behind NPM
    N8N_EDITOR_BASE_URL – full public address
    N8N_WEBHOOK_URL – public address given to other services for webhooks
    N8N_PROXY_HOPS – number of proxies in front of n8n (default 1)
    N8N_SECURE_COOKIE – true (default) only allows signing in over HTTPS or
      on localhost
    N8N_UNVERIFIED_PACKAGES_ENABLED – true allows community nodes n8n hasn't
      checked (default false)
    N8N_RUNNERS_TASK_TIMEOUT – seconds a Code node may run (default 60)
    N8N_PORT – host port (default 5678)
    TZ – timezone, also used for schedules

## Volume Notes

    ${VOL_PATH}/n8n/data → /home/node/.n8n – database, and the key that unlocks
      your saved credentials. Back up the whole folder; without the key the
      credentials are lost
    ${VOL_PATH}/n8n/files → /files – the only folder workflows can read and
      write

## Network Notes

Requires proxy network.

## Docker Run

```bash
docker run -d \
  --name=n8n \
  --restart=unless-stopped \
  --network=proxy \
  -e TZ=America/Vancouver \
  -e GENERIC_TIMEZONE=America/Vancouver \
  -e N8N_HOST=n8n.example.com \
  -e N8N_PROTOCOL=https \
  -e N8N_EDITOR_BASE_URL=https://n8n.example.com \
  -e N8N_WEBHOOK_URL=https://n8n.example.com \
  -e N8N_PROXY_HOPS=1 \
  -e N8N_RESTRICT_FILE_ACCESS_TO=/files \
  -p 5678:5678 \
  -v /data/n8n/data:/home/node/.n8n \
  -v /data/n8n/files:/files \
  n8nio/n8n:latest
```

## Additional Notes / Gotchas

-   **Upgrading from version 2:** `latest` is now version 3, which removes old
    nodes such as Function, Cron and Read Binary File. While still on version
    2, open **Settings → Migration Report** and fix what it lists. Back up
    `data` before you upgrade. See the
    [list of changes](https://docs.n8n.io/changelog/v30-breaking-changes).
-   **Slack Trigger** workflows stop in version 3 until the Slack credential
    has its signing secret.
-   **Community nodes disappeared?** Version 3 stops loading unverified ones.
    Set `N8N_UNVERIFIED_PACKAGES_ENABLED=true` if you trust them.
-   **Blank or broken page behind a proxy:** version 3 blocks scripts added by
    a proxy, such as Cloudflare Rocket Loader. Turn those off.
-   **License:** n8n is free to run for your own use, but isn't fully open
    source. Registering for a free key unlocks a few extras and is optional.
-   **n8n Assistant isn't set up.** Its code sandbox needs a privileged
    container.

## Dockhand Stack, Deploy from Git

-   Cookbooks Repository
-   stackname: n8n
-   Compose file path: n8n/compose.yaml
-   Additional env file (optional): n8n/sample.env

Then "Load" n8n/sample.env into the Environment variables in dockhand.

Create the Stack

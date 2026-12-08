# Ntfy

## Overview

Ntfy (pronounced "notify") is a simple HTTP-based pub-sub notification service. With ntfy, you can send notifications to your phone or desktop via scripts from any computer, without having to sign up or pay any fees.

## Project Details

-   **Project Repository:** https://github.com/binwiederhier/ntfy
-   **Container Image:** [Docker Hub](https://hub.docker.com/r/binwiederhier/ntfy)
-   **Compose Example:** [Ntfy Docker Compose](https://github.com/binwiederhier/ntfy/blob/main/docker-compose.yml)
-   **Documentation:** [docs.ntfy.sh](https://docs.ntfy.sh/)
-   **Reverse Proxy Port:** `80`

## Getting Started

1. Copy `sample.env` to `.env` and set `NTFY_BASE_URL` to your https URL
2. In Nginx Proxy Manager, add a proxy host for the domain → `ntfy:80`,
   enable **Websockets Support**, and request an SSL certificate
3. Start the container: `docker compose up -d`
4. Create an admin user (prompts for a password):
   `docker exec -it ntfy-ntfy-1 ntfy user add --role=admin admin`
   (check the container name with `docker ps`)
5. Open `https://<your-domain>`, sign in, and subscribe to a topic
6. Test it:
   `curl -u admin:ChangeThisPassword -d "Hello" https://<your-domain>/test`

## Environment Variable Notes

    NTFY_BASE_URL – public https URL; must match the proxy host
      (attachments, web app and email links break otherwise)
    NTFY_UPSTREAM_BASE_URL – forwards poll requests to ntfy.sh so the
      iOS app gets instant notifications (message content is not sent);
      leave blank if you don't use iOS
    NTFY_AUTH_DEFAULT_ACCESS – access for anonymous users: deny-all
      (default, private), read-only, write-only, read-write
    NTFY_ENABLE_LOGIN – show login in the web app (default true)
    NTFY_ENABLE_SIGNUP – let anyone create an account (default false)
    NTFY_PORT – host port for direct access (default 8084)
    TZ – timezone for logs (default America/Vancouver)

Cache, auth and attachment paths and `NTFY_BEHIND_PROXY=true` are fixed
in the compose file. Anything else can go in `server.yml` (see Volume
Notes) or as `NTFY_*` env vars — see the
[config reference](https://docs.ntfy.sh/config/).

## Volume Notes

-   `${VOL_PATH:-/data}/ntfy/etc` → `/etc/ntfy` — optional `server.yml`
    config file; env vars override it
-   `${VOL_PATH:-/data}/ntfy/lib` → `/var/lib/ntfy` — `auth.db` (users,
    tokens, ACLs), `cache.db` (message history) and `attachments/`.
    Back this up; `auth.db` is the only thing you can't recreate

## Network Notes

Requires proxy network. NPM forwards to `ntfy:80`; subscriptions use
WebSockets/long-polling on the same port, so enable Websockets Support.

## Docker Run

```bash
docker run -d \
  --name=ntfy \
  --restart=unless-stopped \
  --network=proxy \
  -e NTFY_BASE_URL=https://ntfy.example.com \
  -e NTFY_UPSTREAM_BASE_URL=https://ntfy.sh \
  -e NTFY_BEHIND_PROXY=true \
  -e NTFY_CACHE_FILE=/var/lib/ntfy/cache.db \
  -e NTFY_AUTH_FILE=/var/lib/ntfy/auth.db \
  -e NTFY_ATTACHMENT_CACHE_DIR=/var/lib/ntfy/attachments \
  -e NTFY_AUTH_DEFAULT_ACCESS=deny-all \
  -e NTFY_ENABLE_LOGIN=true \
  -p 8084:80 \
  -v /data/ntfy/etc:/etc/ntfy \
  -v /data/ntfy/lib:/var/lib/ntfy \
  binwiederhier/ntfy:latest serve
```

## Additional Notes / Gotchas

-   Users are managed with the CLI, not the web UI:
    `ntfy user add|del|change-pass`, `ntfy access <user> <topic> rw`,
    `ntfy token add <user>` (tokens are best for scripts)
-   With `deny-all`, phone apps must be given the username/password
    (or token) for your server in their settings
-   Without `NTFY_CACHE_FILE`, messages are lost on restart and phones
    miss anything sent while offline — keep it set
-   The container only listens on port 80; there is no 8080 listener
-   Topic names are effectively passwords when access is open — pick
    unguessable names or keep `deny-all`
-   [Self-hosting docs](https://docs.ntfy.sh/install/) ·
    [Publishing examples](https://docs.ntfy.sh/publish/)

## Dockhand Stack, Deploy from Git

-   Cookbooks Repository
-   stackname: ntfy
-   Compose file path: ntfy/compose.yaml
-   Additional env file (optional): ntfy/sample.env

Then "Load" ntfy/sample.env into the Environment variables in dockhand.

Create the Stack

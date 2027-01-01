# OpenClaw

## Overview

OpenClaw is an open-source personal AI assistant. You talk to it from a web
page or chat apps such as Telegram and Discord, and it can use tools, run
commands and work with files. This stack runs its gateway, which holds your
chats, settings and keys.

## Project Details

-   **Project Repository:** [github.com/openclaw/openclaw](https://github.com/openclaw/openclaw)
-   **Container Image:** [ghcr.io/openclaw/openclaw](https://github.com/openclaw/openclaw/pkgs/container/openclaw)
-   **Compose Example:** [docker-compose.yml](https://github.com/openclaw/openclaw/blob/main/docker-compose.yml)
-   **Documentation:** [docs.openclaw.ai](https://docs.openclaw.ai/install/docker)
-   **Reverse Proxy Port:** `18789`

## Getting Started

1. Copy `sample.env` to `.env` and set `OPENCLAW_GATEWAY_TOKEN` to the output
   of `openssl rand -hex 32`
2. Create the folders and the starter config. OpenClaw runs as user 1000 and
   must own them:
   ```bash
   sudo mkdir -p /data/openclaw/{config,workspace,auth-secrets}
   sudo cp -n config/openclaw.json /data/openclaw/config/
   sudo chown -R 1000:1000 /data/openclaw
   ```
3. Edit `/data/openclaw/config/openclaw.json`: set `publicOrigin` to your
   address and `trustedProxies` to the `proxy` network's subnet
   (`docker network inspect proxy`)
4. Start the container: `docker compose up -d`
5. In Nginx Proxy Manager, add a proxy host → `openclaw:18789`, turn on
   **Websockets Support** and request an SSL certificate
6. Add your AI provider and its API key:
   ```bash
   docker compose exec openclaw openclaw configure
   ```
7. Open your address and sign in with the token. A new browser also needs one
   approval:
   ```bash
   docker compose exec openclaw openclaw devices list
   docker compose exec openclaw openclaw devices approve <requestId>
   ```
8. Check your setup:
   ```bash
   docker compose exec openclaw openclaw security audit
   ```

## Environment Variable Notes

    OPENCLAW_GATEWAY_TOKEN – sign-in secret for the web page and API
    OPENCLAW_IMAGE – extended-stable (default) or latest
    OPENCLAW_BIND / OPENCLAW_PORT – host address and port (default
      127.0.0.1 and 18789)
    TZ – timezone

## Volume Notes

    ${VOL_PATH}/openclaw/config → /home/node/.openclaw – openclaw.json, chats,
      databases and plugins
    ${VOL_PATH}/openclaw/workspace – the files the assistant works on
    ${VOL_PATH}/openclaw/auth-secrets – keys that unlock the saved logins

Back up all three together with the container stopped. They hold your API keys
and chats, so keep the backup private.

## Network Notes

Requires proxy network. The host port only listens on `127.0.0.1`. Nginx Proxy
Manager reaches the container through the `proxy` network.

## Docker Run

```bash
docker run -d \
  --name=openclaw \
  --restart=unless-stopped \
  --network=proxy \
  --init \
  --cap-drop=NET_RAW --cap-drop=NET_ADMIN \
  --security-opt=no-new-privileges:true \
  --add-host=host.docker.internal:host-gateway \
  -e TZ=America/Vancouver \
  -e OPENCLAW_DISABLE_BONJOUR=1 \
  -e OPENCLAW_GATEWAY_TOKEN=ChangeThisPassword \
  -p 127.0.0.1:18789:18789 \
  -v /data/openclaw/config:/home/node/.openclaw \
  -v /data/openclaw/workspace:/home/node/.openclaw/workspace \
  -v /data/openclaw/auth-secrets:/home/node/.config/openclaw \
  ghcr.io/openclaw/openclaw:extended-stable \
  node dist/index.js gateway --bind lan --port 18789
```

## Additional Notes / Gotchas

-   **Keep it private.** Anyone who gets in can run commands in the container
    and use your AI account. Put it behind a VPN such as `headscale`, or an NPM
    Access List, instead of the open internet.
-   **It can be tricked.** Web pages, emails and messages can contain
    instructions that the assistant follows. Only give it accounts and files
    you can afford to lose.
-   **One person or trusted group per install.** OpenClaw doesn't protect users
    of the same gateway from each other.
-   **No Docker socket.** OpenClaw can run its tools in separate sandbox
    containers, but that needs access to Docker, so this stack leaves it out.
-   **Local models:** use `http://host.docker.internal:11434` for Ollama on the
    host, or `http://ollama:11434` for the `ollama` stack.
-   **Updates:** back up first. OpenClaw upgrades its data on start and you
    can't go back without the backup. Pull the new image rather than running
    `openclaw update`. If it exits with code 78, see
    [upgrading](https://docs.openclaw.ai/install/docker#upgrading-container-images).
-   **Coming from `latest`:** `extended-stable` is an older version, so don't
    switch existing data to it. Set `OPENCLAW_IMAGE` to `latest` and stay there.

## Dockhand Stack, Deploy from Git

-   Cookbooks Repository
-   stackname: openclaw
-   Compose file path: openclaw/compose.yaml
-   Additional env file (optional): openclaw/sample.env

Then "Load" openclaw/sample.env into the Environment variables in dockhand.
Do steps 2 and 3 above on the server before the first deploy.

Create the Stack

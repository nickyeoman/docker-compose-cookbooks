# Pocket ID

## Overview

Pocket ID is a small OpenID Connect provider where users sign in with passkeys instead of passwords. Use it as single sign-on for any app that supports OIDC. This stack runs a single instance with SQLite, upstream's recommended default.

## Project Details

- **Project Repository:** [pocket-id/pocket-id](https://github.com/pocket-id/pocket-id)
- **Container Image:** [ghcr.io/pocket-id/pocket-id](https://github.com/pocket-id/pocket-id/pkgs/container/pocket-id)
- **Compose Example:** [docker-compose.yml](https://github.com/pocket-id/pocket-id/blob/main/docker-compose.yml)
- **Documentation:** [pocket-id.org/docs](https://pocket-id.org/docs/introduction)
- **Reverse Proxy Port:** `1411`

## Getting Started

1. Create the folders. The container runs as user `65532` and can't write to root-owned ones:

   ```bash
   mkdir -p /data/pocket-id /var/cache/pocket-id
   chown 65532:65532 /data/pocket-id /var/cache/pocket-id
   ```

2. Set `POCKET_ID_URL` to the final HTTPS address and `POCKET_ID_ENCRYPTION_KEY` to the output of `openssl rand -base64 32`. Save a copy of the key in your password manager.
3. Set `POCKET_ID_TRUST_PROXY` to the proxy network's subnet:

   ```bash
   docker network inspect proxy -f '{{range .IPAM.Config}}{{.Subnet}} {{end}}'
   ```

4. In NPM, create a proxy host for the domain → `http://pocket-id:1411`, with an SSL certificate and **Force SSL** on.
5. Start the container: `docker compose up -d`
6. Open your `POCKET_ID_URL` **right away** and create the admin account. There is no default login: the first visitor becomes the admin.
7. Add a passkey, then a second one on another device as a backup.

## Environment Variable Notes

    POCKET_ID_URL – public HTTPS address, no path; passkeys and connected apps are tied to it
    POCKET_ID_PREVIOUS_URL – optional; the old HTTPS address while moving to a new domain (v3.6.0 or later)
    POCKET_ID_ENCRYPTION_KEY – protects signing keys and stored secrets; at least 16 characters
    POCKET_ID_TRUST_PROXY – IP or subnet of the reverse proxy, for real client IPs; never set it to true
    POCKET_ID_ANALYTICS_DISABLED – upstream defaults to false, this stack turns the daily heartbeat off
    POCKET_ID_LOG_LEVEL – debug, info, warn or error
    MAXMIND_LICENSE_KEY – optional; shows sign-in locations in the audit log

Email (SMTP), LDAP and sign-up are set under **Administration → Configuration**. They also have [environment variables](https://pocket-id.org/docs/configuration/environment-variables); setting one locks it in the UI.

## Volume Notes

    /data/pocket-id – SQLite databases and uploads (back this up, together with the encryption key)
    /var/cache/pocket-id – files Pocket ID can download or render again; no backup needed

Keep `/data/pocket-id` on a local disk. SQLite can be corrupted on NFS or SMB.

## Network Notes

Requires proxy network.

The published port isn't needed behind NPM. To keep it off the LAN, set `POCKET_ID_PORT=127.0.0.1:1411`.

## Docker Run

```bash
docker run -d \
  --name=pocket-id \
  -e APP_URL=https://id.example.com \
  -e ENCRYPTION_KEY=ChangeThisPassword \
  -e TRUST_PROXY=false \
  -e ANALYTICS_DISABLED=true \
  -p 1411:1411 \
  -v /data/pocket-id:/app/data \
  -v /var/cache/pocket-id:/app/cache \
  --read-only \
  --tmpfs /tmp \
  --network proxy \
  --restart unless-stopped \
  ghcr.io/pocket-id/pocket-id:v3
```

## Additional Notes / Gotchas

- **Change the encryption key before the first start.** Pocket ID starts with the `ChangeThisPassword` default without complaint. Swapping the key afterwards stops it from starting; use the [`encryption-key-rotate`](https://pocket-id.org/docs/reference/cli) command instead. If the key is lost, the data can't be recovered.
- **Pick the hostname carefully.** Passkeys are tied to it. From v3.6.0 you can [move to a new domain](https://pocket-id.org/docs/setup/backups#move-to-a-new-domain): set `POCKET_ID_URL` to the new address and `POCKET_ID_PREVIOUS_URL` to the old one, and keep the old domain pointed at Pocket ID until everyone has made a new passkey. Connected apps need the new address too.
- **Locked out?** Create a one-hour login link, then add a new passkey within 10 minutes: `docker compose exec pocket-id /app/pocket-id one-time-access-token USERNAME`
- **Backup without downtime:** `docker compose run --rm -T pocket-id /app/pocket-id export --path - > pocket-id-export.zip`. The ZIP is not encrypted. If you copy the data folder instead, stop the container first.
- **New clients let nobody in** until you choose who can sign in on the client's **Access** tab.
- **Apps without OIDC** need an auth proxy in front. The `tinyauth` stack can use Pocket ID as its login; see [the guide](https://pocket-id.org/docs/guides/proxy-services).
- **Optional: limit the admin API to your LAN.** Add this to the NPM proxy host's **Advanced** tab. It doesn't help behind Cloudflare Tunnel or a second proxy, where every request looks local.

  ```nginx
  location /api/admin/ {
    allow 192.168.0.0/16;
    allow 10.0.0.0/8;
    deny all;
    include conf.d/include/proxy.conf;
  }
  ```

- **Upgrading from v2?** Read the [v3 upgrade guide](https://pocket-id.org/docs/setup/upgrade-to-v3) first.

## Dockhand Stack, Deploy from Git

- **Cookbooks Repository**
- **stackname:** pocket-id
- **Compose file path:** pocket-id/compose.yaml
- **Additional env file (optional):** pocket-id/sample.env

Load `pocket-id/sample.env` into the Environment variables in Dockhand, then create the Stack.

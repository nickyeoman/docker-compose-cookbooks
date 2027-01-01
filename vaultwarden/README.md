# Vaultwarden

## Overview

Vaultwarden is a lightweight, Bitwarden-compatible password manager
server written in Rust. It works with the official Bitwarden browser
extensions and mobile apps.

## Project Details

-   **Project Repository:** [github.com/dani-garcia/vaultwarden](https://github.com/dani-garcia/vaultwarden)
-   **Container Image:** [Docker Hub](https://hub.docker.com/r/vaultwarden/server)
-   **Documentation:** [Vaultwarden Wiki](https://github.com/dani-garcia/vaultwarden/wiki)
-   **Reverse Proxy Port:** `80`

## Getting Started

1. Generate an admin token hash:
   `docker run --rm -it vaultwarden/server /vaultwarden hash`
2. Copy `sample.env` to `.env`, set `VAULT_DOMAIN` to your https URL and
   paste the hash into `VAULT_ADMIN_TOKEN`, writing every `$` as `$$`
3. In Nginx Proxy Manager, add a proxy host for the domain → `vaultwarden:80`,
   enable **Websockets Support**, and request an SSL certificate
4. Start the container: `docker compose up -d`
5. Open `https://<your-domain>/admin`, sign in with the password you
   hashed, and invite your users (signups are disabled by default)

## Environment Variable Notes

    VAULT_DOMAIN – public https base URL; must match the proxy host
      exactly (wrong value breaks attachments, WebAuthn and invites)
    VAULT_SIGNUPS_ALLOWED – open registration (default false)
    VAULT_INVITATIONS_ALLOWED – let the admin/orgs invite users
      (default true)
    VAULT_SHOW_PASSWORD_HINT – show hints on the login page when SMTP
      is not configured (default false; leaks hints to anyone)
    VAULT_ADMIN_TOKEN – Argon2 hash for the /admin page; plain text
      still works but logs a warning. Comment out to disable /admin
    VAULT_LOG_LEVEL – trace|debug|info|warn|error|off (default warn)
    SMTP_* – optional mail settings for invitations, 2FA email and
      password hints. Needs at least SMTP_HOST and SMTP_FROM; leave
      unused ones unset, since empty values stop the container starting
    VAULT_PORT – host port for the web UI (default 8083)

See the [wiki](https://github.com/dani-garcia/vaultwarden/wiki) for
the full configuration reference.

## Volume Notes

-   `/data` — stored at `${VOL_PATH:-/data}/vaultwarden` on the host.
    This is the entire vault; back it up. Contents:
    -   `db.sqlite3` (+ `-wal`/`-shm`) — the database. Back up with
        `sqlite3 db.sqlite3 ".backup backup.sqlite3"` (or stop the
        container first) — copying a live file can corrupt it. Without
        `sqlite3` on the host, use the built-in command:
        `docker compose exec vaultwarden /vaultwarden backup`
    -   `attachments/`, `sends/` — file attachments and Send files
    -   `rsa_key*` — token signing keys; losing them logs everyone out
    -   `config.json` — settings saved from the admin page; these
        **override** environment variables
    -   `icon_cache/` — safe to skip

## Network Notes

Requires proxy network. NPM forwards to `vaultwarden:80`; WebSockets
(live sync) run on the same port and need Websockets Support enabled.

## Docker Run

```bash
docker run -d \
  --name=vaultwarden \
  --restart=unless-stopped \
  --network=proxy \
  -e DOMAIN=https://vault.example.com \
  -e SIGNUPS_ALLOWED=false \
  -e 'ADMIN_TOKEN=$argon2id$v=19$m=65540,t=3,p=4$ChangeThisPassword' \
  -p 8083:80 \
  -v /data/vaultwarden:/data \
  vaultwarden/server:latest
```

Use single quotes around the hash on the command line (no `$$` escaping).

## Additional Notes / Gotchas

-   Bitwarden clients refuse to connect over plain http (except to
    localhost) — serve it through the reverse proxy with TLS.
-   `$` in the admin hash must be `$$` in `.env`/compose/Dockhand,
    otherwise Compose interpolates it and login silently fails.
-   Settings saved in the admin page go to `/data/config.json` and win
    over env vars — if an env change seems ignored, check there.
-   Keep the server and apps up to date together. Clients 2026.12.0 and
    newer need Vaultwarden 1.38.0 or later, and accounts created on
    1.38.0 don't work with clients older than 2026.10.1.
-   Invalid settings stop the container from starting (since 1.37.5).
    If it keeps restarting, check `docker compose logs vaultwarden`.
-   WebSocket notifications are served on the main port since
    Vaultwarden 1.29; no separate port 3012 proxying is needed.
-   [Disable registration of new users](https://github.com/dani-garcia/vaultwarden/wiki/Disable-registration-of-new-users)
-   [SMTP configuration](https://github.com/dani-garcia/vaultwarden/wiki/SMTP-configuration)
-   [Enabling admin page / hashing](https://github.com/dani-garcia/vaultwarden/wiki/Enabling-admin-page)

## Dockhand Stack, Deploy from Git

-   Cookbooks Repository
-   stackname: vaultwarden
-   Compose file path: vaultwarden/compose.yaml
-   Additional env file (optional): vaultwarden/sample.env

Then "Load" vaultwarden/sample.env into the Environment variables in dockhand.

Create the Stack

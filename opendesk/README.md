# opendesk

## Overview

opendesk is an open-source AI helpdesk: a shared inbox for email and live chat, with an AI assistant (Ollie) that drafts replies. This stack runs the app, the realtime gateway and Postgres (pgvector) behind Nginx Proxy Manager instead of the bundled Caddy.

## Project Details

- **Project Repository:** [useopendesk/opendesk](https://github.com/useopendesk/opendesk)
- **Container Image:** [ghcr.io/useopendesk/opendesk](https://github.com/useopendesk/opendesk/pkgs/container/opendesk), [ghcr.io/useopendesk/realtime](https://github.com/useopendesk/opendesk/pkgs/container/realtime)
- **Compose Example:** [docker-compose.yml](https://github.com/useopendesk/opendesk/releases/latest/download/docker-compose.yml), [compose.external-proxy.yml](https://github.com/useopendesk/opendesk/releases/latest/download/compose.external-proxy.yml)
- **Documentation:** [docs.opendesk.sh](https://docs.opendesk.sh/self-hosting/)
- **Reverse Proxy Port:** `8080` (app), `4000` (`/socket` → realtime)

## Getting Started

1. Generate each secret with `openssl rand -hex 32` and set `AUTH_SECRET`, `CREDENTIALS_KEY`, `SECRET_KEY_BASE`, `NATS_TOKEN`, `INBOUND_SECRET` and `OPENDESK_DB_PASSWORD`.
2. Set `OPENDESK_DOMAIN`, `OPENDESK_URL` and `OPENDESK_GATEWAY_URL` to your public domain.
3. In NPM, create a proxy host for the domain → `opendesk:8080` with **Websockets Support** on, and add a custom location `/socket` → `opendesk-realtime:4000`.
4. Start the stack: `docker compose up -d`
5. Open `OPENDESK_URL` and sign up. The first account becomes the workspace owner; then set `SIGNUP_ENABLED=false`.

## Environment Variable Notes

    OPENDESK_URL – public https URL; used for API/APP/CORS/realtime origin checks
    OPENDESK_GATEWAY_URL – public websocket URL, OPENDESK_URL with wss:// and /socket
    OPENDESK_DOMAIN – bare hostname (realtime PHX_HOST)
    TRUSTED_PROXY_HOPS – proxies in front that append X-Forwarded-For (1 for NPM, 2 with Cloudflare too)
    CREDENTIALS_KEY – 32 bytes hex; encrypts stored mailbox credentials. Losing it makes them unreadable
    AUTH_SECRET / SECRET_KEY_BASE / NATS_TOKEN / INBOUND_SECRET – random secrets, shared between app and realtime where used
    MAIL_DRIVER – log (default, mail printed to logs), smtp or ses
    COLLAB_MICROSOFT_CLIENT_ID / COLLAB_MICROSOFT_CLIENT_SECRET – optional Microsoft app for connecting Hotmail/Outlook.com/Microsoft 365 mail accounts
    AI_PROVIDER / ANTHROPIC_API_KEY / OPENAI_API_KEY / AI_MODEL – optional AI; no key turns it off

Many more options (Google/Microsoft/GitHub sign-in, S3 storage, integrations) are in the [configuration reference](https://docs.opendesk.sh/self-hosting/configuration/); add them to `environment` as needed.

## Volume Notes

    /data/opendesk/data – attachments, raw email and embedded NATS data (back this up)
    /data/opendesk/db – Postgres data (back this up)

Also back up your env (it holds the only copy of `CREDENTIALS_KEY`).

## Network Notes

Requires proxy network. `opendesk` and `opendesk-realtime` join `proxy` and `internal`; Postgres joins `internal` only. The realtime gateway reaches the app's embedded NATS at `opendesk:4222` on `internal`.

## Docker Run

opendesk needs three containers (app, realtime, Postgres), so use `compose.yaml`. Upstream's installer is the alternative to this stack:

```bash
curl -fsSL https://opendesk.sh/install.sh | sh -s -- --domain desk.example.com --proxy external
```

## Additional Notes / Gotchas

- **Secrets must be real.** `ChangeThisPassword` is only a placeholder; production refuses dev secrets and `CREDENTIALS_KEY` must be 64 hex chars.
- **Set the DB password before the first start.** Postgres creates the user only on first init.
- **Two routes on one domain.** `/socket` must go to realtime (websockets), everything else to the app.
- **Bind mount permissions.** The app runs as UID 65532, so its data directory must be writable by it: `sudo chown -R 65532:65532 /data/opendesk/data`. Leave `/data/opendesk/db` alone; Postgres sets its own ownership.
- **Env changes need `up -d`.** `docker compose restart` keeps the old environment; run `docker compose up -d` again after editing it.
- **Testing without a reverse proxy.** The published ports work over plain HTTP on a trusted network. Point the URLs at the host and realtime port directly, and trust no proxy hops:

  ```env
  OPENDESK_DOMAIN=desk.example.com
  OPENDESK_URL=http://desk.example.com:8080
  OPENDESK_GATEWAY_URL=ws://desk.example.com:4000/socket
  TRUSTED_PROXY_HOPS=0
  ```

  The compose file still expects the external `proxy` network to exist (`docker network create proxy`).
- **Hotmail / Outlook.com accounts.** Register an app in [Microsoft Entra](https://entra.microsoft.com) for "any organizational directory and personal Microsoft accounts", with:
  - Web redirect URI: `https://<your-domain>/v1/collab/accounts/oauth/microsoft/callback`
  - Microsoft Graph delegated permissions: `Mail.ReadWrite`, `Mail.Send`, `User.Read`, `MailboxSettings.ReadWrite`, `offline_access`

  Put its client ID and secret value in `COLLAB_MICROSOFT_CLIENT_ID` / `COLLAB_MICROSOFT_CLIENT_SECRET`. To also connect support mailboxes with it, add the redirect URI `https://<your-domain>/v1/mailboxes/oauth/microsoft/callback`.
- **Email design via the API.** The layout in Settings > Email design can be kept in a file and restored with an API key that has `settings:write`. Get the brand ID from `GET /v1/brands`, then:

  ```bash
  curl -X PUT "https://desk.example.com/v1/email-templates/BRAND_ID/layout" \
    -H "Authorization: Bearer $OPENDESK_API_KEY" \
    -H "Content-Type: application/json" \
    -d @layout.json
  ```

  `layout.json` holds `body_html` and `options`. Useful template variables in `body_html`: `{{ content }}`, `{{ signature }}`, `{{ history }}`, `{{ mailbox.name }}`, `{{ mailbox.email }}`, `{{ ticket.number }}`, `{{ ticket.subject }}`. Filters and conditionals also work, e.g. `{{ mailbox.name | default: "Support" }}` and `{% if ticket.number %}…{% endif %}`.
- Upstream's hardening (`read_only`, `cap_drop`, `no-new-privileges`) and optional profiles (S3/RustFS, inbound SMTP on port 25, Ollama) are left out; see the upstream compose file.
- Pin `OPENDESK_VERSION` to a release tag rather than `latest` for predictable upgrades.

## Dockhand Stack, Deploy from Git

- **Cookbooks Repository**
- **stackname:** opendesk
- **Compose file path:** opendesk/compose.yaml
- **Additional env file (optional):** opendesk/sample.env

Load `opendesk/sample.env` into the Environment variables in Dockhand, then create the Stack.

# LubeLogger

## Overview

LubeLogger is a self-hosted vehicle maintenance and fuel log: service and
repair records, fuel mileage, reminders, taxes, notes and receipts for
each vehicle, with charts and CSV import/export.

## Project Details

-   **Project Repository:** [github.com/hargata/lubelog](https://github.com/hargata/lubelog)
-   **Container Image:** [ghcr.io/hargata/lubelogger](https://github.com/hargata/lubelog/pkgs/container/lubelogger)
-   **Documentation:** [docs.lubelogger.com](https://docs.lubelogger.com/)
-   **Reverse Proxy Port:** `8080`

## Getting Started

1. Copy `sample.env` to `.env`; set `LUBELOGGER_LOCALE` and
   `LUBELOGGER_DOMAIN`
2. In Nginx Proxy Manager, add a proxy host → `lubelogger:8080` and
   request an SSL certificate
3. Start the container: `docker compose up -d`
4. Open `https://<your-domain>`. **Authentication is off by default**:
   go to Settings, enable authentication and create the root user before
   exposing it

## Environment Variable Notes

    LUBELOGGER_LOCALE – sets LC_ALL/LANG; controls number, currency and
      date formats (default en_US.UTF-8; en_CA.UTF-8 for Canada)
    LUBELOGGER_DOMAIN – public URL used in email links
    LUBELOGGER_SMTP_* – optional mail for reminders and password resets
    LUBELOGGER_PORT – host port for direct access (default 8091)

Most settings (authentication, OIDC, registration, reminders) are
managed in the web UI; upstream no longer recommends env vars for them.
See [environment variables](https://docs.lubelogger.com/Advanced/Environment%20Variables).

## Volume Notes

    ${VOL_PATH}/lubelogger/data → /App/data – database, documents,
      images and settings. Back it up (Settings also has a backup export)
    ${VOL_PATH}/lubelogger/keys – ASP.NET data-protection keys; keeps
      logins valid across restarts

## Network Notes

Requires proxy network.

## Docker Run

```bash
docker run -d \
  --name=lubelogger \
  --restart=unless-stopped \
  --network=proxy \
  -e LC_ALL=en_US.UTF-8 \
  -e LANG=en_US.UTF-8 \
  -p 8091:8080 \
  -v /data/lubelogger/data:/App/data \
  -v /data/lubelogger/keys:/root/.aspnet/DataProtection-Keys \
  ghcr.io/hargata/lubelogger:latest
```

## Additional Notes / Gotchas

-   Until you enable authentication in Settings, anyone who reaches the
    page has full access — enable it before adding the NPM host, or put
    it behind an Access List / `tinyauth`.
-   **Keep it updated.** 1.7.6 fixes a critical hole where an uploaded file
    could run code in another user's browser, and others that let users see
    or change each other's records.
-   **Attachments:** only allowed file types can be uploaded. If one is
    refused, add its extension in the Server Settings Configurator.
-   Changing the locale later changes how existing numbers display, not
    the stored values.
-   For OIDC (e.g. `authentik`) the redirect URL must be
    `https://<your-domain>/Login/RemoteAuth`.
-   LubeLogger can use Postgres instead of its built-in storage
    (`POSTGRES_CONNECTION`); this stack keeps the simpler default.

## Dockhand Stack, Deploy from Git

-   Cookbooks Repository
-   stackname: lubelogger
-   Compose file path: lubelogger/compose.yaml
-   Additional env file (optional): lubelogger/sample.env

Then "Load" lubelogger/sample.env into the Environment variables in dockhand.

Create the Stack

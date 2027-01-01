# Mailpit

## Overview

Mailpit catches email from your apps while you test them. It accepts
everything over SMTP, shows it in a web page, and never delivers it to
anyone. It replaces MailHog, which is no longer maintained.

## Project Details

-   **Project Repository:** [github.com/axllent/mailpit](https://github.com/axllent/mailpit)
-   **Container Image:** [axllent/mailpit](https://hub.docker.com/r/axllent/mailpit)
-   **Compose Example:** [Docker images](https://mailpit.axllent.org/docs/install/docker/)
-   **Documentation:** [mailpit.axllent.org](https://mailpit.axllent.org/docs/)
-   **Reverse Proxy Port:** `8025`

## Getting Started

1. Copy `sample.env` to `.env` and set `MAILPIT_UI_PASSWORD`
2. Start the container: `docker compose up -d`
3. Open `http://<host>:8025` and sign in
4. Optional: in Nginx Proxy Manager, add a proxy host → `mailpit:8025` with
   **Websockets Support** on, so new mail shows up by itself
5. Point your app at Mailpit:

    | Setting | App in a container | App on the host |
    |---|---|---|
    | SMTP host | `mailpit` | `127.0.0.1` |
    | SMTP port | `1025` | `1025` |
    | Encryption | none | none |
    | Username and password | anything or blank | anything or blank |

    An app in a container must be on the `proxy` network.

## Environment Variable Notes

    MAILPIT_UI_USER / MAILPIT_UI_PASSWORD – login for the web UI and API
    MAILPIT_PORT – host port for the web UI (default 8025)
    MAILPIT_SMTP_BIND / MAILPIT_SMTP_PORT – host address and port for SMTP
      (default 127.0.0.1 and 1025)
    MAILPIT_MAX_MESSAGES / MAILPIT_MAX_AGE – how much mail to keep
      (default 5000 messages and 30 days)
    TZ – timezone

More options are in the
[runtime options](https://mailpit.axllent.org/docs/configuration/runtime-options/).

## Volume Notes

    ${VOL_PATH}/mailpit/data → /data – SQLite database with the caught mail

It's test mail, so it usually doesn't need a backup. Keep it on a local disk,
not NFS or Samba.

## Network Notes

Requires proxy network. SMTP is unencrypted and takes mail from anyone who can
reach it, so the host port only listens on `127.0.0.1` by default.

## Docker Run

```bash
docker run -d \
  --name=mailpit \
  --restart=unless-stopped \
  --network=proxy \
  -e TZ=America/Vancouver \
  -e MP_DATABASE=/data/mailpit.db \
  -e MP_MAX_MESSAGES=5000 \
  -e MP_MAX_AGE=30d \
  -e MP_UI_AUTH=admin:ChangeThisPassword \
  -e MP_SMTP_AUTH_ACCEPT_ANY=1 \
  -e MP_SMTP_AUTH_ALLOW_INSECURE=1 \
  -p 8025:8025 \
  -p 127.0.0.1:1025:1025 \
  -v /data/mailpit/data:/data \
  axllent/mailpit:latest
```

## Additional Notes / Gotchas

-   **Not a mail server.** Mail sent here never reaches a real inbox. Don't
    leave a live app pointed at it.
-   **Caught mail can be sensitive,** such as password reset links. Anyone with
    the login can read all of it.
-   **Moving from MailHog:** the ports are the same, so change the SMTP host
    from `mailhog` to `mailpit`. Old messages don't carry over.
-   **Keep it updated.** Recent releases fix several security holes.

## Dockhand Stack, Deploy from Git

-   Cookbooks Repository
-   stackname: mailpit
-   Compose file path: mailpit/compose.yaml
-   Additional env file (optional): mailpit/sample.env

Then "Load" mailpit/sample.env into the Environment variables in dockhand.

Create the Stack

# Firefly III

## Overview

Firefly III is a self-hosted personal finance manager: accounts, budgets,
categories, bills, recurring transactions, rules and reports. This stack
follows the official layout: Firefly III, its data importer (CSV and bank
connections), a cron container for daily jobs, and MariaDB.

## Project Details

-   **Project Repository:** [github.com/firefly-iii/firefly-iii](https://github.com/firefly-iii/firefly-iii)
-   **Container Image:** [fireflyiii/core](https://hub.docker.com/r/fireflyiii/core), [fireflyiii/data-importer](https://hub.docker.com/r/fireflyiii/data-importer)
-   **Compose Example:** [firefly-iii/docker](https://github.com/firefly-iii/docker)
-   **Documentation:** [docs.firefly-iii.org](https://docs.firefly-iii.org/)
-   **Reverse Proxy Port:** `8080` (both Firefly and the importer)

## Getting Started

1. Copy `sample.env` to `.env`. Set `FIREFLY_APP_URL`, the database
   password, and generate **exactly 32 characters** for both
   `FIREFLY_APP_KEY` and `FIREFLY_CRON_TOKEN`:
   ```bash
   head /dev/urandom | LC_ALL=C tr -dc 'A-Za-z0-9' | head -c 32; echo
   ```
   The placeholder is the wrong length, so Firefly won't start until
   you replace it
2. In Nginx Proxy Manager, add proxy hosts with SSL:
   `firefly.<domain>` → `firefly:8080` and `importer.<domain>` →
   `firefly-importer:8080`. Protect the importer with an Access List or
   `tinyauth` — it has no login of its own
3. Start the stack: `docker compose up -d`
4. Open `https://firefly.<domain>` and register — the first account is
   the admin. Registration then closes automatically
5. For the importer: in Firefly create a Personal Access Token (Options →
   Profile → OAuth), put it in `FIREFLY_IMPORTER_ACCESS_TOKEN`, and
   recreate the stack

## Environment Variable Notes

    FIREFLY_APP_URL – public Firefly URL; also used by the importer for
      links back to Firefly
    FIREFLY_APP_KEY – exactly 32 chars; encrypts data. Never change it
    FIREFLY_CRON_TOKEN – exactly 32 chars; the cron container calls
      /api/v1/cron/<token> daily at 03:00
    FIREFLY_SITE_OWNER – admin contact email shown in errors
    FIREFLY_DB_PASSWORD – MariaDB password (first start only)
    FIREFLY_IMPORTER_ACCESS_TOKEN – Firefly personal access token for the
      importer
    FIREFLY_MAIL_* – SMTP for notifications and password resets; `log`
      (default) writes mail to the log
    FIREFLY_PORT / FIREFLY_IMPORTER_PORT – host ports (8089 / 8090)

Database host/name/user and `TRUSTED_PROXIES` are fixed in the compose
file and shared through the `x-firefly-env` anchor.

## Volume Notes

    ${VOL_PATH}/firefly/db – MariaDB data (all transactions). Back up with:
      docker exec firefly-firefly-db-1 mariadb-dump -ufirefly -p<db-password> firefly > firefly.sql
    ${VOL_PATH}/firefly/upload – attachments
    ${VOL_PATH}/firefly/import → /import – CSV files and import configs
      for the importer

## Network Notes

Requires proxy network. Firefly and the importer join `proxy`; the
importer talks to Firefly internally at `http://firefly:8080`. MariaDB and
cron only join `internal`.

## Docker Run

Not practical — Firefly III needs MariaDB, and the importer and cron
containers. Use the compose file.

## Additional Notes / Gotchas

-   **Encryption/cipher errors or a 500 page on start** — `APP_KEY` is not
    exactly 32 characters.
-   **Recurring transactions or bills never fire** — check the cron
    container's logs; the token must match `FIREFLY_CRON_TOKEN` exactly.
-   **Wrong links or mixed-content errors** — `FIREFLY_APP_URL` must be the
    https proxy domain (`TRUSTED_PROXIES=**` trusts NPM's headers).
-   The importer can connect to banks via GoCardless/SimpleFIN; those need
    extra keys — see the importer docs.
-   Upgrades run migrations automatically; back up the database first.

## Dockhand Stack, Deploy from Git

-   Cookbooks Repository
-   stackname: firefly
-   Compose file path: firefly/compose.yaml
-   Additional env file (optional): firefly/sample.env

Then "Load" firefly/sample.env into the Environment variables in dockhand.

Create the Stack

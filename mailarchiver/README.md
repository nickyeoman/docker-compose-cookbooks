# Mail Archiver

## Overview

Mail Archiver keeps a searchable copy of your email: it syncs IMAP
accounts (and Microsoft 365/Gmail via OAuth) into Postgres on a schedule,
imports mbox/EML files, and lets you search, export or restore messages.
Useful for backing up mailboxes before deleting from the provider.

## Project Details

-   **Project Repository:** [GitHub](https://github.com/s1t5/mail-archiver)
-   **Container Image:** [s1t5/mailarchiver](https://hub.docker.com/r/s1t5/mailarchiver)
-   **Documentation:** [Setup docs](https://github.com/s1t5/mail-archiver/blob/main/doc/Setup.md)
-   **Reverse Proxy Port:** `5000`

## Getting Started

1. Copy `sample.env` to `.env`; set the admin password and database
   password
2. In Nginx Proxy Manager, add a proxy host → `mailarchiver:5000` and
   request an SSL certificate. For large mbox uploads add
   `client_max_body_size 0;` in the Advanced tab
3. Start the stack: `docker compose up -d`
4. Open `https://<your-domain>`, sign in with `MAILARCHIVER_USERNAME` /
   `MAILARCHIVER_PASSWORD`, and add mail accounts under **Accounts**

## Environment Variable Notes

    MAILARCHIVER_USERNAME / MAILARCHIVER_PASSWORD – admin login
    MAILARCHIVER_SESSION_TIMEOUT – minutes before re-login (default 60)
    MAILARCHIVER_DB_PASSWORD – Postgres password (first start only)
    MAILARCHIVER_SYNC_INTERVAL – minutes between syncs (default 15)
    MAILARCHIVER_FULL_SYNC_HOURS – hours between full re-syncs (24)
    MAILARCHIVER_PORT – host port for direct access (default 5000)
    TZ – timezone used to display dates

`CookieSameSite=Lax` (needed behind a reverse proxy) and the import
path are fixed in the compose file. Many more options (API, retention,
OAuth login, bandwidth limits) are documented in
[Setup.md](https://github.com/s1t5/mail-archiver/blob/main/doc/Setup.md)
and use the same `Section__Key` env var format.

## Volume Notes

    ${VOL_PATH}/mailarchiver/db – Postgres data: the archive itself
      (messages and attachments). Back up with:
      docker exec mailarchiver-mailarchiver-db-1 pg_dump -U mailuser MailArchiver > mailarchiver.sql
    ${VOL_PATH}/mailarchiver/keys – data-protection keys; keeps logins
      and stored account credentials readable across restarts. Back up
    ${VOL_PATH}/mailarchiver/import → /data/import – drop mbox/EML files
      here to import them from the server instead of uploading

## Network Notes

Requires proxy network. Postgres only joins `internal`. The archiver
needs outbound access to your mail servers (IMAP 993).

## Docker Run

Not practical — Mail Archiver needs Postgres. Use the compose file.

## Additional Notes / Gotchas

-   Without the keys volume, every restart logs users out and stored
    mail-account passwords may become unreadable.
-   The archive grows with every mailbox; watch disk space on the
    Postgres volume.
-   Gmail/Outlook usually need an app password (or OAuth) for IMAP.
-   No built-in HTTPS — keep it behind the reverse proxy.

## Dockhand Stack, Deploy from Git

-   Cookbooks Repository
-   stackname: mailarchiver
-   Compose file path: mailarchiver/compose.yaml
-   Additional env file (optional): mailarchiver/sample.env

Then "Load" mailarchiver/sample.env into the Environment variables in dockhand.

Create the Stack

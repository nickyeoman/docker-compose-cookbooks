# Stalwart

## Overview

Stalwart is an all-in-one mail server. This stack uses it to receive mail and serve it over IMAP, for example to the `paperless` and `opendesk` stacks. Those apps send their own mail through an outside service such as Mailjet, so no sending ports are published.

## Project Details

- **Project Repository:** [stalwartlabs/stalwart](https://github.com/stalwartlabs/stalwart)
- **Container Image:** [stalwartlabs/stalwart](https://hub.docker.com/r/stalwartlabs/stalwart)
- **Compose Example:** [Docker install guide](https://stalw.art/docs/install/platform/docker)
- **Documentation:** [stalw.art/docs](https://stalw.art/docs/)
- **Reverse Proxy Port:** `8080`

## Getting Started

You need a public IP with inbound port 25 open, and API access to your DNS provider if it's [supported](https://stalw.art/docs/install/platform/docker) (Cloudflare, Route 53 and others). The examples use `mail.example.com` for the server and `example.com` for the mail domain.

1. Create an `A` record for `mail.example.com` pointing at the host. On Cloudflare, set it to **DNS only**; the orange-cloud proxy doesn't carry mail.
2. Create the folders. The container runs as user `2000`:

   ```bash
   mkdir -p /data/stalwart/etc /data/stalwart/data
   chown -R 2000:2000 /data/stalwart
   ```

3. Set `STALWART_PUBLIC_URL` and start the container: `docker compose up -d`
4. Get the temporary `admin` password from the container log. It changes on every start until setup is finished.
5. Open the wizard directly, not through NPM. From another machine, tunnel first with `ssh -L 8094:127.0.0.1:8094 <host>`, then go to http://127.0.0.1:8094/admin.
6. In the wizard:
   - **Server identity:** hostname `mail.example.com`, domain `example.com`, leave both options on
   - **Storage** and **Directory:** keep the defaults
   - **Logging:** choose **Console**, otherwise nothing is logged
   - **DNS:** pick your provider and enter its API token. Read the DNS warnings under [Gotchas](#additional-notes--gotchas) before turning on **Publish MX record**
7. Save the `admin@example.com` password from the last screen. It is shown only once.
8. Restart the container to leave setup mode.
9. In NPM, create a proxy host for `mail.example.com` → `http://stalwart:8080`, with an SSL certificate and **Force SSL** on. Sign in at `https://mail.example.com/admin`.
10. Under **Management → Directory → Accounts**, create a user for each mailbox, such as `documents` and `support`. Add its password under **Authentication → Credentials**. Don't connect apps with the admin account.

### Connect Paperless and opendesk

| Setting | Value |
|---------|-------|
| IMAP server | `mail.example.com` |
| Port | `993` |
| Security | SSL/TLS |
| Username | the full address, e.g. `documents@example.com` |

- **Paperless:** add the account under **Mail**, then a mail rule. Rules mark mail as read by default; the **Delete** action removes the original email.
- **opendesk:** go to **Settings → Ticket mailboxes → Add mailbox → Choose another way → Other IMAP and SMTP**. Enter the values above for incoming mail. For outgoing mail, enter Mailjet's server (`in-v3.mailjet.com`, port `587`, STARTTLS), untick reusing the IMAP login, and use your Mailjet API key and secret key.

## Environment Variable Notes

    STALWART_PUBLIC_URL – HTTPS address of the web UI; sign-in fails if it differs from the browser's address
    STALWART_SMTP_PORT – incoming mail; leave at 25, other mail servers use no other port
    STALWART_IMAPS_PORT – IMAP over TLS
    STALWART_PORT – setup wizard and web UI over plain HTTP; localhost only by default

Everything else is set in the web UI and stored in the database.

## Volume Notes

    /data/stalwart/etc – config.json, written by the wizard (back this up)
    /data/stalwart/data – database with all mail, accounts and settings (back this up)

Stop the container before copying `data`; a copy made while it runs is not usable. Stalwart also has a [built-in backup](https://stalw.art/docs/management/backup) that works while it runs. If `config.json` is missing at startup, the setup wizard runs again.

## Network Notes

Requires proxy network.

NPM only carries the web UI. Ports `25` and `993` are published on the host, so open both in the firewall (`993` only if clients outside the host need it).

## Docker Run

```bash
docker run -d \
  --name=stalwart \
  --init \
  -e STALWART_PUBLIC_URL=https://mail.example.com \
  -p 25:25 \
  -p 993:993 \
  -p 127.0.0.1:8094:8080 \
  -v /data/stalwart/etc:/etc/stalwart \
  -v /data/stalwart/data:/var/lib/stalwart \
  --network proxy \
  --restart unless-stopped \
  stalwartlabs/stalwart:v1
```

## Additional Notes / Gotchas

- **Publish MX record replaces every existing MX record** on the domain, so all its mail comes here at once. If the domain already gets mail elsewhere, leave the option off or use a separate domain.
- **Keep Mailjet in the SPF record.** A domain can have only one SPF record, and Stalwart's own doesn't include Mailjet. Take `spf` out of `publishRecords` in the domain's DNS management settings, then maintain one record yourself, e.g. `v=spf1 mx include:spf.mailjet.com ~all`. Also set up Mailjet's DKIM record, so its mail passes DMARC.
- **Use the public hostname in opendesk, not `stalwart`.** opendesk only connects to mail servers on public addresses, and the certificate only matches the real hostname. The host must be able to reach its own public IP; on a home network, that means the router needs NAT loopback.
- **IMAP has its own certificate**, separate from NPM's. With a DNS provider set, Stalwart gets it through a DNS challenge and needs no open web port. Without one it needs port 443, which NPM already uses; you would have to add a certificate by hand under **Settings → TLS → Certificates** and renew it yourself.
- **Real client IPs in the web UI.** Behind NPM, every web visitor looks like the proxy, so failed logins can get NPM itself banned. Set `clientIpSource` to `xForwardedFor` in the HTTP settings. This is only safe while `STALWART_PORT` stays on localhost.
- **Sign-in errors.** "Unknown client id" means you opened the UI over plain HTTP after setup. "Client metadata documents are disabled" means the address doesn't match `STALWART_PUBLIC_URL`.
- **Locked out?** Temporarily add `STALWART_RECOVERY_MODE=1` and `STALWART_RECOVERY_ADMIN=admin:<password>` to `environment`, recreate the container and use port `8094`. Mail is offline in this mode.
- **Sending from a mail client** isn't set up. It would need port `465` published and, to go through Mailjet, a [relay route](https://stalw.art/docs/mta/outbound/routing).
- **Upgrades:** the `v1` tag stays on 1.x. Back up first, since an older version may not read data written by a newer one.

## Dockhand Stack, Deploy from Git

- **Cookbooks Repository**
- **stackname:** stalwart
- **Compose file path:** stalwart/compose.yaml
- **Additional env file (optional):** stalwart/sample.env

Load `stalwart/sample.env` into the Environment variables in Dockhand, then create the Stack.

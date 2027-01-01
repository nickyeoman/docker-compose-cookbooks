# Tinyauth

## Overview

Tinyauth is a lightweight login gate for apps behind a reverse proxy
("forward auth"). Nginx Proxy Manager asks Tinyauth before passing each
request; users who aren't signed in are sent to Tinyauth's login page.
Use it in front of apps with no login of their own (dashboards,
phpMyAdmin, admin UIs) or as an extra layer. Users come from an env var,
or OAuth (Google, GitHub, any OIDC provider such as `pocket-id` or `authentik`), with
optional TOTP. For full single sign-on into apps, use `authentik`.

## Project Details

-   **Project Repository:** [github.com/tinyauthapp/tinyauth](https://github.com/tinyauthapp/tinyauth)
-   **Container Image:** [ghcr.io/tinyauthapp/tinyauth](https://github.com/tinyauthapp/tinyauth/pkgs/container/tinyauth)
-   **Documentation:** [tinyauth.app](https://tinyauth.app/docs/getting-started/)
-   **Reverse Proxy Port:** `3000`

## Getting Started

Tinyauth's login URL and every app it protects must share a parent
domain: `tinyauth.example.com` can protect `pma.example.com`, but not
`app.otherdomain.com`.

1. Create a user (choose **Format for Docker** so `$` becomes `$$`):
   ```bash
   docker run -it --rm ghcr.io/tinyauthapp/tinyauth:v5 user create --interactive
   ```
2. Copy `sample.env` to `.env`; set `TINYAUTH_APPURL` and paste the user
   into `TINYAUTH_AUTH_USERS`. Find NPM's network subnet with
   `docker network inspect proxy -f '{{(index .IPAM.Config 0).Subnet}}'`
   and put it in `TINYAUTH_TRUSTEDPROXIES`
3. Start the container: `docker compose up -d`
4. In NPM, add a proxy host for Tinyauth itself → `tinyauth:3000`, with
   an SSL certificate and **Block Common Exploits turned off** (it
   blocks query parameters Tinyauth needs)
5. Protect an app — see below. Visiting it should redirect to the
   Tinyauth login, then back to the app

### Protecting an app in Nginx Proxy Manager

Edit the app's proxy host. Keep the Details tab as usual, then paste
this into the **Advanced** tab, replacing `http://phpmyadmin:80` with the
app's own container and port:

```nginx
location / {
    proxy_pass http://phpmyadmin:80;
    auth_request /tinyauth;
    auth_request_set $redirection_url $upstream_http_x_tinyauth_location;
    error_page 401 403 =302 $redirection_url;
}

location /tinyauth {
    internal;
    proxy_pass http://tinyauth:3000/api/auth/nginx;
    proxy_pass_request_body off;
    proxy_set_header content-length "";
    proxy_set_header x-original-url $scheme://$host$is_request_port$request_port$request_uri;
    proxy_set_header x-original-method $request_method;
    proxy_set_header x-forwarded-for $proxy_add_x_forwarded_for;
    proxy_set_header x-real-ip $remote_addr;
}
```

Because this block defines `location /`, NPM uses it instead of its own,
so the `proxy_pass` here is what actually reaches the app.

Keep the `x-original-url` line. It overwrites whatever the visitor sends;
without it, older versions could be tricked into skipping the login. The
snippet matches the
[official NPM guide](https://tinyauth.app/docs/guides/nginx-proxy-manager/),
so check there for changes when you upgrade.

## Environment Variable Notes

    TINYAUTH_APPURL – public URL of the login page (https)
    TINYAUTH_AUTH_USERS – username:bcrypt-hash[:totp-secret], comma-
      separated; every $ written as $$
    TINYAUTH_SECURECOOKIE – secure-only cookie (default true; needs https)
    TINYAUTH_SESSIONEXPIRY – session length in seconds (default 86400)
    TINYAUTH_TRUSTEDPROXIES – NPM's IP/subnet, so real client IPs are
      used for login rate limiting and IP rules
    TINYAUTH_OAUTH_WHITELIST – allowed emails/domains for OAuth logins
    TINYAUTH_LOG_LEVEL – trace|debug|info|warn|error (default info)
    TINYAUTH_ANALYTICS_ENABLED – anonymous usage reporting (default
      false here; upstream default true)
    TINYAUTH_PORT – host port for direct access (default 3000)

OAuth providers (`TINYAUTH_OAUTH_PROVIDERS_<NAME>_*`), per-app access
rules (`TINYAUTH_APPS_<NAME>_*`), LDAP and IP allow/block lists are all
set with more env vars — see the
[configuration reference](https://tinyauth.app/docs/reference/configuration/).

## Volume Notes

-   `${VOL_PATH:-/data}/tinyauth` → `/data` — SQLite database (sessions)
    and OIDC signing keys. Losing it only signs everyone out; users live in
    `TINYAUTH_AUTH_USERS`

## Network Notes

Requires proxy network. NPM reaches Tinyauth at `tinyauth:3000` for both
the login page and the `/api/auth/nginx` check. Protected apps don't need
to be on any network Tinyauth can reach.

## Docker Run

```bash
docker run -d \
  --name=tinyauth \
  --restart=unless-stopped \
  --network=proxy \
  -e TINYAUTH_APPURL=https://tinyauth.example.com \
  -e 'TINYAUTH_AUTH_USERS=user:$2a$10$ChangeThisPassword' \
  -e TINYAUTH_AUTH_SECURECOOKIE=true \
  -e TINYAUTH_DATABASE_PATH=/data/tinyauth.db \
  -e TINYAUTH_ANALYTICS_ENABLED=false \
  -p 3000:3000 \
  -v /data/tinyauth:/data \
  ghcr.io/tinyauthapp/tinyauth:v5
```

On the command line, single-quote the hash and don't double the `$`.

## Additional Notes / Gotchas

-   **Run 5.2.0 or later.** Older versions have
    [login bypass flaws](https://github.com/tinyauthapp/tinyauth/security/advisories),
    one of them critical for nginx and NPM setups. The `v5` tag includes
    the fixes, but a running container needs a fresh pull.
-   **Everything is denied behind a second proxy or CDN** — if it adds
    `X-Forwarded-Host`, 5.2.0 treats the request as spoofed. Add
    `proxy_set_header x-forwarded-host "";` and
    `proxy_set_header x-forwarded-uri "";` to `location /tinyauth`.
-   **Redirect loop or "unauthorized" after login** — the app isn't a
    subdomain of the same parent as `TINYAUTH_APPURL`, or
    `TINYAUTH_SECURECOOKIE=true` while using plain http.
-   **Login always fails** — the hash lost its `$` signs; check every `$`
    is `$$` in `.env`/Dockhand.
-   **Tinyauth's login page shows errors** — Block Common Exploits is on
    for the Tinyauth proxy host.
-   Apps using WebSockets may need extra headers inside `location /`
    (`proxy_http_version 1.1;` plus the Upgrade/Connection headers).
-   Apps with their own API clients (mobile apps, browser extensions)
    can't pass a Tinyauth login; don't put them behind it, or exclude
    their API paths with the per-app path rules.
-   The image moved from `ghcr.io/steveiliop56/tinyauth` to
    `ghcr.io/tinyauthapp/tinyauth`. v4 → v5 renamed env vars; see the
    upstream migration guide if upgrading an old config.

## Dockhand Stack, Deploy from Git

-   Cookbooks Repository
-   stackname: tinyauth
-   Compose file path: tinyauth/compose.yaml
-   Additional env file (optional): tinyauth/sample.env

Then "Load" tinyauth/sample.env into the Environment variables in dockhand.

Create the Stack

# Caddy

## Overview

Caddy is a web server and reverse proxy with automatic HTTPS. There are
two options here:

-   `compose.yaml` – static web server
-   `compose-proxy.yaml` – reverse proxy in front of every other stack; the
    replacement for `nginx-proxy-manager` (NPM)

## Project Details

-   **Project Repository:** [github.com/caddyserver/caddy](https://github.com/caddyserver/caddy)
-   **Container Image:** [Docker Hub](https://hub.docker.com/_/caddy)
-   **Documentation:** [caddyserver.com/docs](https://caddyserver.com/docs/)
-   **Reverse Proxy Port:** `80` (static web server)

## Getting Started

### Static web server

1. Put your files in `/data/caddy/site` (with an `index.html`)
2. Start it: `docker compose up -d`
3. Open http://localhost:8099

### Reverse proxy

1. Create the shared network (once per host): `docker network create proxy`
2. Clone your config repo to `/git/caddy`. If it is new, create the config from
   this directory:

```bash
mkdir -p /git/caddy/sites/common /git/caddy/sites/HOSTNAME
cp Caddyfile.proxy.example /git/caddy/Caddyfile
```

3. Add a file per domain in this host's folder, e.g.
   `/git/caddy/sites/HOSTNAME/com-example.caddy`:

```caddyfile
paperless.example.com {
	reverse_proxy paperless:8000
}

docmost.example.com {
	reverse_proxy docmost:3000
}
```

4. Copy `sample.env` to `.env` and set `CADDY_PROXY_HOST=HOSTNAME`
5. Start it: `docker compose -p caddy-proxy -f compose-proxy.yaml up -d`

Certificates, the HTTP → HTTPS redirect and websockets need no settings.
After changing a site, check and reload without downtime:

```bash
docker exec caddy-proxy-caddy-proxy-1 caddy validate --config /etc/caddy/Caddyfile
docker exec caddy-proxy-caddy-proxy-1 caddy reload --config /etc/caddy/Caddyfile
```

## Environment Variable Notes

    VOL_GIT – path of the git repo holding the reverse proxy config
      (default /git/caddy)
    CADDY_IMAGE / CADDY_RESTART – used by both compose files
    CADDY_PORT – static web server host port (default 8099)
    CADDY_PROXY_HOST – required by the reverse proxy: this host's folder
      in sites/ (the stack won't start without it)
    CADDY_PROXY_HTTP_PORT / CADDY_PROXY_HTTPS_PORT – reverse proxy host ports
      (default 80 / 443)

## Volume Notes

    ${VOL_PATH}/caddy/site – static web server files
    ${VOL_GIT} – git repo with the Caddyfile and sites/
    ${VOL_PATH}/caddy-proxy/data – certificates and keys (back this up)
    ${VOL_PATH}/caddy-proxy/config – last loaded config, saved by Caddy

## Network Notes

Requires proxy network. The reverse proxy reaches each app by service name
on that network. For apps on host networking (e.g. `pihole`), use the
host's LAN IP instead.

## Docker Run

Reverse proxy, independent of Dockhand:

```bash
docker run -d \
  --name caddy-proxy \
  --restart unless-stopped \
  --network proxy \
  -e CADDY_PROXY_HOST=HOSTNAME \
  -p 80:80 \
  -p 443:443 \
  -p 443:443/udp \
  -v /git/caddy:/etc/caddy:ro \
  -v /data/caddy-proxy/data:/data \
  -v /data/caddy-proxy/config:/config \
  caddy:2-alpine
```

The container is then `caddy-proxy`, not `caddy-proxy-caddy-proxy-1`, in the reload
commands above.

## Additional Notes / Gotchas

### Moving from Nginx Proxy Manager

1. Add a site block for each NPM proxy host to its domain file. NPM access lists, custom
   locations and advanced config must be translated by hand.
2. Check the config before the switch:

```bash
docker run --rm -e CADDY_PROXY_HOST=HOSTNAME \
  -v /git/caddy:/etc/caddy:ro caddy:2-alpine \
  caddy validate --config /etc/caddy/Caddyfile
```

3. Stop NPM (`docker stop nginx-proxy-manager`) and start Caddy; they
   can't share ports 80 and 443.
4. To roll back, stop Caddy and `docker start nginx-proxy-manager`.

Caddy requests new certificates for every site, so ports 80/443 must be
reachable from the internet. With many sites, mind the Let's Encrypt
[rate limits](https://letsencrypt.org/docs/rate-limits/).

### Site folders

    sites/common/ – loaded on every host
    sites/HOSTNAME/com-example.caddy – one file per domain, loaded only
      where CADDY_PROXY_HOST=HOSTNAME

-   The whole `sites` folder can be synced to every host; each loads only
    `common` and its own folder.
-   If `CADDY_PROXY_HOST` doesn't match a folder, Caddy still starts but
    logs a warning and serves none of that host's sites.
-   Imports allow one `*` per path, so subfolders aren't picked up by
    themselves. To split a big domain, make `com-example.caddy` contain
    only `import com-example/*.caddy` and put a file per site in there.

### Other notes

-   For LAN-only names, add `tls internal` to the site. Browsers warn until
    they trust Caddy's root certificate.
-   Wildcard certificates need the DNS challenge, which the stock image
    can't do: build an image with your
    [DNS provider's module](https://github.com/caddy-dns) and set
    `CADDY_IMAGE`.
-   For an HTTPS upstream with a self-signed certificate:
    `reverse_proxy https://host:port { transport http { tls_insecure_skip_verify } }`
    (one directive per line in the Caddyfile).

## Dockhand Stack, Deploy from Git

-   Cookbooks Repository
-   stackname: caddy, or caddy-proxy for the reverse proxy
-   Compose file path: caddy/compose.yaml or caddy/compose-proxy.yaml
-   Additional env file (optional): caddy/sample.env

Then "Load" caddy/sample.env into the Environment variables in dockhand.

For the reverse proxy, create the Caddyfile on the host first. If you reach
Dockhand by a domain name, prefer [Docker Run](#docker-run): Dockhand can't
be reached while the proxy is down.

Create the Stack

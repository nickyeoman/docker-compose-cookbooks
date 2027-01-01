# Firefox

## Overview

Firefox running in a container, used from any web browser (or a VNC
client). Useful as a remote/isolated browser: a stable session you can
reach from anywhere, a browser inside your LAN, or a throwaway place to
open untrusted links. Built on jlesage's GUI base image, so the web UI
also has a clipboard panel and a file manager for downloads. To use a
desktop VNC client instead, see [Connect with a VNC Client](docs/vnc.md).

## Project Details

-   **Project Repository:** [github.com/jlesage/docker-firefox](https://github.com/jlesage/docker-firefox)
-   **Container Image:** [Docker Hub](https://hub.docker.com/r/jlesage/firefox)
-   **Documentation:** [README](https://github.com/jlesage/docker-firefox#readme)
-   **Reverse Proxy Port:** `5800` (HTTPS — see Network Notes)

## Getting Started

1. Copy `sample.env` to `.env` and set `FIREFOX_WEB_PASSWORD`
2. In Nginx Proxy Manager, add a proxy host with **Scheme `https`** →
   `firefox:5800`, enable **Websockets Support**, and request an SSL
   certificate
3. Start the container: `docker compose up -d`
4. Open `https://<your-domain>` and sign in with the web username and
   password. Locally: `https://<host>:5800` (accept the self-signed
   certificate warning)

## Environment Variable Notes

    FIREFOX_WEB_USERNAME / FIREFOX_WEB_PASSWORD – login for the web UI
    FIREFOX_KEEP_APP_RUNNING – relaunch Firefox if it is closed (default 1)
    FIREFOX_DISPLAY_WIDTH / _HEIGHT – virtual screen size (1920x1080)
    FIREFOX_SHM_SIZE – shared memory for the container (default 2g)
    FIREFOX_PORT – host port for the web UI (default 5800)
    FIREFOX_FILE_MANAGER – file manager in the web UI, limited to the
      downloads folder (default 1)
    FIREFOX_VNC_LISTENING_PORT – -1 turns VNC off (default), 5900 turns
      it on
    FIREFOX_VNC_PASSWORD – VNC password; only the first 8 characters count
    FIREFOX_VNC_BIND / FIREFOX_VNC_PORT – host address and port for VNC
      (default 127.0.0.1 and 5900)
    TZ – timezone (default America/Vancouver)

`SECURE_CONNECTION=1` and `WEB_AUTHENTICATION=1` are fixed in the compose
file: web authentication only works over the container's HTTPS, and this
container is a full browser session that must never be open to anyone.
More options (sound, dark mode, language) are listed in the
[image README](https://github.com/jlesage/docker-firefox#environment-variables).

## Volume Notes

-   `${VOL_PATH:-/data}/firefox/config` → `/config` — Firefox profile
    (bookmarks, history, extensions, saved logins, cookies) and container
    settings. Created on first start. Back it up to keep the profile, and
    treat it as sensitive: it holds live sessions and saved passwords.
-   Downloads land in `/config/downloads`; use the web UI's file manager
    to get them out.

## Network Notes

Requires proxy network. Because `SECURE_CONNECTION=1`, port 5800 serves
**HTTPS with a self-signed certificate**, so the NPM proxy host must use
scheme `https` (NPM doesn't verify the certificate). Using `http` gives a
502 or "plain HTTP request was sent to HTTPS port". The display is
streamed over WebSockets, so Websockets Support is required.

VNC is off by default. When it's on, port 5900 is encrypted and only
published on the server itself (`127.0.0.1`), for use through an SSH tunnel.

## Docker Run

```bash
docker run -d \
  --name=firefox \
  --restart=unless-stopped \
  --network=proxy \
  --shm-size=2g \
  -e SECURE_CONNECTION=1 \
  -e WEB_AUTHENTICATION=1 \
  -e WEB_AUTHENTICATION_USERNAME=user \
  -e WEB_AUTHENTICATION_PASSWORD=ChangeThisPassword \
  -e WEB_FILE_MANAGER=1 \
  -e WEB_FILE_MANAGER_ALLOWED_PATHS=/config/downloads \
  -e VNC_LISTENING_PORT=-1 \
  -p 5800:5800 \
  -v /data/firefox/config:/config \
  jlesage/firefox:latest
```

## Additional Notes / Gotchas

-   Anyone who gets past the login controls a browser with your
    sessions and saved passwords, on your network. Use a strong password,
    and consider an NPM Access List or keeping it VPN-only.
-   Tabs crashing ("Gah. Your tab just crashed") means shared memory is
    too small — keep `shm_size` at 2g or more.
-   Clipboard: use the clipboard panel in the web UI's side menu; direct
    copy/paste between your machine and the remote Firefox may not work.
-   **Updates:** `latest` is the newest image, but its Firefox comes from
    Alpine Linux and can be days or weeks behind Mozilla, security fixes
    included. Pull often, and check the version under Help → About Firefox.
-   Web traffic leaves from the Docker host's IP, not your device's.

### Using a VPN (compose-vpn.yaml)

`compose-vpn.yaml` is an optional version of this stack that sends all
of Firefox's traffic through a WireGuard VPN, using a
[Gluetun](https://github.com/qdm12/gluetun) container. Firefox has no
network of its own (`network_mode: service:gluetun`), and Gluetun's
firewall is a kill switch: if the tunnel drops, Firefox is offline rather
than leaking your real IP.

1. Set up the VPN, either way:
    -   **Your own WireGuard config** (`GLUETUN_VPN_PROVIDER=custom`,
        default): save your provider's WireGuard file as
        `${VOL_PATH:-/data}/firefox/gluetun/wireguard/wg0.conf`
        (the same kind of file qBittorrent uses)
    -   **Built-in provider**: set `GLUETUN_VPN_PROVIDER` (e.g.
        `mullvad`), `GLUETUN_WIREGUARD_PRIVATE_KEY`,
        `GLUETUN_WIREGUARD_ADDRESSES` and optionally
        `GLUETUN_SERVER_COUNTRIES` — see the
        [provider docs](https://github.com/qdm12/gluetun-wiki/tree/main/setup/providers)
2. Start it: `docker compose -f compose-vpn.yaml up -d`, or set the
   Dockhand compose file path to `firefox/compose-vpn.yaml`
3. In NPM, point the proxy host at **`gluetun:5800`** (scheme `https`,
   Websockets on) instead of `firefox:5800`
4. Check it: `docker compose -f compose-vpn.yaml logs gluetun` should show
   your public VPN IP; visit an IP-check site in the remote Firefox

Notes:

-   Ports and the `proxy` network belong to `gluetun`; never add them to
    `firefox` in this file.
-   If the VPN is down, the Firefox web page is unreachable too — check
    Gluetun's logs first.
-   If `gluetun` is recreated (update, config change), restart `firefox`
    too (`docker compose -f compose-vpn.yaml up -d --force-recreate`),
    or it is left without a network.
-   Use one compose file or the other, not both: they share the same
    profile folder and port.

## Dockhand Stack, Deploy from Git

-   Cookbooks Repository
-   stackname: firefox
-   Compose file path: firefox/compose.yaml
-   Additional env file (optional): firefox/sample.env

Then "Load" firefox/sample.env into the Environment variables in dockhand.

Create the Stack

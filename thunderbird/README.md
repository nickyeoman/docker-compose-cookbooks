# Thunderbird

## Overview

Thunderbird runs in a container and you use it from any web browser. Your
mail, accounts and settings stay on the server, so it's the same from every
computer.

## Project Details

-   **Project Repository:** [github.com/jlesage/docker-thunderbird](https://github.com/jlesage/docker-thunderbird)
-   **Container Image:** [jlesage/thunderbird](https://hub.docker.com/r/jlesage/thunderbird)
-   **Documentation:** [README](https://github.com/jlesage/docker-thunderbird#readme)
-   **Reverse Proxy Port:** `5800` (HTTPS — see Network Notes)

## Getting Started

1. Copy `sample.env` to `.env` and set
   `THUNDERBIRD_WEB_AUTHENTICATION_PASSWORD`
2. Start the container: `docker compose up -d`
3. In Nginx Proxy Manager, add a proxy host with **Scheme `https`** →
   `thunderbird:5800`, turn on **Websockets Support** and request an SSL
   certificate
4. Open your address and sign in. Locally, use `https://<host>:5800` and accept
   the certificate warning
5. Add your email account in Thunderbird

## Environment Variable Notes

    THUNDERBIRD_WEB_AUTHENTICATION_USERNAME / _PASSWORD – login for the web page
    THUNDERBIRD_WEB_AUTHENTICATION – 1 (default) asks for the login
    THUNDERBIRD_SECURE_CONNECTION – 1 (default) serves HTTPS; the login needs it
    THUNDERBIRD_FILE_MANAGER – file manager in the web page (default 1)
    THUNDERBIRD_PORT – host port (default 5800)
    TZ – timezone

## Volume Notes

    ${VOL_PATH}/thunderbird/config → /config – accounts, saved passwords and
      downloaded mail. Back it up and keep it private
    ${VOL_PATH}/thunderbird/export → /export – for import and export add-ons.
      Files saved here show up in the web page's file manager

## Network Notes

Requires proxy network. Port 5800 serves HTTPS with its own certificate, so the
proxy host must use scheme `https`.

## Docker Run

```bash
docker run -d \
  --name=thunderbird \
  --restart=unless-stopped \
  --network=proxy \
  -e TZ=America/Vancouver \
  -e SECURE_CONNECTION=1 \
  -e WEB_AUTHENTICATION=1 \
  -e WEB_AUTHENTICATION_USERNAME=user \
  -e WEB_AUTHENTICATION_PASSWORD=ChangeThisPassword \
  -e WEB_FILE_MANAGER=1 \
  -e WEB_FILE_MANAGER_ALLOWED_PATHS=/export \
  -e VNC_LISTENING_PORT=-1 \
  -p 5800:5800 \
  -v /data/thunderbird/config:/config \
  -v /data/thunderbird/export:/export \
  jlesage/thunderbird:latest
```

## Additional Notes / Gotchas

-   **Anyone who signs in can read and send your mail.** Use a strong password,
    and consider an NPM Access List or keeping it VPN-only.
-   **VNC is off.** The `firefox` stack uses the same base image; see its
    [VNC guide](../firefox/docs/vnc.md) for how to turn it on safely.
-   **Updates:** Thunderbird comes from Alpine Linux and can be weeks behind
    Mozilla, security fixes included. Pull often.
-   **Port 5800** is also the default for `firefox`. Change one if they share a
    host.

## Dockhand Stack, Deploy from Git

-   Cookbooks Repository
-   stackname: thunderbird
-   Compose file path: thunderbird/compose.yaml
-   Additional env file (optional): thunderbird/sample.env

Then "Load" thunderbird/sample.env into the Environment variables in dockhand.

Create the Stack

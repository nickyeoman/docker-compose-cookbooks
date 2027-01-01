# Code Server

## Overview

code-server runs VS Code on your server, and you use it from a web browser.

## Project Details

-   **Project Repository:** [github.com/coder/code-server](https://github.com/coder/code-server)
-   **Container Image:** [linuxserver/code-server](https://docs.linuxserver.io/images/docker-code-server/)
-   **Documentation:** [coder.com/docs/code-server](https://coder.com/docs/code-server)
-   **Reverse Proxy Port:** `8443` (plain HTTP)

## Getting Started

1. Copy `sample.env` to `.env` and set `VSCODE_PASSWORD`
2. Set `VSCODE_PUID` and `VSCODE_PGID` to the user that owns your code
   (`id username`)
3. Start the container: `docker compose up -d`
4. In Nginx Proxy Manager, add a proxy host with **Scheme `http`** →
   `code-server:8443`, turn on **Websockets Support** and request an SSL
   certificate
5. Open your address and sign in with the password

### Set Up Git

In the editor's terminal:

```bash
git config --global user.name "Name"
git config --global user.email "your-email@example.com"
ssh-keygen -t ed25519 -C "your-email@example.com"
cat ~/.ssh/id_ed25519.pub
```

Add the printed key to your Gitea or GitHub account.

## Environment Variable Notes

    VSCODE_PASSWORD – login password. Leaving it blank in the container turns
      the login off completely
    VOL_PROJECTS – host folder you edit (default /data)
    DEFAULT_WORKSPACE – folder that opens first, as seen in the container
      (default /data)
    VSCODE_PUID / VSCODE_PGID – user and group that own your code (default 1000)
    VSCODE_DOMAIN – base domain for opening dev servers as <port>.<domain>.
      Needs a wildcard proxy host; leave at localhost otherwise
    VSCODE_PORT – host port (default 8443)

## Volume Notes

    ${VOL_PROJECTS} → /data – your code
    ${VOL_PATH}/vscode/config → /config – home folder: settings, extensions and
      SSH keys. Back it up and keep it private

## Network Notes

Requires proxy network. Despite the number, port 8443 serves plain HTTP. Use
Nginx Proxy Manager for HTTPS, because some editor features only work over it.

## Docker Run

```bash
docker run -d \
  --name=code-server \
  --restart=unless-stopped \
  --network=proxy \
  -e PUID=1000 \
  -e PGID=1000 \
  -e PASSWORD=ChangeThisPassword \
  -e DEFAULT_WORKSPACE=/data \
  -p 8443:8443 \
  -v /data:/data \
  -v /data/vscode/config:/config \
  lscr.io/linuxserver/code-server:latest
```

## Additional Notes / Gotchas

-   **Anyone who signs in gets a terminal and all your files.** Use a strong
    password, and keep it behind an NPM Access List or a VPN.
-   **The default folder is all of `/data`,** which includes the other stacks'
    files. To only share your code, set `VOL_PROJECTS=/data/projects`.
-   **Can't save files?** The folder must belong to `VSCODE_PUID`:
    `sudo chown -R 1000:1000 /data/projects`. Don't run that on all of `/data`,
    or other stacks will break.
-   **Extensions** come from [Open VSX](https://open-vsx.org/), not Microsoft's
    store, so a few are missing.

## Dockhand Stack, Deploy from Git

-   Cookbooks Repository
-   stackname: vscode
-   Compose file path: vscode/compose.yaml
-   Additional env file (optional): vscode/sample.env

Then "Load" vscode/sample.env into the Environment variables in dockhand.

Create the Stack

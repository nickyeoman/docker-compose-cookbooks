# Pi-hole

## Overview

Pi-hole is a DNS server that blocks ads and trackers for your whole network.
It can also hand out addresses (DHCP) and resolve names for your own devices.

## Project Details

-   **Project Repository:** [github.com/pi-hole/docker-pi-hole](https://github.com/pi-hole/docker-pi-hole)
-   **Container Image:** [pihole/pihole](https://hub.docker.com/r/pihole/pihole)
-   **Compose Example:** [Quick Start](https://github.com/pi-hole/docker-pi-hole#quick-start)
-   **Documentation:** [docs.pi-hole.net](https://docs.pi-hole.net/docker/)
-   **Reverse Proxy Port:** `8080` (HTTP) or `8443` (HTTPS), on the host

## Getting Started

1. Make sure nothing else on the host uses port 53. On Ubuntu that's often
   `systemd-resolved`
2. Start the container: `docker compose up -d`
3. Set the admin password:
   ```bash
   docker compose exec pihole pihole setpassword
   ```
4. Open `http://<host>:8080/admin` and sign in
5. Point your router's DNS setting at this host's address

## Environment Variable Notes

    PIHOLE_LISTENING_MODE – ALL (default) answers anyone who can reach port
      53. LOCAL only answers networks the host is directly connected to
    TZ – timezone, for logs and the weekly list update

Any Pi-hole setting can be set with `FTLCONF_` in front, such as
`FTLCONF_dns_upstreams`. A setting made this way can't be changed in the web
page. See [configuration](https://docs.pi-hole.net/docker/configuration/).

The old version 5 names, such as `WEBPASSWORD`, `DNSMASQ_LISTENING` and
`ServerIP`, don't work in version 6.

## Volume Notes

    ${VOL_PATH}/pihole/etc → /etc/pihole – settings, block lists and query
      history. Back this up, or use Settings → Teleporter
    ${VOL_PATH}/pihole/dnsmasq → /etc/dnsmasq.d – your own dnsmasq files.
      Version 6 ignores them unless misc.etc_dnsmasq_d is on

## Network Notes

Uses `network_mode: host` (DNS server) — no proxy network. In Nginx Proxy
Manager, use the host's LAN address and port `8080`, not a container name.

## Docker Run

```bash
docker run -d \
  --name=pihole \
  --restart=unless-stopped \
  --network=host \
  --cap-add=NET_ADMIN --cap-add=SYS_TIME --cap-add=SYS_NICE \
  -e TZ=America/Vancouver \
  -e FTLCONF_dns_listeningMode=ALL \
  -e "FTLCONF_webserver_port=8080o,[::]:8080o,8443os,[::]:8443os" \
  -v /data/pihole/etc:/etc/pihole \
  -v /data/pihole/dnsmasq:/etc/dnsmasq.d \
  pihole/pihole:latest
```

## Additional Notes / Gotchas

-   **Never open port 53 to the internet.** Attackers use open DNS servers to
    flood others. On a server with a public address, block port 53 in the
    firewall and set `PIHOLE_LISTENING_MODE=LOCAL`.
-   **Keep it updated.** 2026.12.0 fixes 21 security problems, including one
    that let anyone who can reach the web page crash Pi-hole without signing
    in.
-   **Updates interrupt DNS** for a moment. Pull the new image first, then
    recreate the container. If this host uses Pi-hole for its own DNS, it can't
    pull images while Pi-hole is down.
-   **Ports 8080 and 8443** are also used by other stacks here, such as
    `vscode` (8443). Change one of them if they share a host.
-   **DHCP** works because of host networking. Turn off your router's DHCP
    first.
-   **Time sync:** Pi-hole can set the host's clock and answer time requests on
    port 123. Turn that off under Settings if the host already runs a time
    service.

## Dockhand Stack, Deploy from Git

-   Cookbooks Repository
-   stackname: pihole
-   Compose file path: pihole/compose.yaml
-   Additional env file (optional): pihole/sample.env

Then "Load" pihole/sample.env into the Environment variables in dockhand.

Create the Stack

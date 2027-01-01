# Dockhand

Port: 3000

I'm using this to replace portainer.

- **Project:** [Finsys/dockhand](https://github.com/Finsys/dockhand)
- **Manual:** [dockhand.pro/manual](https://dockhand.pro/manual)
- **Updating:** see [docs/update.md](docs/update.md)

## Run Dockhand

Use one of these, not both. They create the same container with the same data folder.

With compose, from this folder:

```bash
docker compose up -d
```

With `docker run`, the equivalent of `docker-compose.yml`. Run it from this folder too, since the data path is relative to it:

```bash
docker run -d \
  --name dockhand \
  --restart unless-stopped \
  -p 3000:3000 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v "$(pwd)/data/dockhand_data:/app/data" \
  fnsys/dockhand:latest
```

Dockhand controls Docker through the socket, which is root access to the host. Don't expose port 3000 to the internet.

## Run an Agent

Hawser is the agent that lets Dockhand manage another Docker host. This is edge mode, where the agent connects out to Dockhand. Use the token Dockhand gives you for that environment:

```bash
docker run -d \
  --name hawser \
  --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v /data/stacks:/data/stacks \
  -e DOCKHAND_SERVER_URL="wss://dockhand.example.com/api/hawser/connect" \
  -e TOKEN="ChangeThisPassword" \
  ghcr.io/finsys/hawser:latest
```

Keep the `/data/stacks` path the same on both sides, or relative mounts in your stacks won't resolve. See the [Hawser README](https://github.com/Finsys/hawser) for standard mode, where Dockhand connects to the agent.

## Ansible

The same agent with Ansible. Needs the `community.docker` collection, 3.8.0 or later:

```yaml
- name: HAWSER - Ensure container is running
  community.docker.docker_container:
    name: hawser
    image: "ghcr.io/finsys/hawser:{{ hawser_version }}"
    pull: always
    state: started
    restart_policy: unless-stopped
    volumes:
      - "/var/run/docker.sock:/var/run/docker.sock"
      - "/data/stacks:/data/stacks"
    env:
      DOCKHAND_SERVER_URL: "{{ dockhand_url }}"
      TOKEN: "{{ hawser_token }}"
      AGENT_NAME: "{{ hawser_agent_name }}"
```

`hawser_version` has no `v` in front, for example `0.2.54` or `latest`. `dockhand_url` is the full `wss://.../api/hawser/connect` address. Keep `hawser_token` in Ansible Vault.

## NTFY Notifications

NTFY with authentication can be tricky, here is a working example where TOKEN is your token from NTFY:
```
ntfys://TOKEN@ntfy.nickyeoman.com/dockhand
```
ntfy:// can be used for unsecure.

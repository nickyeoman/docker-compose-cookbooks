# Updating Dockhand

Use the section that matches how you started the container. Updating replaces the container but keeps your data, which lives in `data/dockhand_data`.

Your other containers keep running while Dockhand restarts.

## Before you update

1. Read the [upgrade notes](https://dockhand.pro/upgrade-notes.html) for every version you are skipping.
2. Write down the version you're on, in case you need to go back.
3. Back up the data folder. Run this from the folder that holds `docker-compose.yml`. Stopping Dockhand first keeps the database copy safe:

   ```bash
   docker stop dockhand
   sudo tar czf "dockhand-backup-$(date +%F).tar.gz" data/dockhand_data
   docker start dockhand
   ```

   The backup can contain passwords and tokens, so store it somewhere private.

**Coming from 1.0.61 or older?** 1.0.62 changes how git stacks work:

- A commit that only changes a stack's additional env file (`sample.env` for this repo) now redeploys the stack, if it has a webhook or scheduled sync.
- An additional env file kept outside the stack's folder is now applied. Before, it was ignored.
- Hawser deploys now also read a `.env` next to the compose file.
- Changing a stack's context directory removes the old files from the host.

## Compose

From the folder that holds `docker-compose.yml`:

```bash
docker compose pull
docker compose up -d
```

## Docker run

A running container can't switch images, so remove it and create it again. Run this from the same folder as the first time, because the data path is relative to it:

```bash
docker pull fnsys/dockhand:latest
docker stop dockhand
docker rm dockhand

docker run -d \
  --name dockhand \
  --restart unless-stopped \
  -p 3000:3000 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v "$(pwd)/data/dockhand_data:/app/data" \
  fnsys/dockhand:latest
```

If you added your own options the first time, add them here too.

## Ansible

Install or update the collection on the machine you run Ansible from:

```bash
ansible-galaxy collection install community.docker --upgrade
```

Pick one of these tasks. Each one pulls the image and recreates the container only when something changed, so they are safe to run again. Set `dockhand_dir` to the full path of the folder that holds `docker-compose.yml`.

If you started Dockhand with compose:

```yaml
- name: DOCKHAND - Update with compose
  community.docker.docker_compose_v2:
    project_src: "{{ dockhand_dir }}"
    pull: always
    state: present
```

If you started it with `docker run`:

```yaml
- name: DOCKHAND - Update container
  community.docker.docker_container:
    name: dockhand
    image: "fnsys/dockhand:{{ dockhand_version | default('latest') }}"
    pull: always
    state: started
    restart_policy: unless-stopped
    published_ports:
      - "3000:3000"
    volumes:
      - "/var/run/docker.sock:/var/run/docker.sock"
      - "{{ dockhand_dir }}/data/dockhand_data:/app/data"
```

To stay on one version, set `dockhand_version`, for example `v1.0.62`.

## Check it worked

```bash
docker ps --filter name=dockhand
docker logs --tail 50 dockhand
```

Then open Dockhand and check that your environments are connected.

## Hawser agents

Update Dockhand first, then the agent on each remote host.

- **Ansible:** run the task in the [README](../README.md#ansible) again. With a pinned `hawser_version`, raise it first.
- **Docker run:**

  ```bash
  docker pull ghcr.io/finsys/hawser:latest
  docker stop hawser
  docker rm hawser
  ```

  Then run the command in the [README](../README.md#run-an-agent) again with the same token. Older notes named the container `hawser-dockhand-agent`, so check yours with `docker ps`.

If your current agent has no `/data/stacks` mount, its stack files are inside the container. Copy them out **before** removing it:

```bash
sudo mkdir -p /data/stacks
docker cp hawser:/data/stacks/. /data/stacks/
```

## Going back

A newer version may have changed the database, so restore the backup along with the old image.

1. Stop and remove the container: `docker stop dockhand && docker rm dockhand`
2. Move the current data aside and restore the backup:

   ```bash
   sudo mv data/dockhand_data data/dockhand_data.failed
   sudo tar xzf dockhand-backup-YYYY-MM-DD.tar.gz
   ```

3. Start the old version by replacing `latest` with its tag, such as `fnsys/dockhand:v1.0.61`, in `docker-compose.yml` or the `docker run` command.

## Clean up

Once the new version works, `docker image prune` removes old untagged images.

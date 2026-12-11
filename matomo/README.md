# Matomo

## Overview

Matomo is an open-source web analytics platform, a self-hosted alternative to Google Analytics. This stack runs Matomo with a MariaDB database.

## Project Details

- **Project Repository:** [matomo-org/matomo](https://github.com/matomo-org/matomo)
- **Container Image:** [matomo](https://hub.docker.com/_/matomo)
- **Compose Example:** [matomo-org/docker](https://github.com/matomo-org/docker/tree/master/.examples/apache)
- **Documentation:** [matomo.org/docs](https://matomo.org/docs)
- **Reverse Proxy Port:** `80`

## Getting Started

1. Change both passwords in the env file **before the first start**. MariaDB only reads them when it creates the database
2. Start the stack: `docker compose up -d`
3. Add the site to your reverse proxy, pointing to `matomo` port `80`
4. Open Matomo **at its public domain** (not `localhost`) and follow the wizard. Matomo trusts only the hostname used during setup and warns about any other
5. At the database step, check these values:

   | Field | Value |
   |---|---|
   | Database Server | `matomo-db` |
   | Login | `matomo` |
   | Password | your `MATOMO_DB_PASSWORD` |
   | Database Name | `matomo` |
   | Table Prefix | `matomo_` |

6. Apply the [reverse proxy settings](#reverse-proxy-settings)

## Environment Variable Notes

| Variable | Description |
|---|---|
| `VOL_PATH` | Base path for persistent data volumes (default: `/data`) |
| `MATOMO_IMAGE` | Matomo image (default: `matomo:latest`) |
| `MATOMO_RESTART` | Restart policy for both containers (default: `unless-stopped`) |
| `MATOMO_PORT` | Published port for the web UI (default: `8080`) |
| `MATOMO_DB_IMAGE` | MariaDB image (default: `mariadb:11.8`). Matomo 6 needs 10.6 or newer |
| `MATOMO_DB_PASSWORD` | Database password, used by both Matomo and MariaDB |
| `MATOMO_DB_ROOT_PASSWORD` | MariaDB root password |

## Volume Notes

| Volume | Purpose |
|---|---|
| `${VOL_PATH:-/data}/matomo/html` | Matomo code, plugins and config (`config/config.ini.php`) |
| `${VOL_PATH:-/data}/matomo/db` | MariaDB data, including all your analytics |

Back up both.

## Network Notes

Requires an external `proxy` network. Create it once with:

```bash
docker network create proxy
```

Matomo joins `proxy` and `internal`; the database joins `internal` only.

## Docker Run

Matomo needs a database, so `compose.yaml` is the easier route. With an existing MariaDB that is reachable on the `proxy` network:

```bash
docker run -d \
  --name=matomo \
  -e MATOMO_DATABASE_HOST=YOUR_DB_HOST \
  -e MATOMO_DATABASE_DBNAME=matomo \
  -e MATOMO_DATABASE_USERNAME=matomo \
  -e MATOMO_DATABASE_PASSWORD=ChangeThisPassword \
  -e MATOMO_DATABASE_TABLES_PREFIX=matomo_ \
  -p 8080:80 \
  -v /data/matomo/html:/var/www/html \
  --network proxy \
  --restart unless-stopped \
  matomo:latest
```

## Additional Notes / Gotchas

### Reverse proxy settings

After the wizard, add these lines to the existing `[General]` section of `/data/matomo/html/config/config.ini.php`. Without them, every visitor can show up with the proxy's IP address.

```ini
assume_secure_protocol = 1
force_ssl = 1
proxy_client_headers[] = HTTP_X_FORWARDED_FOR
```

`force_ssl` redirects plain HTTP, so `http://HOST-IP:8080` stops working. Use the domain.

### Other notes

- **Don't put a login in front of Matomo.** Visitors' browsers must be able to load `matomo.js` and `matomo.php`. Matomo has its own login for the dashboard.
- **Pulling a new image doesn't update Matomo.** The code is copied into the `html` volume on first start only. Update from the Matomo admin page; a new image only updates PHP and Apache.
- **Slow reports:** Matomo builds reports when you view them. For busy sites, build them hourly from the host's cron, and turn off browser-triggered archiving in **Administration → System → General settings**:

  ```bash
  docker exec -u www-data matomo-matomo-1 php /var/www/html/console core:archive --url=https://matomo.example.com
  ```

## Dockhand Stack, Deploy from Git

- **Cookbooks Repository**
- **stackname:** matomo
- **Compose file path:** matomo/compose.yaml
- **Additional env file (optional):** matomo/sample.env

Load `matomo/sample.env` into the Environment variables in Dockhand, then create the Stack.

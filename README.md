# docker-moodle

Dockerized Moodle on PHP-Apache. Requires a separate MariaDB container on a shared Docker network — not included, must be provisioned separately.

## Usage

```bash
cp .env.example .env   # edit values

# Prod: pull and run the published image
docker compose up -d

# Local dev: build the image locally instead of pulling
docker compose -f compose.yaml -f compose-dev.yaml up -d --build
```

## Configuration

All settings live in `.env`. See `.env.example` for the full list.

| Variable | Purpose |
|---|---|
| `MOODLE_SITE_URL` | Public URL (`https://moodle.example.com`) |
| `MOODLE_DB_HOST/NAME/USER/PASS/PORT` | MariaDB connection |
| `MOODLE_INSTALL_ADMIN_PASS` | Admin password (install-time only) |
| `MOODLE_INSTALL_ADMIN_EMAIL` | Admin email (install-time only) |

## Plugins

Drop plugins into `plugins/` mirroring Moodle's directory structure, then restart:

```
plugins/mod/customplugin/
plugins/theme/mytheme/
plugins/local/myplugin/
```

No rebuild needed — `entrypoint.sh` copies them in on startup.

## Upgrading Moodle

Raise `MOODLE_VERSION` in `.env` one release at a time, then `docker compose pull && docker compose up -d`. The entrypoint runs the DB upgrade on start. Only the release in the Dockerfile gets rebuilt; older tags stay frozen.

Before the switch:

- Check `docker exec mariadb mariadb --version` against the new release's minimum (5.3: MariaDB 11.4). A floating `mariadb:11` tag pulled long ago can still be older; `docker compose pull` it and run `mariadb-upgrade` first.
- Dump the database and copy `moodledata`. The upgrade is one-way: going back means restoring both.
- Check that plugins in `plugins/` support the new release, or the upgrade stops and the site stays at "upgrade required".

## Reverse proxy (Traefik)

To put Moodle behind Traefik with automatic TLS, create a `compose.override.yaml` (gitignored):

```yaml
services:
  moodle:
    networks:
      - traefik
    labels:
      traefik.enable: "true"
      traefik.docker.network: traefik
      traefik.http.routers.moodle.entrypoints: https
      traefik.http.routers.moodle.rule: "Host(`moodle.example.com`)"
      traefik.http.routers.moodle.tls: "true"
      traefik.http.routers.moodle.tls.certresolver: letsencrypt
      traefik.http.services.moodle.loadbalancer.server.port: "80"

networks:
  traefik:
    external: true
```

Replace `moodle.example.com` with your domain. Set `MOODLE_SSL_PROXY=true` and `MOODLE_SITE_URL=https://moodle.example.com` in `.env`. Docker Compose merges the override automatically.

## Database setup

This stack expects a MariaDB container on the `database_net` Docker network. Moodle 5.3 requires MariaDB 11.4 or newer. Minimal example — **not production-ready** (no backups, no tuning, no healthchecks):

```bash
docker network create database_net
```

```yaml
# database/compose.yaml
services:
  mariadb:
    image: mariadb:11
    container_name: mariadb
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: changeme
    volumes:
      - mariadb-data:/var/lib/mysql
    networks:
      - database_net

volumes:
  mariadb-data:
    name: mariadb-data

networks:
  database_net:
    external: true
```

```bash
docker compose -f database/compose.yaml up -d
```

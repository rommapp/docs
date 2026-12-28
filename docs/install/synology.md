---
title: Synology
description: Install on a Synology NAS via Container Manager or Docker
---

# Synology

## Looking for an opinionated guide?

[Marius Bogdan Lixandru](https://mariushosting.com/) maintains Synology guides for both MariaDB and Postgres:

- [How to Install RomM on Your Synology NAS (MariaDB)](https://mariushosting.com/how-to-install-romm-on-your-synology-nas/)
- [How to Install RomM With PostgreSQL on Your Synology NAS](https://mariushosting.com/how-to-install-romm-with-postgresql-on-your-synology-nas/)

For any other setup, follow the steps below.

## Prerequisites

- A Synology NAS with Container Manager (DSM 7.2+) or the legacy Docker package
- SSH or a task that lets you run shell commands on the NAS
- Basic comfort with Docker Compose

## 1. Create folders

Data is split across a few paths. Create them once over SSH:

### ROM library

```bash
mkdir -p /volume1/data/media/games/library/roms
mkdir -p /volume1/data/media/games/library/bios
```

The platform folder names inside `roms/` have to match the expected naming (see [Folder Structure](../getting-started/folder-structure.md)).

### User uploads + config

```bash
mkdir -p /volume1/data/media/games/assets
mkdir -p /volume1/data/media/games/config
```

### Docker volumes for the app itself

```bash
mkdir -p /volume1/docker/romm-project/
mkdir -p /volume1/docker/romm/resources
mkdir -p /volume1/docker/romm/redis-data
mkdir -p /volume1/docker/postgres-romm
```

## 2. Create a bridge network

The app and database need to reach each other by container name. Create a Docker bridge named `rommbridge`: [guide here](https://drfrankenstein.co.uk/step-3-setting-up-a-docker-bridge-network-in-container-manager/).

## 3. Generate the auth secret

```bash
openssl rand -hex 32
# -> 03a054b6ca27e0107c5eed552ea66bacd9f3a2a8a91e7595cd462a593f9ecd09
```

Keep the output. It becomes `ROMM_AUTH_SECRET_KEY` in your compose file. Don't lose it, because rotating invalidates every session and invite link.

## 4. Set up metadata provider credentials

Set these up before the first scan (see [Metadata Providers](../getting-started/metadata-providers.md)).

## 5. Docker Compose

This compose file is adapted for Synology. The database is reachable only over `rommbridge`, so it doesn't collide with the database servers built into DSM:

<!-- prettier-ignore -->
???+ example "docker-compose.yml"
    `yaml
        --8<-- "synology.docker-compose.yml"
    `

Replace placeholder passwords, API keys, and `ROMM_AUTH_SECRET_KEY` with your own before starting.

If you already run on MariaDB, keep your existing compose file, because the PostgreSQL database starts empty.

## 6. Launch

From the directory holding your compose file:

```bash
sudo docker compose up -d
```

The first start takes a few minutes while the database initialises, migrations run, and resources get seeded. Tail the logs:

```bash
sudo docker compose logs -f
```

Once startup reports it's listening, open `http://<nas-ip>:7676` in a browser. The Setup Wizard walks you through creating the first admin.

## Notes

- **Permissions**: make sure the UID/GID in your compose file has read-write on every host path you mounted. Synology's default `docker` user is often `1024:100`, and the `apps` user is `568`. Pick one and be consistent.
- **HTTPS**: put Synology's built-in reverse proxy (Control Panel → Login Portal → Advanced → Reverse Proxy) in front, or use the [Reverse Proxy](reverse-proxy.md) recipes.
- **Back up `/volume1/docker/romm` and your DB volume** before upgrading versions (see [Backup & Restore](backup-and-restore.md)).

## Troubleshooting

Common Synology problems:

- **"Page not found" on first open**: DSM hit it before first-run init finished. Wait until `docker compose logs -f` stops printing startup output.
- **Database connection errors**: check the database container is healthy (`docker ps` → status `healthy`), and that `DB_HOST` matches the database service name in compose.
- **Permission errors on assets/resources folders**: verify the UID/GID in the compose matches the owner of those host paths on the NAS (`ls -la /volume1/data/media/games/`).

More Synology-specific problems are covered in [Synology Troubleshooting](../troubleshooting/synology.md).

## Contributing

Originally adapted from [ChopFoo's guide](https://github.com/rommapp/docs). Suggestions welcome via PR.

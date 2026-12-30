---
title: ZAP-Hosting
description: One-click app on a ZAP-Hosting VPS
---

# ZAP-Hosting

ZAP-Hosting offers RomM as a one-click app for its Linux VPS. The app runs RomM and MariaDB as a Docker Compose project on your own server, with an HTTPS address and full root access. Plan for 2 GB of RAM or more, plus disk space for your library.

[![Deploy on ZAP-Hosting](../resources/zap-hosting/button.svg)](https://zap-hosting.com/en/romm-vps-hosting)

<!-- prettier-ignore -->
!!! note "Maintained by ZAP-Hosting"
    ZAP-Hosting maintains the app template. Report template or server issues to ZAP-Hosting support from your dashboard.

## What it deploys

- **romm**: `rommapp/romm:5.5`, behind a reverse proxy with a Let's Encrypt certificate. `REDIS_HOST` is unset, so the image starts its [embedded Valkey](redis-or-valkey.md).
- **romm-db**: `mariadb:13` (see [Databases](databases.md#mariadb)), reachable only inside the project

Separate named volumes hold `/romm/library`, `/romm/assets`, `/romm/resources`, `/romm/config`, `/redis-data` and MariaDB's data. `ROMM_AUTH_SECRET_KEY`, the database passwords and the admin password are generated at install and kept in the app's environment. `HASHEOUS_API_ENABLED` is on, as in the reference compose file.

The template creates the `admin` account before the web server starts and sets `DISABLE_SETUP_WIZARD=true`, so the setup wizard is never exposed.

## After deploy

1. Open the app's address and sign in as `admin`. The password is the value of `SERVICE_PASSWORD_ROMMADMIN` in the app's environment. The address can return a `502` for a minute or two while the first start runs its migrations.
2. Place ROMs in a supported [folder structure](../getting-started/folder-structure.md), with an upload in RomM or over SFTP. On the server, the library is the Docker volume whose name ends in `_romm-library`, and `docker volume inspect` prints its path.
3. Add [metadata provider](../getting-started/metadata-providers.md) credentials to the app's environment, then run a scan.

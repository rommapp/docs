---
title: Unraid
description: Install Unraid via the Community Apps template or the DCM plugin
---

# Unraid

Unraid has two supported install paths:

- **[Community Apps template](#community-apps-template)**: Install RomM and MariaDB as separate CA templates, which suits users who already manage containers one at a time
- **[Docker Compose Manager](#docker-compose-manager)**: Drop in the standard `docker-compose.yml` and manage it with the Compose plugin. This path is recommended if you're comfortable editing Compose files and want parity with other deployments

The template path runs on MariaDB, and the Compose path runs on PostgreSQL.

<!-- prettier-ignore -->
!!! warning "Back up `appdata` before updates"
    Tearing down the container wipes its resources directory (covers, screenshots, cached metadata). Mount `appdata` on a safe path or [back it up](backup-and-restore.md) before every upgrade.

<!-- prettier-ignore -->
!!! note "Only mounted paths are writable"
    Containers on Unraid usually run as `99:100` (`nobody:users`), which can only write to the paths you map. If you enable `ENABLE_SYNC_FOLDER_WATCHER` or `ENABLE_SYNC_PUSH_PULL`, add a path mapping for `/romm/sync`, or the sync folder watcher stays off. Download caches live in `/tmp/romm/cache` inside `docker.img`; set `ROMM_TMP_PATH` to a mapped folder to keep them off it.

---

## Community Apps template

### Prerequisites for CA

- [Community Apps plugin](https://forums.unraid.net/topic/38582-plug-in-community-applications/) installed
- A custom Docker bridge network so the app and MariaDB can talk to each other by container name. Without it, you'll hit DNS issues that are hard to tell apart from other problems.

```sh
docker network create romm
docker network ls  # confirm `romm` is listed
```

![console output](https://github.com/user-attachments/assets/bac31998-1911-4085-b115-8dd93d519b8b)

1. Install MariaDB

From **Apps** → search `mariadb`. Only the [official `mariadb`](https://hub.docker.com/_/mariadb) and [linuxserver/docker-mariadb](https://github.com/linuxserver/docker-mariadb/pkgs/container/mariadb) templates are supported, and the official one is preferred. If you point RomM at an existing MariaDB or MySQL server instead, check the [binary logging prerequisite](databases.md#binary-logging-and-trigger-privileges) before starting the app.

![community apps search results for MariaDB](https://github.com/user-attachments/assets/76f4b6ef-5b63-454f-9357-d2920b9afd0e)

Fill in the env vars (see the [MariaDB compose](databases.md#mariadb)). Set the network to **Custom: romm**.

![MariaDB environment variables](https://github.com/user-attachments/assets/a11906c5-25b2-46f1-906b-451a9ee39dca)

<!-- prettier-ignore -->
!!! warning "Network type"
    MariaDB's network type **must** be set to `Custom: romm`. Otherwise the app can't resolve its hostname.

2. Installation

From **Apps**, search `romm`, install the app labelled **OFFICIAL** (maintained by our team and always current).

![Official app](https://github.com/user-attachments/assets/57c4d47a-8604-4e8d-b05a-84dd68dda124)

Fill in env vars, ports, and paths per the [reference compose](../getting-started/quick-start.md). It selects PostgreSQL, so set `ROMM_DB_DRIVER=mariadb` and `DB_PORT=3306` for the MariaDB from step 1. Set the network type to `Custom: romm` here too.

![Docker tab](https://github.com/user-attachments/assets/4c4210c2-ed00-4790-a945-65cbe33620b0)

3. Done

Apply, head back to the **Docker** tab, and you should see both containers running. Access the app at the IP:port highlighted below.

![RomM and MariaDB running](https://github.com/user-attachments/assets/cba26de1-d2c9-4fff-88d8-bc7701f0dd88)

---

## Docker Compose Manager

### Prerequisites for DCM

- [Community Apps plugin](https://forums.unraid.net/topic/38582-plug-in-community-applications/)
- [Docker Compose Manager plugin](https://forums.unraid.net/topic/114415-plugin-docker-compose-manager/) from CA

    ![Docker Compose Addon](../resources/unraid/docker-compose.png)

After installing, a **Compose** section appears under the Docker Containers list on the Docker tab.

![Docker Compose Section](../resources/unraid/unraid-start.png)

1. Add the stack

**Add New Stack** → name it **RomM** → OK.

Click the gear icon → **Edit Stack** → **Edit Compose**.

![Edit Stack](../resources/unraid/edit-stack.png)

Paste the [reference `docker-compose.yml`](../getting-started/quick-start.md) and fill in your env vars (API keys, database creds, metadata providers). You can keep secrets in a separate `.env` file: edit the environment file via the gear icon.

![Edit Compose](../resources/unraid/unraid-compose.png)

![Edit Env](../resources/unraid/romm-env.png)

Save after each edit.

<!-- prettier-ignore -->
!!! warning "Folder structure"
    Make sure your library matches one of the [supported folder layouts](../getting-started/folder-structure.md) before scanning. Unraid users often forget this step.

2. Bring it up

Click **Compose Up**.

![Compose Up Working](../resources/unraid/docker-compose-loading.png)

Copy `IP:Port` from the container and open it in a browser. The first-run Setup Wizard should appear.

![Compose Up](../resources/unraid/docker-compose-up.png)

![Romm Setup](../resources/unraid/unraid-success.png)

---

## Video walkthroughs

These videos are community-made. Some UI screens have changed since, but they're still relevant for general debugging.

[DemonWarriorTech](https://www.youtube.com/@DemonWarriorTech): [How to Install RomM on Unraid (Beginner Friendly)](https://www.youtube.com/watch?v=Oo5obHNy2iw):

[![Unraid, DemonWarriorTech](https://img.youtube.com/vi/Oo5obHNy2iw/0.jpg)](https://www.youtube.com/watch?v=Oo5obHNy2iw)

[AlienTech42](https://www.youtube.com/@AlienTech42): [older install + debugging walkthrough](https://www.youtube.com/watch?v=ls5YcsFdwLQ). Install steps are out of date but the general-setup and debugging portions still hold.

[![Unraid, AlienTech42](https://img.youtube.com/vi/ls5YcsFdwLQ/0.jpg)](https://www.youtube.com/watch?v=ls5YcsFdwLQ)

## Unraid community support

The dedicated [Unraid forums support thread](https://forums.unraid.net/topic/149738-support-eurotimmy-romm-rom-manager-by-zurdi15/) is good for Unraid-specific questions that aren't in the Discord or docs.

## Shout-outs

Thanks to @Smurre95 and @sfumat0 for documenting this process and getting us listed in Community Apps!

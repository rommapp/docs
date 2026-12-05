---
title: Weeny.Cloud
description: One-click deployment of RomM on your Weeny.Cloud VM
---

# Weeny.Cloud

The Weeny.Cloud template installs RomM as a Docker Compose project on your VM and opens it at a private HTTPS address. Start with a 4 GB VM and allow disk space for your library and metadata.

[![Deploy on Weeny.Cloud](https://weeny.cloud/deploy-on-weeny-cloud.svg)](https://weeny.cloud/deploy/romm)

<!-- prettier-ignore -->
!!! note "Maintained by Weeny.Cloud"
    Weeny.Cloud maintains the template and the [deployment recipe](https://weeny.cloud/recipes/romm). Report installer or hosting issues to [Weeny.Cloud support](https://weeny.cloud/support).

## What it deploys

- **RomM** (`rommapp/romm:5.4.1`) serves the library over private HTTPS and uses the image's [embedded Valkey](redis-or-valkey.md) for sessions, caching, and background jobs.
- **MariaDB** (`mariadb:11.8.6`) stores RomM's database and is reachable only on the Compose network.

The `state` volume mounts at `/romm` for RomM's resources, assets, and configuration. The `redis` volume mounts at `/redis-data` for Valkey, and the `db` volume mounts at `/var/lib/mysql` for MariaDB. The installer mounts the VM's `/data/romm/library` directory separately at `/romm/library`.

On first install, the template generates the `ROMM_AUTH_SECRET_KEY`, the RomM database user's password, and the MariaDB root password. It keeps them in `/data/romm/config.env` on the VM and reuses them on subsequent runs. Keep that file private and include it in your backups.

## After deploy

1. Open the private HTTPS link from the deployment page and complete the setup wizard to create the first RomM owner account.
2. Connect to the VM over SSH and copy your ROMs into `/data/romm/library/roms` using a supported [folder structure](../getting-started/folder-structure.md).
3. Run a scan for one platform in RomM and open an imported entry. See [metadata providers](../getting-started/metadata-providers.md) for options to enrich your library.
4. Restart RomM and verify that the owner account and the imported entry are still there. Back up the library, the three Compose volumes, and `/data/romm/config.env` together.

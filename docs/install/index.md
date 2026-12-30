---
title: Install & Deploy
description: On Docker Compose, Unraid, Synology, TrueNAS, Kubernetes, Railway, Pethost, Cloudzy, Hostinger, CoreHost, ZimaOS, or NixOS
---

# Install & Deploy

RomM is distributed as a Docker image. Every supported deployment runs the same container, and the differences are in who manages it. The exception is [NixOS](nixos.md), which packages RomM natively.

## Pick your path

| If you're on…        | Start here                                                         |
| -------------------- | ------------------------------------------------------------------ |
| **Linux server/NAS** | [The canonical reference setup](../getting-started/quick-start.md) |
| **Unraid**           | [Community Apps template or DCM](unraid.md)                        |
| **Synology**         | [Container Manager + DSM-specific notes](synology.md)              |
| **TrueNAS**          | [App Catalog or YAML install](truenas.md)                          |
| **Kubernetes**       | [Community charts and gotchas](kubernetes.md)                      |
| **Railway**          | [Community one-click template](railway.md)                         |
| **Pethost**          | [One-click template](pethost.md)                                   |
| **Cloudzy**          | [One-click marketplace image](cloudzy.md)                          |
| **Hostinger**        | [One-click VPS application](hostinger.md)                          |
| **CoreHost**         | [Managed instance](corehost.md)                                    |
| **ZimaOS**           | [One-click install from the App Store](zimaos.md)                  |
| **Weeny.Cloud**      | [One-click deploy](weeny-cloud.md)                                 |
| **ZAP-Hosting**      | [One-click app on a VPS](zap-hosting.md)                           |

If none of those match, start with [Docker Compose](../getting-started/quick-start.md) and adapt as needed.

## Foundational pieces

Regardless of host platform, you'll make the same handful of decisions:

- **[Database](databases.md)**: PostgreSQL (default), MariaDB or MySQL
- **[In-memory store](redis-or-valkey.md)**: required for sessions + task queue, embedded or external
- **[Reverse proxy](reverse-proxy.md)**: Caddy, nginx, Traefik, or NPM. HTTPS is required for OIDC and PWA install.
- **[Backup & restore](backup-and-restore.md)**: Test it before you need it.

## After you're up and running

- **Configure metadata providers**: [Metadata Providers](../getting-started/metadata-providers.md)
- **Populate the library**: [Your First Scan](../getting-started/first-scan.md)
- **Add users**: [Invitations & Registration](../administration/invitations-and-registration.md)

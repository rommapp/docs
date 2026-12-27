---
title: Troubleshooting
description: Diagnose common issues by symptom
---

# Troubleshooting

## RomM won't start

- Container crashes immediately → check `docker logs romm`. If it's `invalid host in "tcp://..."`, you're on Kubernetes (see [Kubernetes Troubleshooting](kubernetes.md)).
- Database connection errors → verify `DB_HOST`/`DB_PASSWD` match your DB container, and that the DB has finished initialising (first run takes longer than you'd think). The container exits when it can't reach the database at boot, so give it a restart policy such as `restart: unless-stopped` to retry until the DB is up.
- `Invalid config.yml: <block> must be a dictionary` → a block in `config.yml` holds a plain value where it should hold settings, such as `netplay: true` (see [Configuration File](../reference/configuration-file.md)).
- A variable holds the text of its comment, or `OIDC_AUTH_PARAMS is not valid JSON` → quote empty values in `.env` as `KEY=""` and JSON values in single quotes (see [Environment Variables](../reference/environment-variables.md#docker-compose)).
- Startup fails on a read-only root filesystem → mount `/run` with `exec`, because s6-overlay runs its startup scripts from there and Docker's `--tmpfs /run` defaults to `noexec` (for example `--tmpfs /run:exec`).
- `Failed to run database migrations` with `You do not have the SUPER privilege and binary logging is enabled` → your MariaDB/MySQL server needs `log_bin_trust_function_creators = 1`, or the RomM database user needs the privilege granted (see [Databases → Binary logging and trigger privileges](../install/databases.md#binary-logging-and-trigger-privileges)).
- "Page not found" on first load → wait, because initial migrations and resource seeding take a minute.

## No Setup Wizard

- If you don't see the setup wizard when first connecting, and instead see a login screen, check if the version number in the bottom right is `0.0.0`. If it is, RomM is functional and accessible, but not configured correctly, and you will not be able to login, no matter what username and password you try.
- Ensure that you have modified `path/to/library`,`path/to/assets`, and `path/to/configs` in your `docker-compose.yml` so that they point to directories on the host.
- `/romm/library`, `/romm/assets`, and `/romm/config` should remain unchanged, as these refer to directories inside the docker container itself.

## Login issues

- Getting 403s → [Authentication Troubleshooting](authentication.md)
- OIDC redirect fails → [Authentication Troubleshooting → OIDC](authentication.md#oidc)
- Forgot the admin password → reset via DB or a fresh admin invite from another admin account.

## Scanning problems

- Scan ends immediately, no platforms found → [Scanning Troubleshooting](scanning.md)
- Platform not detected → check the folder name matches a slug or [folder name alias](../platforms/supported-platforms.md#folder-name-aliases) in [Supported Platforms](../platforms/supported-platforms.md), or add a `system.platforms` binding in [`config.yml`](../reference/configuration-file.md).
- Scan times out → [Scanning Troubleshooting](scanning.md)

## In-browser play

- EmulatorJS won't load/404 → [In-Browser Play Troubleshooting](in-browser-play.md) (on the slim image, cores come from a CDN at runtime, so a 404 usually means outbound networks are blocked).
- Netplay doesn't connect → [Netplay Troubleshooting](netplay.md) (the cause is usually a proxy that doesn't forward WebSockets)

## Emulator streaming

- Stream won't load, launch fails or the GPU isn't used → [Emulator Streaming Troubleshooting](emulator-streaming.md)

## Platform-specific

- [Synology Troubleshooting](synology.md): permission errors, DSM gotchas
- [Kubernetes Troubleshooting](kubernetes.md): the `enableServiceLinks` fix and related

## Still stuck?

- [GitHub issues](https://github.com/rommapp/romm/issues): search first, then open if you've got a reproducible bug.
- [Discord](https://discord.gg/romm): `#help` channel, staffed by the community and maintainers

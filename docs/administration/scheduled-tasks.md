---
title: Scheduled Tasks
description: Runs tasks in the background, reschedule and trigger them on demand
---

# Scheduled Tasks

RomM runs background work through RQ (Redis Queue). Tasks fall into four categories:

- **Scheduled**: cron-driven, run on their own
- **Watcher**: triggered by filesystem events
- **Manual**: user-triggered from the UI or API
- **Enqueued**: side effects of user actions (a scan on the `/scan` page, a metadata refresh on a ROM edit, etc.)

## The full table

--8<-- "scheduled-tasks.md"

## Configuring cadence

Every scheduled task takes a standard 5-field cron expression:

- `0 3 * * *`: 3 AM daily
- `0 */6 * * *`: every 6 hours, on the hour
- `*/30 * * * *`: every 30 minutes
- `0 2 * * 0`: 2 AM every Sunday

Set the env var and restart the container. The scheduler picks up the new schedule as soon as RomM is back. An expression that doesn't parse leaves the task unscheduled, and the startup log names the task and the rejected expression.

## Enabling a scheduled task

Most tasks have an `ENABLE_*` environment variable, like `ENABLE_SCHEDULED_UPDATE_LAUNCHBOX_METADATA=true` which enables the LaunchBox sync. Set both the enable var and its cron var, since a task with an empty cron string has nothing to schedule and stays unscheduled even when enabled.

Unlike other tasks, **build recommendations index** ships enabled, because the [recommendation](../using/recommendations.md) sections read that index and similar games sits empty without it. Setting `ENABLE_SCHEDULED_BUILD_RECOMMENDATIONS=false` stops the nightly rebuild, but doesn't hide either section. Users turn those off in their own settings.

The housekeeping tasks (netplay cleanup, upload tmp cleanup, ZIP cache cleanup, sync session cleanup, snapshot pruning) also ship enabled. Each has an `ENABLE_SCHEDULED_CLEANUP_*` var to turn it off and a matching `SCHEDULED_CLEANUP_*_CRON` to move it. With upload tmp cleanup off, abandoned chunked uploads stay in `tmp/uploads` under `ROMM_TMP_PATH` (or the resources folder when that's unset) until you delete them. Check the [env var reference](../reference/environment-variables.md) for the full list. Snapshot pruning has its own pair, `ENABLE_SCHEDULED_PRUNE_SNAPSHOTS` and `SCHEDULED_PRUNE_SNAPSHOTS_CRON`, and drops the [save sync](../using/saves-and-states.md) branches older than `SNAPSHOT_BRANCH_LIFETIME_DAYS`.

The LaunchBox and Switch TitleDB updates each build a SQLite file under `resources/metadata/` that scans read in place, so neither dump takes up memory in Valkey.

A few tasks follow other settings instead of an `ENABLE_*` var:

- **Scheduled audit log cleanup** removes [events](audit-log.md) older than `AUDIT_LOG_RETENTION_DAYS` (90 by default) every day at 04:30, and doesn't run at all when that var is `0`, which keeps events forever.
- **Scheduled streaming session reaper** runs every minute, but only while [emulator streaming](../using/emulator-streaming.md) is enabled, and stops sessions whose player stopped sending heartbeats.
- **Scheduled conversion cache cleanup** removes expired [converted downloads](library-conversion.md#the-conversion-cache) every day at 04:00.
- **Convert library** is manual only, and can only run with `ROM_CONVERTO_ENABLED=true` (see [Library Conversion](library-conversion.md)).
- **Recompute ROM sort keys** is manual, and also queues itself at startup when [`sorting.articles`](../reference/configuration-file.md#sortingarticles) has changed since the keys were last computed.

## Triggering a task manually

### From the Administration page

**Administration → Tasks** lists every task with its status and a way to run it. Anyone with the `tasks.run` scope can fire one off, scheduled tasks included, which saves waiting for the next cron tick after a config change.

### From the API

```http
POST /api/tasks/run/{task_name}
Authorization: Bearer <token-with-tasks.run>
```

The call answers `503` when no task worker is running to pick the job up. Some tasks, such as Convert library, are **single-instance**: asking to run one while it's already queued or running returns `409 Conflict` instead of queueing a second copy.

Library scans have their own endpoint, `POST /api/tasks/scan`, for clients that authenticate with a token rather than a session cookie. Its optional JSON body takes the same options as the `scan` socket event, and an empty body queues a quick scan of the whole library with every enabled metadata source:

```http
POST /api/tasks/scan
Authorization: Bearer <token-with-tasks.run>
Content-Type: application/json

{"type": "quick", "platforms": [12], "apis": ["igdb", "ss"]}
```

The body also accepts `platform_fs_slugs`, `roms_ids` and `launchbox_remote_enabled`, and rejects unknown keys with `422`. It answers `202` with the queued job, `409` while another scan is in flight, and `503` when no scan worker is running.

### Destructive tasks

A task that deletes or replaces files in your library is flagged `destructive` in the task list (`GET /api/tasks`), and the UI asks you to type a confirmation before running it. Convert library is one, since it deletes each original once its converted copy is in place. The API doesn't ask for a confirmation, so a script that calls one runs it straight away.

## Monitoring tasks

- **Live**: Administration → Tasks page shows every task's current status (queued, running, idle, failed).
- **API**: `GET /api/tasks/status` for a JSON summary. Wire this to an uptime monitor if you want alerts.
- **Logs**: run `docker logs romm` and look for `rq.worker` lines.

A task that's been "running" for hours is usually a scan that hit `SCAN_TIMEOUT`, and the logs will say so. Tasks that fail leave a stack trace in the container logs, and the RQ `failed` queue retains the last few for inspection.

## Tuning for small hosts

On a Raspberry Pi or NAS with 2 GB of RAM and/or a single CPU core:

- Raise the cron intervals (daily → weekly) for the nightlies
- Set `SCAN_WORKERS=1` and `WEB_SERVER_CONCURRENCY=1`
- Enable the watcher but raise `RESCAN_ON_FILESYSTEM_CHANGE_DELAY` to 30+ minutes
- Disable image conversion if you don't care about WebP (`ENABLE_SCHEDULED_CONVERT_IMAGES_TO_WEBP=false`)
- On a big library, set `ENABLE_SCHEDULED_BUILD_RECOMMENDATIONS=false` to skip the nightly build

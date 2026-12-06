---
title: Redis or Valkey
description: Session storage, task queue, metadata caching and pubsub
---

# Redis/Valkey

A Redis-protocol server is needed for session storage, the background task queue (RQ), metadata and heartbeat caching, and socket.io pubsub when running multiple replicas. The LaunchBox and Switch TitleDB dumps live in SQLite files under `resources/metadata/` instead. Both Redis and Valkey (the open-source fork) are supported.

## Embedded

The default `full-image` container runs an embedded Valkey instance and needs no `REDIS_*` env vars. Data is persisted to `/redis-data` inside the container. The reference compose mounts this to a Docker volume (`romm_redis_data`). Don't skip the volume, or you'll lose in-flight tasks on every `docker compose up -d`.

With `REDIS_SAVE_POLICY` unset, the embedded Valkey snapshots on its own default policy (`3600 1 300 100 60 10000`). Set it to `<seconds> <changes>` pairs to change that, or to an empty value (`REDIS_SAVE_POLICY=""`) to turn snapshots off. Valkey shuts down on `docker stop` even when it can't write its exit snapshot, such as with a read-only `/redis-data`.

## External container

```yaml
services:
    romm:
        environment:
            - REDIS_HOST=romm-redis
            - REDIS_PORT=6379
            - REDIS_PASSWORD=<strong-password>
        depends_on:
            romm-redis:
                condition: service_healthy

    romm-redis:
        image: valkey/valkey:7-alpine # or redis:7-alpine, identical command/volume
        command:
            [
                "valkey-server",
                "--requirepass",
                "<strong-password>",
                "--appendonly",
                "yes",
            ]
        volumes:
            - redis_data:/data
        healthcheck:
            test: ["CMD", "valkey-cli", "-a", "<strong-password>", "ping"]
            interval: 10s

volumes:
    redis_data:
```

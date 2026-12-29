---
title: Observability
description: Logs, error tracking and telemetry
---

# Observability

These tools show what RomM is doing, which helps most when debugging a scan or task. The observability stack includes:

- **Container logs**: always available, the first stop
- **`/api/heartbeat/live`** endpoint: a lightweight check that the server is up, for uptime monitors
- **`/api/heartbeat`** endpoint: config summary and provider health
- **Sentry**: opt-in error tracking with stack traces
- **OpenTelemetry**: opt-in distributed tracing + metrics

## Logs

```yaml
environment:
    - LOGLEVEL=INFO # DEBUG | INFO | WARNING | ERROR
    - FORCE_COLOR=0 # 1 to force colour even when not a TTY
    - NO_COLOR=1 # 1 to disable colour entirely
```

`INFO` is the default and the sane choice for production. Drop to `DEBUG` only while debugging a specific issue, because `DEBUG` is chatty.

### Reading logs

Log lines are prefixed with module + timestamp:

```text
INFO:     [RomM][scan_handler][2026-04-18 11:37:40]   Identified as PlayStation 🎮
ERROR:    [RomM][ra_handler][2026-04-18 11:48:55]    Invalid RetroAchievements API key
WARNING:  [RomM][config_manager][2026-04-18 12:01:12] config.yml not found, using defaults
```

Some useful grep commands:

```sh
docker logs romm 2>&1 | grep ERROR
docker logs romm 2>&1 | grep -iE 'auth|oidc|oauth'
docker logs romm 2>&1 | grep -iE 'scan_handler.*Identified'
```

### In-app logs viewer

RomM also tails the server log live in the UI, with a filter by module (scan handler, auth, config manager, etc.), so you can watch a scan or debug an auth issue without shelling into the container. Access is gated on the `logs.read` scope.

To turn it off for everyone (admins included), set:

```yaml
environment:
    - DISABLE_LOGS_VIEWER=true
```

This also disables the `GET /api/logs` endpoint that backs it. The container logs above are unaffected.

### Audit log

The [audit log](audit-log.md) records what users did, such as who downloaded or played what, who changed the library, and who signed in or failed to. It's stored in the database rather than the container log, so it survives restarts, and admins can read it even with `DISABLE_LOGS_VIEWER=true`.

## `/api/heartbeat/live`

Point your uptime monitor at this endpoint. It needs no login, and returns `200` with `{"status": "ok"}` while the API process is running. The database, Valkey and the disk aren't checked, so polling it often costs little, but it still returns `200` when one of them is down.

```bash
curl -fsS https://demo.romm.app/api/heartbeat/live > /dev/null \
  && echo "up" \
  || echo "down"
```

The Docker image uses this endpoint as its `HEALTHCHECK`, so `docker ps` shows whether the container is healthy, and Compose services can wait for it with `condition: service_healthy`. The check allows 5 minutes for database migrations at startup before it counts failures. On Kubernetes, use the endpoint as the liveness probe.

## `/api/heartbeat`

This single-request endpoint returns health and config information. It works when not logged in, though some fields only appear for authenticated callers.

```http
GET /api/heartbeat
```

The response lists the platform folders on disk for callers who may see them, which means reading the disk on each request. Use [`/api/heartbeat/live`](#apiheartbeatlive) for frequent polling instead.

Per-metadata provider health:

```http
GET /api/heartbeat/metadata/[igdb/ss/ra/...]
```

Use it when a scan is matching poorly and you want to know whether a provider is down on their side or misconfigured on yours.

## Sentry

Opt-in error tracking:

```yaml
environment:
    - SENTRY_DSN=https://abc123@sentry.example.com/42
```

What's sent:

- Stack traces for unhandled exceptions
- Per-request timing on slow endpoints
- Redacted URL parameters (secrets stripped)

What's not sent: ROM filenames, user credentials, metadata provider API keys. Sensitive parameters are filtered before reporting.

## OpenTelemetry

If you're already using OpenTelemetry with your other apps and want unified observability:

```yaml
environment:
    - OTEL_ENABLED=true
    - OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4317
    - OTEL_SERVICE_NAME=romm
    - OTEL_RESOURCE_ATTRIBUTES=deployment.environment=prod
```

Standard [OTEL env vars](https://opentelemetry.io/docs/specs/otel/protocol/exporter/) apply. The app emits:

- **Traces**: HTTP request spans, DB query spans, RQ job spans
- **Metrics**: request counts, durations, queue depth, scan progress
- **Logs**: structured log correlation with trace IDs

Exporters:

- OTLP gRPC (default, port `4317`)
- OTLP HTTP (port `4318`): set `OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf`.

Send to an OpenTelemetry Collector, then fan out to Tempo/Jaeger/Honeycomb/Datadog/Grafana/whatever you run.

## Task status

Live task state is also exposed programmatically:

```http
GET /api/tasks/status
Authorization: Bearer <token-with-tasks.run>
```

It returns an array of every scheduled/manual/watcher task with current status (`idle`, `queued`, `running`, `failed`) and last run time. Scrape this into your monitoring to alert on "Folder Scan hasn't run in 48 hours", which usually means RQ workers are dead.

## Anti-patterns

- **Don't parse unstructured log lines** for metrics (use OTEL instead)
- **Don't log at DEBUG in production** because the volume is real and scans will drown in it
- **Don't scrape HTML pages for health checks**, because HTML changes between versions while the API endpoint is stable

## Minimum recommended stack

- Default `INFO` logs into the container logs, forwarded to Loki/Promtail/whatever you already run
- `/api/heartbeat/live` hit every 60 seconds from Uptime Kuma/Gatus

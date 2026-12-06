---
title: API Reference
description: Catalogue of the API. Authoritative interactive docs live on each instance.
---

## Interactive docs

Every RomM instance hosts two renderings of its own spec:

- **Swagger UI** at `{romm_url}/api/docs`: explore + try endpoints inline
- **ReDoc** at `{romm_url}/api/redoc`: cleaner reading layout

The raw spec:

```text
{romm_url}/openapi.json
```

For code generation, see [Consuming OpenAPI](openapi.md).

## Paging and listing ROMs

Paginated routes take `limit` and `offset`, and `limit` tops out at `1000`, so a larger value returns `422`. Page through a large library instead of asking for it in one request.

`GET /api/roms` has a few parameters that keep responses small:

| Parameter                | Effect                                                                                                                                                                                                      |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `with_provider_metadata` | `false` leaves every provider's raw `*_metadata` field `null`. `manual_metadata` and the merged `metadatum` are always included                                                                             |
| `rom_ids`                | Repeated up to 500 times, returns exactly those ROMs in the order given and leaves out any the caller can't see or that don't exist. Filters don't apply, and the page has no total                         |
| `platforms_logic`        | `any` (the default) returns ROMs on any of the `platform_ids`, and `none` leaves those platforms out. A ROM has one platform, so `all` returns `422`. Smart collections can store `platforms_logic: "none"` |

The values for the gallery's filter dropdowns come from `GET /api/roms/filter-values`, which needs `roms.read`. It takes the scope parameters (`search_term`, `platform_ids`, `platforms_logic`, `collection_id`, `virtual_collection_id` and `smart_collection_id`), ignores every other filter so that picking a value never empties its own dropdown, and lists only ROMs the caller can see.

## Starting a scan

Clients that authenticate with a token rather than a session cookie can queue a library scan with `POST /api/tasks/scan`, which needs the `tasks.run` scope and takes the same `ScanPayload` body as the `scan` socket event (see [WebSockets → Scans](websockets.md#scans)). Leave the body out for a quick scan of the whole library:

```bash
curl -X POST https://demo.romm.app/api/tasks/scan \
     -H "Authorization: Bearer rmm_..." \
     -H "Content-Type: application/json" \
     -d '{"type": "unmatched", "platforms": [12], "apis": ["igdb", "ss"]}'
```

| Status | Meaning                                                                                     |
| ------ | ------------------------------------------------------------------------------------------- |
| `202`  | Queued. The response's `task_id` can be followed on `GET /api/tasks/{task_id}`              |
| `409`  | A library scan is already queued or running. A scan limited to `roms_ids` is still accepted |
| `422`  | The body has an unknown key or an invalid value                                             |
| `503`  | No scan worker is running, so the scan can't be queued                                      |

`POST /api/tasks/run/{task_name}` likewise returns `409` when a single-instance task such as Convert library is already queued or running. In `GET /api/tasks`, destructive tasks such as Convert library (which replaces the original files) carry `destructive: true`, so a client can ask for confirmation before running one.

## WebSockets

Alongside REST, two socket.io endpoints cover live-update and coordination use cases (see [WebSockets](websockets.md)).

## Versioning

The API follows SemVer along with the rest of RomM:

- **Breaking changes only in major versions.** Endpoint removal, required-parameter changes, incompatible response-schema shifts
- **Minor versions add** endpoints, optional parameters, optional response fields.
- **Patch versions fix** bugs without schema changes.

## See also

- [API Authentication](api-authentication.md): auth modes in detail
- [Consuming OpenAPI](openapi.md): codegen + schema validation
- [WebSockets](websockets.md): socket.io endpoints
- [Client API Tokens](client-api-tokens.md): recommended companion-app auth
- [Device Sync Protocol](device-sync-protocol.md): sync endpoints in depth

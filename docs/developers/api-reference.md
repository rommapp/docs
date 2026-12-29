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

`char_index` groups the results so a client can draw section headers or a jump bar. Each group maps to the position of its first game, in the order the results are sorted:

| `order_by`                                | Groups                                                          |
| ----------------------------------------- | --------------------------------------------------------------- |
| `name` and other text fields              | First letter                                                    |
| `platform_id`                             | Platform name                                                   |
| `created_at`, `updated_at`, `last_played` | Year, in the time zone given by `utc_offset` (minutes from UTC) |
| `first_release_date`                      | Year, in UTC                                                    |
| `average_rating`                          | Ranges of 10                                                    |
| `fs_size_bytes`, `hltb_main_story`        | Size or length ranges                                           |
| `rating`, `difficulty`                    | Each value                                                      |

Games without a value are grouped under `Unknown`. Send `with_char_index=false` when you don't need the groups, because working them out takes time.

A search that takes longer than 15 seconds returns `503`. Ask for a more specific term rather than retrying the same one.

## Listing media files

`GET /api/roms/media` lists the media files stored for up to 500 `rom_ids`, a `platform_id`, or both, and requires the `roms.read` scope. Each file is listed with its type, size, format and modification time, so a client can work out what to download without a request per file. Only the copy shown for each type is listed, unless you send `include_shadowed=true`.

## Request limits

| Request                                     | Limit                  | Over the limit |
| ------------------------------------------- | ---------------------- | -------------- |
| JSON body                                   | 1 MiB                  | `413`          |
| `POST /api/sync/negotiate`                  | 8 MiB and 10,000 saves | `413` or `422` |
| ROM IDs in a bulk action's body             | 50,000                 | `422`          |
| Most other lists, such as a filter's values | 1,000                  | `422`          |

File uploads have separate limits (see [Uploads](../using/uploads.md)). A `422` response lists at most 20 errors and doesn't repeat the values you sent.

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

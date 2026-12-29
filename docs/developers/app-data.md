---
title: App Data
description: Private per-user storage for third-party apps
---

# App Data

App data is a private key-value store on each user's account. An app can keep small files there, such as an emulator config, a controller map or a console identity, and fetch them on any device the user signs in from. The server never reads the contents.

## Endpoints

| Method   | Path                                          | Scope      | Description                                                                                |
| -------- | --------------------------------------------- | ---------- | ------------------------------------------------------------------------------------------ |
| `GET`    | `/api/users/me/appdata`                       | `me.read`  | List stored values and the space used. Filter with `namespace`                             |
| `GET`    | `/api/users/me/appdata/{namespace}/{key}`     | `me.read`  | Download a value                                                                           |
| `PUT`    | `/api/users/me/appdata/{namespace}/{key}`     | `me.write` | Store the raw request body. Returns `201` for a new key, or `200` when it replaces a value |
| `DELETE` | `/api/users/me/appdata/{namespace}/{key}`     | `me.write` | Delete a value                                                                             |
| `GET`    | `/api/users/me/appdata-pinned/{content_hash}` | `me.read`  | Download the value a save was made with                                                    |

```bash
curl -X PUT https://demo.romm.app/api/users/me/appdata/my-app/controls.json \
     -H "Authorization: Bearer rmm_..." \
     -H "Content-Type: application/octet-stream" \
     --data-binary @controls.json
```

## Namespaces and keys

Namespaces and keys start with a lowercase letter or a digit, followed by lowercase letters, digits, `.`, `_` or `-`. A namespace can have up to 64 characters and a key up to 128.

Use your app's client ID as the namespace, unless the data is meant to be shared. Console identities go under `identity/<platform slug>`, such as `identity/3ds`.

<!-- prettier-ignore -->
!!! warning "Namespaces aren't an access boundary"
    **Don't store secrets that the user's other apps shouldn't see.**

A client with the `me.read` scope can read every one of the user's namespaces, and one with `me.write` can change them. This is how two apps can share a console identity.

## Avoiding overwrites

Downloads and uploads return an `ETag`, which is the MD5 hash of the value in quotes. Send it back to make a request conditional:

| Header             | On              | Effect                                                          |
| ------------------ | --------------- | --------------------------------------------------------------- |
| `If-None-Match`    | `GET`           | Returns `304` if the value hasn't changed                       |
| `If-Match`         | `PUT`, `DELETE` | Returns `412` if the stored value has changed since you read it |
| `If-None-Match: *` | `PUT`           | Returns `412` if a value is already stored under the key        |

## Limits

- One value can be up to 1 MiB, or `MAX_ASSET_UPLOAD_SIZE_BYTES` if that's lower.
- A user's values can add up to `APPDATA_MAX_USER_BYTES` (see [Environment Variables](../reference/environment-variables.md#assets)).
- A user can store up to 1,000 values.

An upload that goes over any of these limits gets a `413`. The limits in force are returned as `max_value_bytes` and `max_bytes` when you list values.

## Linking a save to a value

Some saves only load with the console identity they were made with. Send that value's MD5 hash as `appdata_hash` on `POST /api/saves` or `PUT /api/saves/{id}`, and the save's API responses include it from then on.

If the value is stored when the save records its hash, the server keeps a copy for as long as one of the user's saves records it. You can still download it from `/api/users/me/appdata-pinned/{content_hash}` after the original is replaced or deleted.

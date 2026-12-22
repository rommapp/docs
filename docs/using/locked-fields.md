---
title: Locked Fields
description: Keep your own edits when a game is scanned or rematched
---

# Locked Fields

A locked field keeps its value when the game is scanned, matched to a different provider entry or unmatched. This is what protects a title you corrected or a cover you picked from being replaced by a provider's.

Five fields can be locked:

| Field       | Name in the API   |
| ----------- | ----------------- |
| Name        | `name`            |
| Summary     | `summary`         |
| Cover       | `url_cover`       |
| Screenshots | `url_screenshots` |
| Manual      | `url_manual`      |

Every scan type respects locks, **Complete** scans included. A locked name also keeps its custom sort name.

## Fields that lock themselves

Changing a game's name, summary, cover or manual by hand locks that field, and so does uploading a cover or a manual. Screenshots only lock when you ask for it.

Matching a game to a provider entry doesn't lock anything, because those values come from the provider.

## Unlocking

Unlock a field to let providers fill it again. The current value stays until the next scan or match that updates it.

Some actions unlock a field for you, since they give up the value you chose:

- Removing the cover unlocks the cover.
- Deleting the manual, or downloading the provider's copy again, unlocks the manual.

## Locking many games at once

Fields can be locked or unlocked on one game, on a selection of games, or on a whole platform. A platform-wide lock covers the games that are there at the time. Games added later start unlocked.

## API

| Method | Path                  | Scope        | Description                                 |
| ------ | --------------------- | ------------ | ------------------------------------------- |
| `POST` | `/roms/locks`         | `roms.write` | Lock or unlock fields on many games         |
| `POST` | `/roms/locks/summary` | `roms.read`  | Count how many games have each field locked |

`/roms/locks` takes a list of `fields` and a `locked` boolean. Both endpoints take `rom_ids` or a `platform_id` to choose the games.

<!-- prettier-ignore -->
!!! warning
    Always send `rom_ids` or a `platform_id` to `/roms/locks`. Without either, the change applies to every game in the library.

For a single game, `PUT /roms/{id}` takes `lock_fields` and `unlock_fields`, each a JSON array of field names. To change a value without locking it, name the field in `unlock_fields`. A game's current locks are returned as `locked_fields`.

## Related

- [Metadata Providers](../getting-started/metadata-providers.md#priority-and-conflict-resolution): how unlocked fields get their values
- [Scanning & Watcher](../administration/scanning-and-watcher.md): the scan types and what each one updates

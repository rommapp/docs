---
title: Smart Collections
description: Rule-based collections that auto-populate from your library
---

# Smart Collections

A **smart collection** is a collection defined by filter criteria instead of hand-picked games. You set filters ("SNES games tagged RPG", "Zelda franchise", "playable in the browser") and RomM keeps the list in sync as you add ROMs and edit metadata.

For hand-curated collections, see [Collections](collections.md), and for auto-generated groupings, see [Virtual Collections](virtual-collections.md).

## How filters work

A smart collection holds a fixed set of filter fields (it isn't a generic rule engine). Each field accepts one or more values, and multi-value fields take a `<field>_logic` companion that picks `any` (OR), `all` (AND) or `none` (NOT) within that field. Different fields are always combined with AND.

This model has some limits:

- **No top-level OR.** You can't express "Franchise = Zelda OR Title contains 'zelda'". Different fields always AND.
- **One operator per field.** You can leave out the RPG genre with `genres_logic: none`, but you can't ask for one genre and leave out another in the same collection.
- **No nesting.** A smart collection can't filter on another smart collection.

## Supported fields

### Multi-value

Each takes one or more values. All (except `platform_ids`) also accept a `<field>_logic` companion of `any` (OR, the default), `all` (AND) or `none` to leave out games with any of the listed values. `platform_ids` takes `platforms_logic` instead, which accepts `any` (the default) and `none`.

| Field                | Matches                                                |
| -------------------- | ------------------------------------------------------ |
| `platform_ids`       | One or more platforms                                  |
| `genres`             | Game genres                                            |
| `franchises`         | Franchises                                             |
| `collections`        | Membership in named collections                        |
| `companies`          | The combined company credit                            |
| `publishers`         | Publishers specifically                                |
| `developers`         | Developers specifically                                |
| `age_ratings`        | ESRB / PEGI categorical labels                         |
| `regions`            | Region tags                                            |
| `languages`          | Language tags                                          |
| `tags`               | Arbitrary filename tags                                |
| `release_types`      | [Release types](#release-types)                        |
| `statuses`           | Your play status, or `no_status` for games without one |
| `player_counts`      | Supported player counts                                |
| `metadata_providers` | Which provider matched the game                        |

### Boolean

| Field            | Matches                                                                        |
| ---------------- | ------------------------------------------------------------------------------ |
| `matched`        | Games a metadata provider matched                                              |
| `verified`       | Games with a verified match                                                    |
| `favorite`       | Your favourites                                                                |
| `duplicate`      | Games with more than one version                                               |
| `playable`       | Platforms with a browser player                                                |
| `has_ra`         | Games with a [RetroAchievements](retroachievements.md) set                     |
| `has_saves`      | Games you have a save for                                                      |
| `has_states`     | Games you have a state for                                                     |
| `has_soundtrack` | Games with tracks in the [Jukebox](jukebox.md)                                 |
| `missing`        | Games flagged missing from the filesystem                                      |
| `physical`       | [Physical games](physical-games.md), entries with no file on disk              |
| `metadata_only`  | Games with no file that were imported from a [Steam library](steam-library.md) |
| `owned_on_steam` | Games your linked [Steam account](steam-library.md) owns                       |

### Single-value

| Field                                        | Matches                                         |
| -------------------------------------------- | ----------------------------------------------- |
| `search_term`                                | A [search](index.md#search) of the game's names |
| `collection_id`, `virtual_collection_id`     | Membership in one specific collection           |
| `hltb_main_story_min`, `hltb_main_story_max` | A [game length](#game-length) range             |
| `release_year_min`, `release_year_max`       | A [release year](#release-year) range           |
| `average_rating_min`, `average_rating_max`   | A [rating](#rating) range                       |

## Game length

Lengths come from [HowLongToBeat](../getting-started/metadata-providers.md#howlongtobeat), so you need `HLTB_API_ENABLED=true` and a scan that matched the game. It's main story time, and you can set a floor, a ceiling, or both. The gallery sorts and filters by it too, without needing a collection. Games HowLongToBeat never matched have no length at all and drop out of a length filter entirely.

## Release year

Pick a decade in the gallery's filter drawer, or type the first and last year yourself. Use the same year for both to see a single year, or leave one empty to keep that end open. Both years are included in the range. Games without a release date are left out while a release year is set.

## Rating

Set a minimum, a maximum, or both in the gallery's filter drawer. The rating is the average across your metadata providers, on a scale of 0 to 100. Games without a rating are left out while a rating range is set.

## Release types

A release type says what kind of release a game is, when it isn't a standard retail one. Some types are read from the tags in the file name:

| Type          | Read from                                                                         |
| ------------- | --------------------------------------------------------------------------------- |
| `hack`        | `(Hack)`, `[h1]`                                                                  |
| `translation` | [Fan translation](../getting-started/metadata-providers.md#fan-translations) tags |
| `prototype`   | `(Proto)`, `(Beta)`, `(Alpha)`                                                    |
| `homebrew`    | `(Homebrew)`                                                                      |
| `unlicensed`  | `(Unl)`                                                                           |

The other types can only be set by hand: `color_patch`, `fan_game`, `total_conversion`, `randomizer`, `demake`, `port`, `utility` and `tech_demo`. A list you set yourself replaces the types read from the file name. Over the API, set `release_types` in `raw_manual_metadata` on `PUT /api/roms/{id}`.

## Examples

### "SNES RPGs I'm playing or haven't started"

```text
Platform: snes
Genre: RPG
Status: Now Playing, No status
```

`No status` matches games you haven't given a status.

### "Arcade games playable in browser"

```text
Platform: arcade
Playable in browser: yes
```

### "Short games I own physically and haven't started"

```text
Physical: yes
Status: No status
Main story: up to 8 hours
```

### "Zelda franchise"

```text
Franchise: The Legend of Zelda
```

To match by title instead, use `Title: zelda`. You can't OR the two together in one collection (different fields always AND).

## Public / private

Smart collections use the same visibility model as standard collections:

- **Private**: only you see it. Personal-data fields (Status, Owned on Steam) only make sense here.
- **Public**: everyone on the instance sees it. _Your_ personal-data filters still apply, so a public smart collection filtering on Status will reflect _your_ statuses for every viewer.

## Refresh behaviour

Smart collections refresh when ROMs are added, removed, or edited, and on scan, so you don't need to refresh them manually.

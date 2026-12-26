---
title: Smart Collections
description: Rule-based collections that auto-populate from your library
---

# Smart Collections

A **smart collection** is a collection defined by filter criteria instead of hand-picked games. You set filters ("SNES games tagged RPG", "Zelda franchise", "playable in the browser") and RomM keeps the list in sync as you add ROMs and edit metadata.

For hand-curated collections, see [Collections](collections.md), and for auto-generated groupings, see [Virtual Collections](virtual-collections.md).

## How filters work

A smart collection holds a fixed set of filter fields (it isn't a generic rule engine). Each field accepts one or more values, and multi-value fields take a `<field>_logic` companion that picks `any` (OR) or `all` (AND) within that field. Different fields are always combined with AND.

This model has some limits:

- **No top-level OR.** You can't express "Franchise = Zelda OR Title contains 'zelda'". Different fields always AND.
- **Negation only for platforms.** `platforms_logic: none` leaves out the listed platforms, and every other filter is inclusion-only, so there's no "Status is not Complete" or "exclude Genre RPG".
- **No nesting.** A smart collection can't filter on another smart collection.

## Supported fields

### Multi-value

Each takes one or more values. All (except `platform_ids`) also accept a `<field>_logic` companion of `any` (OR, the default) or `all` (AND). `platform_ids` takes `platforms_logic` instead, either `any` (the default) or `none` to match every platform except the listed ones.

| Field                | Matches                                      |
| -------------------- | -------------------------------------------- |
| `platform_ids`       | One or more platforms                        |
| `genres`             | Game genres                                  |
| `franchises`         | Franchises                                   |
| `collections`        | Membership in named collections              |
| `companies`          | The combined company credit                  |
| `publishers`         | Publishers specifically                      |
| `developers`         | Developers specifically                      |
| `age_ratings`        | ESRB / PEGI categorical labels               |
| `regions`            | Region tags                                  |
| `languages`          | Language tags                                |
| `tags`               | Arbitrary filename tags                      |
| `statuses`           | Your play status (backlogged, playing, etc.) |
| `player_counts`      | Supported player counts                      |
| `metadata_providers` | Which provider matched the game              |

### Boolean

| Field            | Matches                                                           |
| ---------------- | ----------------------------------------------------------------- |
| `matched`        | Games a metadata provider matched                                 |
| `verified`       | Games with a verified match                                       |
| `favorite`       | Your favourites                                                   |
| `duplicate`      | Games with more than one version                                  |
| `playable`       | Platforms with a browser player                                   |
| `has_ra`         | Games with a [RetroAchievements](retroachievements.md) set        |
| `has_saves`      | Games you have a save for                                         |
| `has_states`     | Games you have a state for                                        |
| `has_soundtrack` | Games with tracks in the [Jukebox](jukebox.md)                    |
| `missing`        | Games flagged missing from the filesystem                         |
| `physical`       | [Physical games](physical-games.md), entries with no file on disk |

### Single-value

| Field                                        | Matches                                            |
| -------------------------------------------- | -------------------------------------------------- |
| `search_term`                                | Case-insensitive substring match against the title |
| `collection_id`, `virtual_collection_id`     | Membership in one specific collection              |
| `hltb_main_story_min`, `hltb_main_story_max` | A [game length](#game-length) range                |
| `release_year_min`, `release_year_max`       | A [release year](#release-year) range              |
| `average_rating_min`, `average_rating_max`   | A [rating](#rating) range                          |
| `fs_size_bytes_min`, `fs_size_bytes_max`     | A [file size](#file-size) range, in bytes          |

## Game length

Lengths come from [HowLongToBeat](../getting-started/metadata-providers.md#howlongtobeat), so you need `HLTB_API_ENABLED=true` and a scan that matched the game. It's main story time, and you can set a floor, a ceiling, or both. The gallery sorts and filters by it too, without needing a collection. Games HowLongToBeat never matched have no length at all and drop out of a length filter entirely.

## Release year

Pick a decade in the gallery's filter drawer, or type the first and last year yourself. Use the same year for both to see a single year, or leave one empty to keep that end open. Both years are included in the range. Games without a release date are left out while a release year is set.

## Rating

Set a minimum, a maximum, or both in the gallery's filter drawer. The rating is the average across your metadata providers, on a scale of 0 to 100. Games without a rating are left out while a rating range is set.

## File size

Set a minimum, a maximum, or both in the gallery's filter drawer, and pick whether the numbers are in KB, MB or GB. The size is the total of all the game's files. Games without files, such as [physical games](physical-games.md), are left out while a size range is set.

If the gallery groups versions of the same game, the range applies to each version. A game still shows up when only one of its versions fits.

## Examples

### "SNES RPGs I'm playing or haven't started"

```text
Platform: snes
Genre: RPG
Status: Never Played, Playing
```

Filters are inclusion-only, so list the statuses you want and leave out the rest.

### "Arcade games playable in browser"

```text
Platform: arcade
Playable in browser: yes
```

### "Short games I own physically and haven't started"

```text
Physical: yes
Status: Never Played
Main story: up to 8 hours
```

### "Zelda franchise"

```text
Franchise: The Legend of Zelda
```

To match by title substring instead, use `Title: zelda`. You can't OR the two together in one collection (different fields always AND).

## Public / private

Smart collections use the same visibility model as standard collections:

- **Private**: only you see it. Personal-data fields (Status) only make sense here.
- **Public**: everyone on the instance sees it. _Your_ personal-data filters still apply, so a public smart collection filtering on Status will reflect _your_ statuses for every viewer.

## Refresh behaviour

Smart collections refresh when ROMs are added, removed, or edited, and on scan, so you don't need to refresh them manually.

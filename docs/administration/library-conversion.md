---
title: Library Conversion
description: Convert your library to compressed formats with rom-converto
---

# Library Conversion

Disc and cartridge images can be converted between formats with [rom-converto](https://github.com/DevYukine/rom-converto), in two ways:

- **Library conversion** rewrites the files in your library to one format per platform, such as CHD for PlayStation or RVZ for GameCube, to save disk space.
- **Download conversion** leaves the library alone and converts a single download to a format the client asks for, for a handheld or emulator that can't read the stored one.

## Enabling rom-converto

Set `ROM_CONVERTO_ENABLED=true` and restart the container. rom-converto is checked the first time it's needed. If that check fails, a warning is logged and conversion stays off until the next restart.

| Variable                       | Default | Description                                                                      |
| ------------------------------ | ------- | -------------------------------------------------------------------------------- |
| `ROM_CONVERTO_ENABLED`         | `false` | Enable the Convert library task and `?format=` download conversions              |
| `ROM_CONVERTO_TIMEOUT`         | `600`   | Seconds each rom-converto operation may run. Raise it if large games time out.   |
| `ROM_CONVERTO_MAX_CONCURRENCY` | `2`     | Concurrent conversions per web or task worker, and archives a scan reads at once |

Scans then also read title IDs and serials from 3DS, DS, PSP, PS Vita, PlayStation, PS2, PS3, GameCube, Wii, Wii U, Xbox and Xbox 360 games. Turn that off with [`converto.scan_metadata`](#configuration).

## Required files

Encrypted games need the console's key files. Put them in the platform's [firmware folder](firmware-management.md), such as `bios/3ds/aes_keys.txt`. Only these platforms need them:

| Platform    | Files                                          | Needed for                                                                      |
| ----------- | ---------------------------------------------- | ------------------------------------------------------------------------------- |
| 3DS         | `aes_keys.txt`, and `seeddb.bin` (recommended) | Converting encrypted games, and title IDs of encrypted CIAs                     |
| Wii         | `wii.keys` or `common-key.bin`                 | Converting to RVZ, and reading NKit images                                      |
| Wii U       | `wiiu.keys` and `wiiu_disc.keys`               | Title IDs of `.wud` and `.wux` images during scans                              |
| PSP         | `psp.keys`                                     | Converting PSN `.pbp` games to ISO                                              |
| PlayStation | `psp.keys` with `psp_pops_multidisc_table`     | [Downloading a multi-disc game as one PSP EBOOT](#multi-disc-playstation-games) |

rom-converto's [key file docs](https://github.com/DevYukine/rom-converto/blob/main/docs/keys.md#files-by-console) explain what goes in each file and which other names work.

- `seeddb.bin` holds the seeds some newer 3DS games need for decryption.
- The PlayStation `psp.keys` goes in `bios/psx`, not `bios/psp`, and needs only `psp_pops_multidisc_table`.
- Keys are only read from a firmware folder that exists inside the library and has no `.env` file in it or above it.

## Games in archives

Games in `.zip`, `.7z`, `.rar`, `.tar`, `.tar.gz` and `.tgz` archives are supported, with some limits:

- **Scans** read title IDs from them.
- **Downloads** can be converted when the archive holds exactly one image.
- **Convert library** replaces an archive only when it holds nothing but the image, or a `.cue` sheet and its tracks, and hasn't changed since the last scan.

Archives are unpacked to `/tmp`, or to `ROMM_TMP_PATH` when it's set. Switch, Wii U, PS3 and Xbox 360 archives can't be converted, because scans don't record what's inside archives on those platforms. Their title IDs are still read.

## Configuration

Admins set these options on the **Conversion settings** page, which saves them to the `converto` section of [`config.yml`](../reference/configuration-file.md#converto). You can also edit that section by hand:

```yaml
converto:
    download_conversion_enabled: true
    platform_formats:
        psx: chd
        ps2: chd
        ngc: rvz
        wii: rvz
```

| Key                           | Default | Description                                                                                                 |
| ----------------------------- | ------- | ----------------------------------------------------------------------------------------------------------- |
| `download_conversion_enabled` | `false` | Offer converted downloads through `?format=`                                                                |
| `platform_formats`            | `{}`    | Library format per platform slug, used by the Convert library task. A platform left out is never converted. |
| `cache_max_size_gb`           | `20`    | Size cap of the converted download cache, in GB. `0` leaves it unbounded.                                   |
| `cache_ttl_hours`             | `24`    | Hours a converted download stays cached after it was last served (at least `1`)                             |
| `scan_metadata`               | `true`  | Read title IDs with rom-converto during scans                                                               |

- `cache_ttl_hours` and `scan_metadata` can only be set in `config.yml`. The settings page leaves them as they are.
- An invalid value stops RomM from starting, with an `Invalid config.yml: converto...` log line. For `platform_formats`, that line lists the valid options.

## Converting your library

Pick a format for each platform in [`platform_formats`](#configuration), then run the [Convert library task](#the-convert-library-task).

### Library formats

Only lossless formats are offered, so a converted game holds the same data as the original. rom-converto's [recommended formats](https://github.com/DevYukine/rom-converto/blob/main/docs/formats.md#recommended-formats) list the best one for each console and emulator.

| Platform                                | Slug                            | Compressed          | Uncompressed  |
| --------------------------------------- | ------------------------------- | ------------------- | ------------- |
| Nintendo 3DS                            | `3ds`                           | `z3ds`              | `cia`, `cci`  |
| PlayStation Portable                    | `psp`                           | `chd`, `cso`, `zso` | `iso`         |
| PlayStation 2                           | `ps2`                           | `chd`, `cso`, `zso` | `iso`         |
| PlayStation, Saturn, Sega CD, Dreamcast | `psx`, `saturn`, `segacd`, `dc` | `chd`               |               |
| GameCube                                | `ngc`                           | `rvz`               | `iso`         |
| Wii                                     | `wii`                           | `rvz`               | `iso`, `wbfs` |
| Xbox 360                                | `xbox360`                       | `zar`               |               |

### The Convert library task

**Convert library** is a manual [task](scheduled-tasks.md). It converts every game on each platform that has a library format, in place.

**Back up your library before the first run!**

- Only **matched games** are converted. Match unidentified games first, because a converted file no longer matches a DAT hash.
- Games **keep their saves**, states, collections, notes and play history, because their database entry is updated to point at the new file. [Save channels](../using/saves-and-states.md) move with it.
- **Originals are deleted** after a successful conversion. If a conversion fails, or its output name is taken, the original stays.
- A **`.cue` sheet** converts together with its `.bin` tracks, and they're deleted with it. Cue sheets that share tracks or point outside their folder are refused.
- In multi-file games, the **`.m3u` playlists** are rewritten to the new file names.

Because the task deletes files, the UI asks you to type a confirmation before it runs. Only one run can be queued or running at a time, so starting another returns `409 Conflict`.

A full run can take hours on a large library. At the end, the task reports how many files were converted, skipped or failed, and how much space was saved.

## Download conversion

With `download_conversion_enabled` on, a client can download a single-file game in another format. It adds `?format=` to the download URL, listing the formats it can read in order of preference:

```text
GET /api/roms/{id}/content/{file_name}?format=zso,iso
```

The response is one of:

| Response                     | When                                                                                          |
| ---------------------------- | --------------------------------------------------------------------------------------------- |
| `200` with the stored file   | The stored file is already in one of the listed formats                                       |
| `200` with a converted copy  | A cached conversion exists, or a new one finishes within about 15 seconds                     |
| `202` with `Retry-After: 30` | A conversion is running. Repeat the request after the delay.                                  |
| `406 Not Acceptable`         | No listed format can be produced, the request covers more than one file, or conversion is off |

- `HEAD` gives the same answer without starting a conversion.
- A conversion keeps running if the client stops waiting, and its result is cached for the next request.
- Any format rom-converto can make from the stored file is allowed, lossy ones included.
- `download_formats` in a game's API response lists the formats the caller can request. It's empty for multi-file games, when conversion is off, and for callers who can't start a conversion. The web UI shows the same list on the game page (see [Downloads](../using/downloads.md#downloading-in-another-format)).
- Only signed-in users can start a conversion. Visitors in [kiosk mode](authentication.md), and requests to the unauthenticated download endpoint (`DISABLE_DOWNLOAD_ENDPOINT_AUTH`), only get a cached copy or a `406`.
- In a multi-file game, `file_ids` picks the one file to convert, such as a `.cue` sheet with its tracks beside it.

### Multi-disc PlayStation games

A PlayStation game's `.m3u` playlist converts to one PSP EBOOT that holds up to five discs and switches between them:

```text
GET /api/roms/{id}/content/{file_name}?format=pbp&file_ids={playlist file id}
```

- The playlist and its discs have to share the game's folder (see [Multi-disc games and playlists](../getting-started/folder-structure.md#multi-disc-games-and-playlists)). A standalone `.m3u` at the platform level is refused, and so is a playlist that lists a disc outside its folder.
- `bios/psx/psp.keys` has to hold `psp_pops_multidisc_table` (see [Required files](#required-files)). Without it, the request gets a `406`. Once the file is added, the next request converts the game.
- A single disc converts without a key file, from its own `.chd` or `.cue`.

### The conversion cache

Converted downloads are cached at `/tmp/romm/cache/converts` inside the container, or at `$ROMM_TMP_PATH/cache/converts` when [`ROMM_TMP_PATH`](../reference/environment-variables.md) is set. Library conversion doesn't use this cache.

- A copy expires `cache_ttl_hours` after it was last served. The **Scheduled conversion cache cleanup** task removes expired copies every day at 04:00.
- When the cache would grow past `cache_max_size_gb`, the least recently served copies are removed first.
- In the default location, recreating the container clears the cache. Copies are rebuilt on the next request.
- A failed conversion isn't retried on every request. It's retried once its cache entry expires, or after a file in the platform's firmware folder changes, such as a newly added key file.

<!-- prettier-ignore -->
!!! tip "Keep the cache off a small Docker disk"
    A full cache can fill a small Docker disk, such as Unraid's `docker.img`. Point `ROMM_TMP_PATH` at a mounted host folder to avoid that.

## API

| Method        | Path                                         | Description                                                                                                 |
| ------------- | -------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `PUT`         | `/api/config/converto_settings`              | Replace `download_conversion_enabled`, `cache_max_size_gb` and `platform_formats` (needs `platforms.write`) |
| `GET`         | `/api/config`                                | `CONVERTO` holds the current settings, and `CONVERTO_LIBRARY_TARGETS` the library formats per platform      |
| `GET`         | `/api/heartbeat`                             | `CONVERTO` reports whether rom-converto is enabled and available                                            |
| `POST`        | `/api/tasks/run/convert_library`             | Run the Convert library task (needs `tasks.run`)                                                            |
| `GET`, `HEAD` | `/api/roms/{id}/content/{file_name}?format=` | Download in a requested format                                                                              |

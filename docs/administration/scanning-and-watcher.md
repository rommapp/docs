---
title: Scanning & Watcher
description: Scanning your library, scan modes, and the filesystem watcher
---

# Scanning & Watcher

RomM keeps its catalogue in sync with your filesystem through three mechanisms:

1. **Manual scans** you trigger through the web UI
2. **Scheduled scans** (default: nightly) run by the task runner
3. **The filesystem watcher** reacting to files landing in or leaving your library

All three share the same scan engine and the same set of **scan modes**.

## Scan modes

Every scan picks one mode. Modes differ in what they touch, so use the most-targeted mode that accomplishes what you want.

| Mode              | What it does                                                               | When to use                                                                               |
| ----------------- | -------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| **New Platforms** | Only scans platform folders not already in the DB.                         | After mounting a new ROM set (very fast).                                                 |
| **Quick**         | Adds new games and catches file updates, with no metadata refresh.         | Default for scheduled runs and the watcher.                                               |
| **Unmatched**     | Re-runs metadata matching against ROMs currently missing external IDs.     | After adding a new metadata provider, or when some titles didn't match on the first scan. |
| **Update**        | Re-fetches metadata for all already-matched ROMs.                          | When metadata providers have meaningfully changed (e.g. IGDB restructured).               |
| **Hashes**        | Recalculates CRC/MD5/SHA1 hashes.                                          | After upgrading from a version that didn't hash or when you suspect file corruption.      |
| **Complete**      | Full rescan, recalculating hashes and re-fetching metadata for everything. | Rarely, since it takes a long time.                                                       |

No mode overwrites a [locked field](../using/locked-fields.md), so edits you've locked are safe even in a **Complete** scan.

You can further scope a scan to specific platforms and specific metadata providers, which helps when only one provider has changed. For example, after enabling Hasheous, run an Unmatched scan on all platforms with only Hasheous selected.

## Manual scans

A manual scan can be scoped to specific platforms and a chosen subset of metadata providers, and hashing can be skipped (helpful on low-power hosts). A running scan survives browser refreshes, and the log streams over a websocket so multiple users can watch the same scan in progress.

## Scheduled scans

Configured via env vars (full table in [Scheduled Tasks](scheduled-tasks.md)):

| Variable                | Default     | Purpose                                                                                                        |
| ----------------------- | ----------- | -------------------------------------------------------------------------------------------------------------- |
| `SCHEDULED_RESCAN_CRON` | `0 3 * * *` | Cron expression for the scheduled library scan, which runs a **Quick** scan                                    |
| `SCAN_TIMEOUT`          | `14400`     | Hard cap in seconds, after which the scan is killed and the clients watching it are told why                   |
| `SCAN_WORKERS`          | `4`         | How many ROMs a scan processes at once                                                                         |
| `SEVEN_ZIP_TIMEOUT`     | `180`       | Per-archive timeout in seconds for reading an archive during a scan, raise it if scanning huge compressed sets |

Scans run on their own queue and worker, so a long library scan won't hold up the shorter background tasks behind it.

To disable scheduled scans entirely, either unset the cron or set it to something unreachable (`SCHEDULED_RESCAN_CRON=0 0 31 2 *`).

## Filesystem watcher

The watcher tails your library folder and schedules scans in response to file events (files added, moved, or deleted). It's off by default, so enable it with:

```yaml
environment:
    - ENABLE_RESCAN_ON_FILESYSTEM_CHANGE=true
    - RESCAN_ON_FILESYSTEM_CHANGE_DELAY=5 # minutes before acting on an event
```

Behaviour:

- Watches `/romm/library` (and everything under it) recursively
- Debounces bursts of events: the delay (default 5 minutes) lets a large `cp` or `rsync` settle before scanning.
- Batches many events into a single consolidated scan instead of running one scan per file
- Ignores content modifications and metadata-only changes, caring only about files appearing or disappearing (not `chmod`)
- Skips OS noise (`.DS_Store`, `Thumbs.db`, `.tmp`, etc.)
- If a whole new platform folder appears, runs a **Quick** scan of that folder alone

### When **not** to enable the watcher

- **Slow/high-latency filesystems** (SMB mounts, rclone mounts, anything not local disk): the watcher reacts to every event and flaky mounts generate a lot of them, so use scheduled scans instead.
- **Libraries under active write load from other tools** (e.g. IGIR constantly tagging files): the watcher will re-scan on every change, at best noisy and at worst a scan loop.

### Watcher vs scheduled scan

|                              | Watcher                 | Scheduled scan           |
| ---------------------------- | ----------------------- | ------------------------ |
| Latency                      | Seconds                 | Up to your cron interval |
| CPU cost                     | Only when files change  | Constant cadence         |
| Works over SMB/NFS           | Flakily                 | Reliably                 |
| Catches renames              | Yes                     | Yes                      |
| Survives a container restart | Yes, re-arms on startup | Yes                      |

You can run both: the watcher handles day-to-day additions and the scheduled scan acts as a safety net.

## What gets excluded

Scans respect the `exclude:` tree in [`config.yml`](../reference/configuration-file.md):

```yaml
exclude:
    platforms:
        - steam # skip entire platform folder
    roms:
        single_file:
            extensions: [nfo, txt, bak] # single files with these exts
            names: ["*.sample.*"] # Unix glob patterns
        multi_file:
            names: [extras] # folder names to skip
            parts:
                names: [thumb.png] # files inside multi-file dirs
                extensions: [nfo]
```

Whatever you list here is added to the defaults rather than replacing them. The system folders, macOS AppleDouble files (`._*`) and frontend media folders, including ES-DE's `media/` and `downloaded_media/`, stay excluded either way (see [Configuration File](../reference/configuration-file.md) for the full schema).

## Platform folder names

Every platform folder has to resolve to a [known slug](../platforms/supported-platforms.md). The [folder name aliases](../platforms/supported-platforms.md#folder-name-aliases) already cover what Batocera, RetroBat and ES-DE call things, so a library from one of those works mostly untouched. Anything else needs a [`system.platforms`](../reference/configuration-file.md#systemplatforms) mapping.

## Title IDs read from the binary

The following platforms stamp a **native Title ID** into the game binary, which scans can read: PSX, PS2, PS3, PSP, PS Vita, Switch, 3DS, Wii, Wii U, GameCube, Dreamcast, Xbox and Xbox 360. A game in a `.zip` is read in place, through `sce_sys/param.sfo` for a PS Vita dump and through the archive's largest file for the other platforms, while other archive formats are skipped.

That ID identifies games on the platforms RomM doesn't hash, which is how a renamed or moved file holds on to its saves and collections, and marks the location where the game writes its saves, which is needed for device sync.

To skip the whole thing, use [`filesystem.skip_title_id_extraction`](../reference/configuration-file.md#filesystemskip_title_id_extraction).

## Hashes

A compressed ROM (`.zip`, `.7z`, `.tar`, `.gz`, `.bz2`, `.xz` and their tarball forms) is hashed by its largest file, so hash lookups match the dump inside. An archive that's empty, corrupt or takes longer than `SEVEN_ZIP_TIMEOUT` to read is hashed by its raw bytes instead.

## Region and language preference

Also in `config.yml`:

```yaml
scan:
    priority:
        region: [us, wor, ss, eu, jp]
        language: [en, fr]
```

When a metadata provider returns multiple regional variants (Japanese cover, US cover, European cover…), we pick according to this order, and the same goes for localised titles. Whether a ROM's own region tags, such as `(Japan)`, come before this list or after it is set by [`scan.priority.region_mode`](../reference/configuration-file.md#scanpriorityregion_mode), which every provider follows.

## Metadata source priority

Who wins when two providers disagree is covered in [Metadata Providers](../getting-started/metadata-providers.md#priority-and-conflict-resolution), though the short version is `scan.priority.metadata` and `scan.priority.artwork` in `config.yml`.

## Troubleshooting

Scans that hang, miss files, or match weirdly: [Scanning Troubleshooting](../troubleshooting/scanning.md).

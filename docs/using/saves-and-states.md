---
title: Saves & States
description: Manage save files and save-states across in-browser play and synced devices
---

# Saves & States

Save files and save states are two different things that are easy to confuse:

- **Save files**: the in-game save (`.srm`, `.sav`, `.save`, etc.), which the game writes when you use its in-game save feature. Save files work across emulator cores that share the format.
- **Save states**: a full memory snapshot of the emulator at a moment in time. States are emulator-specific, so a SNES9x state won't load in bsnes.

Both are kept per user and per ROM, stored under `/romm/assets/<user>/<rom>/`. They follow you across browsers and devices.

## Uploading

You can upload save files for your own games (handy for importing from real hardware via Retrode/GB Operator or from another emulator). States upload the same way, with an optional screenshot attachment that's generated automatically when the state is created from in-browser play.

## Selecting on launch

If a ROM has multiple saves or states, a picker appears before the emulator loads. It defaults to the most recent save or state but skips states another device wrote, because that device's core may write states this one can't load. Another device's state is only picked when there's nothing else to start from.

## In-emulator behaviour

Saves and states you create in the emulator are written straight back to the server, so there's no "forgot to upload" step. The player also asks you to confirm before navigating away from a running game, so you don't lose unsaved progress.

In-game, the Export and Import save buttons are replaced by a single **Load save or state** picker, which opens with the same Saves and States tabs as the launch screen. A state applies on the fly, while picking a save restarts the game from that save. Either one replaces what's running, so you're asked to confirm first.

A **Sync save** button appears alongside it when [automatic save sync](#automatic-save-sync) is off, to upload the current save on demand.

## Automatic save sync

A save syncs automatically with the server seconds after it's stored in the browser. The player watches the emulator's SRAM while you play and uploads a new version as soon as one appears, so your progress is saved even if the tab is closed or the browser crashes. Leaving the player uploads anything the server doesn't have yet.

This is on by default. Set [`emulatorjs.auto_save_sync`](../reference/configuration-file.md#emulatorjsauto_save_sync) to `false` to go back to uploading only on **save and quit**:

```yaml
emulatorjs:
    auto_save_sync: false
```

Each upload is the entire save file, and some games save constantly. On a small instance you won't notice, but you might with a lot of users and large saves. This is instance-wide, set by the server owner, and only affects in-browser play. Save states already upload as you create them and aren't affected either way.

An upload the server doesn't take (it's down, the connection dropped) is held in your browser with the screenshot taken when the game wrote it, and retried later. The player tells you whether it was kept, so a "kept for later" message means the progress is safe even though the save isn't on the server yet. Held saves belong to the account that made them, so a shared browser won't hand your progress to whoever signs in next.

## Channels and snapshots

Synced saves live in **channels**. A channel is one playthrough of one game, keyed to the game's file (or to the game itself for a [physical game](physical-games.md)), and you can keep several channels for a game, for example one per run. Each sync adds a **snapshot** to the channel: the save plus the emulator states from that moment. The newest one is the channel's current snapshot, and the earlier ones form its history, so you can restore any of them, start a game from one, or fork one into a channel of its own.

When two devices push to the same channel and the second one built on a snapshot that's no longer current, its push is kept as a **branch** beside the new current snapshot rather than overwriting it. A branch can be restored, forked into its own channel or pinned like any other snapshot.

Retention works per channel:

- The newest [`SNAPSHOT_RETENTION`](../reference/environment-variables.md#assets) snapshots are kept, plus the current snapshot and any you've **pinned**.
- An unpinned branch is dropped after [`SNAPSHOT_BRANCH_LIFETIME_DAYS`](../reference/environment-variables.md#assets) days by the scheduled snapshot prune (see [Scheduled Tasks](../administration/scheduled-tasks.md)).
- Deleting a channel keeps its current and pinned snapshots as archival backups, unless the game itself is gone. A channel whose game was removed from the library can be attached to another file of the same platform.

A save or state that a snapshot holds never changes in place. The save and state routes and RetroArch refuse to edit, overwrite or delete it, and only a new snapshot replaces it.

A channel is private to its owner until it's shared, and every user can then read and push to it. A snapshot pushed by another user records them as its author.

### Slots

The in-browser player pushes snapshots into its session's channel. Clients that don't push snapshots upload saves to named **slots** instead, and each slot files its saves under the channel of the same name: `autosave` and `default` map to the `default` channel, which is also where [RetroArch's](../ecosystem/retroarch-cloud-sync.md) `.srm` saves go, and a slot whose name starts with `state_` maps to none. Once that channel has a current snapshot, an upload to the slot becomes its next snapshot and carries the previous snapshot's states forward.

The server also caps each slot's own version history at `MAX_SAVES_PER_SLOT` (`0` disables the cap), and a client that asks for a tighter limit of its own gets the tighter of the two. A version a snapshot holds is never pruned this way, and saves uploaded without a slot, such as one you imported by hand, are never pruned at all.

## Converting saves for another emulator

A save can be downloaded already converted for the emulator that will load it, so a client without [sigil](https://github.com/rommapp/argosy-sigil) (the library RomM uses for this) still gets a file its core reads. A save pushed from melonDS, for example, downloads as a `.dsv` that DeSmuME loads, and a Genesis Plus GX save comes back sized and padded the way PicoDrive expects. Nintendo DS, Game Boy Advance, Mega Drive, 32X, Master System and Game Gear saves convert this way, along with memory-card platforms such as PlayStation, PlayStation 2 and GameCube, where only the game's own saves on a shared card are touched. Xbox 360 saves can be converted for Xenia, and Xbox saves for xemu and X1 BOX, where the game's saves are merged into the emulator's drive image. Saves can also be converted for Gopher64, redream and xbased.

Conversion reads the hashes and [title IDs](../administration/scanning-and-watcher.md#title-ids-read-from-the-binary) a scan stores for each game, so run a **Hashes** [scan](../administration/scanning-and-watcher.md#scan-modes) once on a platform whose games were scanned before those were recorded.

Clients ask for a conversion through the API (see [Device Sync Protocol](../developers/device-sync-protocol.md#converting-saves)).

## Syncing saves between browsers and devices

Every in-browser player ([EmulatorJS](in-browser-play/emulatorjs.md), [EasyRPG](in-browser-play/easyrpg.md), [`js-dos`](in-browser-play/js-dos.md), [Parchment](in-browser-play/parchment.md), [PICO-8](in-browser-play/pico-8.md) and [Ruffle](in-browser-play/ruffle.md)) syncs saves the same way a handheld does. Each browser profile registers as one of your [devices](devices.md), and when a game launches it negotiates its saves with the server: it downloads what's newer on the server, uploads what's newer locally, and drops a save that was deleted on the server.

When both sides changed the same slot, the browser plays the server's copy and uploads its own as a separate archived save, named after the game and the time it was captured, so neither version is lost. A browser only pairs saves written by its own player and leaves a save from another emulator in the same slot alone.

Saves and states also sync with companion apps on other devices (Grout on muOS, Argosy on Android, DeckRommSync on a Deck, etc.), and with [RetroArch](../ecosystem/retroarch-cloud-sync.md) through its built-in Cloud Sync. These pages cover it in depth:

- [Devices](devices.md): registering, renaming and removing them
- [RetroArch Cloud Sync](../ecosystem/retroarch-cloud-sync.md): setup and what syncs
- [Device Sync Protocol](../developers/device-sync-protocol.md): wire-level reference
- [Push-Pull Sync](../developers/ssh-sync.md): server owner config for SSH devices, and for PS3 and PS4 consoles
- [Argosy Launcher](../ecosystem/first-party-apps.md#argosy-launcher)/[Grout](../ecosystem/first-party-apps.md#grout): per-app setup

Once a device is paired and sync is running, saves made on it appear server-side on its next sync. When the same slot is saved on two devices between syncs, RomM reports the conflict to the app, which decides what to keep, and most apps keep both as separate save entries.

## Favorites, labels and names

You can mark your own saves and states as favorites and tag them with free-text labels, for example to name a run or flag the save before a boss. A save or state takes up to 20 labels of up to 255 characters each, and labels that differ only in case count as one. You can also favorite, label or delete several at once.

A save or state can be renamed, and its screenshot follows it. The new name has to be free among that game's saves (or states), ignoring case, and keep a name before the extension. A device or RetroArch that syncs by file name sees a renamed file as a different file.

Saves and states written in the browser are named after the game and the local time they were captured, so the timestamp in the name matches your clock.

A new version of a save uploaded by a device or RetroArch is tagged with the server's time instead, which follows the container's time zone: UTC unless you set `TZ` (for example `TZ=America/New_York`) in RomM's environment.

When you share a save or state with other users, they see its author but not its favorite flag or labels, which stay yours.

## Downloading all your save data

You can download every save, state, screenshot and memory card you own as one zip, for a backup or to move to another server. Files are grouped by platform and game. Saves and states of games that were removed from the library are in a `removed_games` folder, and `manifest.json` lists each file with its game's hashes.

Over the API, it's `GET /api/export/save-data` with the `assets.read` scope.

## Format/core compatibility

### Saves

Save files are usually format-interchangeable across cores for the same platform but not always.

| Platform           | Format                 | Usually-compatible                                |
| ------------------ | ---------------------- | ------------------------------------------------- |
| NES                | `.sav`                 | Yes, across FCEUmm/Nestopia                       |
| SNES               | `.srm`                 | Yes, across SNES9x/bsnes                          |
| Genesis/Mega Drive | `.srm`                 | Yes                                               |
| Game Boy/GBC/GBA   | `.sav`                 | Yes, across Gambatte/mGBA                         |
| N64                | `.srm`, `.eep`, `.fla` | Yes but per-type: the right file must be uploaded |
| PSX                | `.srm` (memory card)   | Yes, across Mednafen/PCSX cores                   |
| Saturn/Dreamcast   | Varies                 | Check core docs                                   |

If you're moving saves between the bundled EmulatorJS and a stand-alone emulator (RetroArch, Dolphin, PPSSPP), it usually works for mainline cores.

### States

Save states are always core-specific (a SNES9x state will not load in bsnes), so switching cores leaves your existing states unusable.

States made through [emulator streaming](emulator-streaming.md) record the RetroArch core that wrote them. When you resume from a state another core wrote, such as after a per-platform core override, the container starts the game fresh instead of loading a state its core can't read. States from before cores were recorded count as the platform's default core.

If you use states heavily, stick to one core per platform, or use save files (which are interchangeable) as your primary persistence.

## RetroAchievements and states

If you use [RetroAchievements](retroachievements.md) in hardcore mode, loading a save state disables achievement tracking for that session. This isn't enforced locally but the RA server will stop crediting achievements. Use save files (the in-game save) instead of states if you care.

## Troubleshooting

- **Save uploaded but the game doesn't see it**: wrong format for the core. Check the compatibility table above, then re-upload or switch cores.
- **State loads a corrupted frame**: state was saved by a different build of the core. If the emulator bundle updated, old states may not load cleanly. Re-create or start a fresh save.
- **Save disappears after play**: the emulator didn't write a save at all. Use the in-game save feature rather than relying on the emulator flushing on its own, and check that [automatic save sync](#automatic-save-sync) is on.
- **Can't upload, "file too large"**: reverse proxy limit. Raise `client_max_body_size`/`proxy-body-size` (see [Reverse Proxy](../install/reverse-proxy.md)).

More in [Troubleshooting](../troubleshooting/index.md).

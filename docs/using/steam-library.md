---
title: Steam Library
description: Import the games you own on Steam and sync your achievements
---

# Steam Library

Link your Steam account to import the games you own and the achievements you've unlocked. Games already in the library are linked to your account, and the rest are added without a file.

This is separate from the [Steam metadata source](../getting-started/metadata-providers.md#steam), which describes games on PC platforms for everyone and needs no key.

## Server setup

The server owner sets a Steam Web API key, which you can create at [steamcommunity.com/dev/apikey](https://steamcommunity.com/dev/apikey), and the public address Steam returns to after sign-in:

```yaml
environment:
    - STEAM_API_KEY=<your key>
    - ROMM_BASE_URL=https://romm.mysite.com
    - ENABLE_SCHEDULED_STEAM_LIBRARY_SYNC=true # optional, syncs every linked account nightly
```

One key covers every user, and the Steam options stay hidden until it's set. `SCHEDULED_STEAM_LIBRARY_SYNC_CRON` changes when the scheduled sync runs (see [Scheduled Tasks](../administration/scheduled-tasks.md)).

Turn on `STEAM_API_ENABLED` or another metadata source too, so imported games get covers and descriptions.

## Linking your account

Sign in through Steam from your profile. Steam only confirms which account you own, so your Steam password is never shared with RomM. The first sync starts right away, and you can start another at any time.

**Game details** must be set to **Public** in your Steam privacy settings, or the sync fails with a message that says so.

## What a sync does

- A game that already has an entry with the same Steam ID on the `win`, `linux` or `mac` platform is linked to that entry.
- Every other game is added to the `win` platform as a metadata-only entry, and the platform is created if it doesn't exist. Metadata-only entries can't be downloaded or played, and they're never flagged as missing.
- If you later add the game's files and they match the same Steam ID, the next sync removes the metadata-only entry.
- A game your account no longer owns stops counting as owned, but its entry stays in the library.

<!-- prettier-ignore -->
!!! warning "Imported games are shared"
    Metadata-only entries join the shared library, so other users see them too. Only the record of who owns a game is kept per user.

## Achievements

After each library sync, your unlocked achievements are read for the games you've played. Up to 100 games are read per sync, so a large library takes a few syncs to fill in. A game with every achievement unlocked gets the **Completed 100%** status.

## Finding your games

Two filters work in the gallery and in [smart collections](smart-collections.md):

- `owned_on_steam` matches the games your linked account owns.
- `metadata_only` matches entries with no file, whoever imported them.

## Unlinking

Unlinking forgets which games your account owns and the achievements that were synced. The games it added stay in the library.

## API

| Method   | Path                            | Scope      | Description                                                |
| -------- | ------------------------------- | ---------- | ---------------------------------------------------------- |
| `GET`    | `/api/users/{id}/steam/login`   | `me.write` | Get the address to send the browser to for signing in      |
| `POST`   | `/api/users/{id}/steam/sync`    | `me.write` | Queue a sync. Returns `503` when no task worker is running |
| `GET`    | `/api/users/{id}/steam/library` | `me.read`  | List the Steam app IDs the account owned at its last sync  |
| `DELETE` | `/api/users/{id}/steam`         | `me.write` | Unlink the account                                         |

## Related

- [Physical Games](physical-games.md): the other kind of entry with no file
- [RetroAchievements](retroachievements.md): achievements for retro games

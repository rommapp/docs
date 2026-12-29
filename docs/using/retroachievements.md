---
title: RetroAchievements
description: Link your account to surface progression and browse unlocks
---

# RetroAchievements

[RetroAchievements](https://retroachievements.org/) adds achievements to retro games. The community has authored achievement sets for thousands of classic titles, from NES through PSX and later. Once a user links their RetroAchievements account, RomM shows their progression on each game (achievements unlocked, percentage complete, hardcore flag).

<!-- prettier-ignore -->
!!! warning "Achievements can't be earned in the EmulatorJS player"
    The bundled in-browser player doesn't unlock achievements. RomM displays your existing progression synced from RetroAchievements, but new unlocks have to come from a RetroAchievements-capable standalone emulator or a [streamed game](#earning-achievements-in-streamed-games).

## Linking your account

Enter your RetroAchievements username into your profile and hit Apply → Sync. Subsequent syncs run automatically through the nightly RetroAchievements Sync scheduled task (see [Scheduled Tasks](../administration/scheduled-tasks.md)), but on-demand syncs are also available.

A play session on a game matched to RetroAchievements also queues a sync for that player, whether it comes from the in-browser player, [Emulator Streaming](emulator-streaming.md) or a [device](devices.md), so achievements earned in that session show up without waiting for the nightly run.

## Earning achievements in streamed games

Games played through [Emulator Streaming](emulator-streaming.md) can unlock achievements once you sign in to RetroAchievements with your username and password from your profile. The password is used once and isn't stored. An encrypted login token is kept instead, and it's sent to the streaming container when you launch a game.

The token lapses after a year without use, and linking again renews it. Changing or clearing your RetroAchievements username removes it.

Over the API, `POST /api/users/{id}/ra/login` links the login and `DELETE` on the same path removes it. Both need `me.write` and only work on your own account. Linking is limited to 5 attempts a minute.

## Hardcore mode

RetroAchievements distinguishes two play modes:

- **Softcore**: save states allowed
- **Hardcore**: more points per achievement but no saves allowed

Hardcore isn't enforced server-side. You toggle it per game in RetroAchievements-capable cores. Loading a save state during a hardcore run silently drops hardcore crediting on the RA server side, so you'll still see the achievement but marked as softcore.

If you care about hardcore, use the in-game save feature instead of save states (see [Saves & States → RetroAchievements and states](saves-and-states.md#retroachievements-and-states)).

## Hash-based matching

Whether a ROM has RA support depends on the hash matching RA's database. Hash calculation runs as part of scans, so if you've disabled hashing (`filesystem.skip_hash_calculation: true`), you lose RA matching.

A zip that holds more than one file, or that uses a compression method RAHasher can't inflate, is hashed by its largest file instead of the whole archive.

RetroAchievements identifies an arcade game by its set's file name, and keeps NAOMI, Atomiswave and Gaelco games in its Arcade list. Games on `arcade`, `mame`, `mame-advmame`, `fbneo`, `fba`, `naomi`, `naomi2`, `naomigd`, `atomiswave` and `gaelco` are hashed that way, by the set's archive when a folder also holds a CHD, and the other arcade boards get no RetroAchievements lookup.

## Troubleshooting

- **Games don't show achievements**: the ROM hash doesn't match RA's canonical hash. Try a No-Intro dump.
- **Achievements show 0/N but you've unlocked some**: initial sync hasn't run yet. Trigger an on-demand sync, or wait for the nightly.
- **Hardcore run didn't credit**: you probably loaded a save state mid-run. Start over and avoid states.

More in [Troubleshooting](../troubleshooting/index.md).

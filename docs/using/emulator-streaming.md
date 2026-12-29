---
title: Emulator Streaming
description: Launch games into a native emulator running in a container
---

# Emulator Streaming

Emulator streaming runs your game in a real emulator on the server and streams the video, audio and input to your browser. Where [in-browser play](in-browser-play/emulatorjs.md) compiles emulators to WebAssembly and runs them on your machine, this runs actual PCSX2, Dolphin, RPCS3 and RetroArch binaries on the host. Your browser is just a screen.

It all runs in one [docker-webstation](https://github.com/linuxserver/docker-webstation) container: a [Selkies](https://github.com/selkies-project/selkies) WebRTC desktop with the emulators installed, plus the [romm-broker](https://github.com/romm-streaming/romm-broker) sidecar RomM sends commands to. A single container handles every platform you point at it. Until you configure one, none of this shows up in the UI.

If a platform can do both, you get separate actions for browser play and streaming, so turning on streaming doesn't take browser play away.

<!-- prettier-ignore -->
!!! info "Coming from the per-emulator broker mods?"
    A container without `protocol: webstation` still works, but will stop being supported in a future release. See [Migrating to webstation](emulator-streaming-migration.md) for the config rewrite.

## How a session works

There's one display per container, so a container runs one session at a time no matter which platform it's playing. Sessions are stored in [Valkey](../install/redis-or-valkey.md) and claimed atomically, which keeps multiple API workers from stepping on each other. Whoever claims a session owns it, and only they or an admin can control or release it.

List the same platform on several containers and you get a **pool**. RomM walks them in config order and grabs the first free one, so two people can play SNES at once if you've got two containers. If they're all busy, RomM checks for sessions whose heartbeat has gone quiet (someone closed a tab, a browser crashed) and clears those out before telling you the platform is in use.

Containers only pool together if they agree on `emulator`, `memory_card_sync` and `protocol`, and for RetroArch on `core` and `experimental_cores` too. Those decide where saves end up and which controls the player offers, and it would be a bad surprise to land on a pool member and find your saves missing. Containers that differ are treated as separate setups.

## Supported platforms

The broker ships standalone emulators for the platforms below, and RetroArch for everything else.

| Platform slug       | Emulator    | Save states                 | Memory card | Disc swap |
| ------------------- | ----------- | --------------------------- | ----------- | --------- |
| `ps2`               | PCSX2       | Slots 1-9, autosave slot 10 | Yes         | Manual    |
| `ngc`               | Dolphin     | Slots 1-7, autosave slot 8  | Yes         | -         |
| `wii`               | Dolphin     | Slots 1-7, autosave slot 8  | -           | -         |
| `psx`               | DuckStation | One resume state            | -           | -         |
| `ps3`               | RPCS3       | One resume state            | -           | -         |
| `xbox`              | xemu        | -                           | -           | -         |
| `xbox360`           | Xenia       | -                           | -           | -         |
| `wiiu`              | Cemu        | -                           | -           | -         |
| `switch`            | Eden        | -                           | -           | -         |
| `3ds`               | Azahar      | -                           | -           | -         |
| `ps4`               | shadPS4     | -                           | -           | -         |
| `psp`               | PPSSPP      | One resume state            | -           | -         |
| `dc`                | Flycast     | -                           | -           | Yes       |
| _(anything else)_   | RetroArch   | One resume state            | -           | Varies    |
| _(adventure games)_ | ScummVM     | One resume state            | -           | -         |

RetroArch covers dozens of platforms from the one container. Out of the box the broker boots its best-tested core for each platform, and RomM labels the action with that core (`RA Snes9x`, `RA mGBA`).

ROMs are launched as plain files, so archives won't work and you need to extract them first.

Firmware uploaded to a game's platform is sent along at launch, so you don't have to install it again inside the container (see [Firmware Management](../administration/firmware-management.md)). Older brokers that don't support this ignore the firmware.

### Picking a RetroArch core

To run a platform on a different libretro core, name it in `config.yml`, either after the emulator or as `core` in a platform block:

```yaml
platforms:
    gba: retroarch:gpsp # shorthand: emulator:core
    n64: # or a block
        emulator: retroarch
        core: parallel_n64
```

What happens at launch depends on how well the broker knows that core on that platform (the tiers are listed in the broker's [RetroArch core guide](https://romm-streaming.github.io/romm-broker/docs/emulators/retroarch-cores#choosing-a-core)):

- **Vetted cores** launch like the default.
- **Untested cores** launch, and the player sees a warning that nobody has tested this core on this platform yet.
- **Known broken cores** are refused unless you set `experimental_cores: true` on the platform block or the container (or `RETROARCH_EXPERIMENTAL_CORES=true` on the broker). Opted in, they launch with a warning too.
- **A core the broker doesn't offer on that platform** fails the launch with the broker's message.

`core` only works on `protocol: webstation` containers, and needs a broker recent enough to take it. An older broker ignores the core and boots its default, so RomM ends that session without keeping any saves from it and tells the player to upgrade the container or remove `core`.

Save states are core-specific, so RomM records which core wrote each one. The resume picker only lists states the running core can load, and only those get restored onto the container. Switch back to the old core and its states show up again. The broker does carry in-game saves over when you switch cores (see [Saves and states when switching cores](https://romm-streaming.github.io/romm-broker/docs/emulators/retroarch-cores#saves-and-states-when-switching-cores)).

## Saves and save states

Three separate things move between the container and your library. Which ones apply depends on the platform.

### Save states

These are the emulator's own snapshots, and the table above says which of three shapes each platform gets:

- **Numbered slots with an autosave.** The autosave slot belongs to save-and-exit and is overwritten every time you exit, so don't keep anything there.
- **A single resume state.** These emulators only write a state as they shut down, so there's no grid to pick from, just the one state that saving and resuming both use.
- **No states at all.** You rely on the game's own save data instead.

Whenever a state is written, RomM copies it off the container, along with a thumbnail grabbed from the video. The state from save-and-exit is collected when the session closes. Claim a container later and RomM pushes your stored states back onto it, which is why they follow you between containers and survive a container being rebuilt. On RetroArch only the states the running core can load go back ([Picking a RetroArch core](#picking-a-retroarch-core)).

RomM keeps the most recent `STREAMING_STATE_HISTORY_LIMIT` states per game, per emulator, per user (default `50`, or `0` to keep everything) and prunes the rest.

These are kept apart from the [saves and states](saves-and-states.md) that in-browser play produces, because the formats aren't interchangeable.

### In-game saves

This is the save data the game itself writes: NAND, battery saves, the emulated user profile. When a session ends, RomM zips the lot off the container and stores it as a single save, so it all stays together. On platforms with no save states, this is the only thing keeping your progress.

These saves are filed in your [save channels](saves-and-states.md#channels-and-snapshots). A session starts from the channel with your newest current snapshot, or from the channel and snapshot you pick at launch, and adds the next snapshot when it ends. If another device added a snapshot to the channel while you played, yours is kept as a branch. Containers with `memory_card_sync` on don't use channels.

Resuming a save state also restores the in-game saves that were stored at the same exit, so an older state isn't loaded under a newer save.

Picking an older save only works when the broker clears the container's own saves before restoring. The save picker is offered by default for emulators whose brokers are known to do that, and [`clears_stale_saves`](../reference/configuration-file.md#streamingcontainers) overrides the default.

### Memory cards

On PS2 and GameCube you can set `memory_card_sync: true` and have RomM manage the whole card instead of individual save files. The card lives in your library: RomM loads it in when a session starts, copies it back when you exit, and leaves the container's slot empty in between. This replaces the in-game save handling above for that container.

Cards are their own little library. Keep as many as you like, name and rename them, snapshot the current state as a version and roll back to it later, share one with another user, or download it. Whichever card you used last loads by default.

Set the flag on a platform with no memory card (Wii, xemu) and RomM logs a warning and ignores it, syncing individual save files instead. Obeying it would mean shuffling an empty card back and forth while the saves those platforms actually use stopped syncing.

PCSX2 needs Slot 1 set to a **Folder** card, not a **File** card. Given a File card, the broker refuses to hand it over and the session won't start at all. Change the card type before you turn the flag on (see the [PCSX2 memory card setup](https://github.com/LoneAngelFayt/pcsx2-romm-integration#memory-card-setup)). Dolphin pins its own folder card, and GameCube works out of the box.

Every session starts from your library's copy, so the first time RomM meets a container that already has a card sitting on it, it stops and asks:

- **Import it**, and the container's card goes into your library, either as a new version of your current card or as your first one.
- **Start fresh**, and the container's card is wiped. You get a confirmation first, since there's no undo.

RomM remembers your answer per container and won't ask again.

<!-- prettier-ignore -->
!!! warning "Playing on the container directly"
    Syncing only happens at the start and end of a RomM session. Play on the container directly, outside RomM, and those saves and cards never reach your library. Worse, the next RomM session will write your library's copy over them. Go through RomM if you want to keep the progress.

## Multi-disc games

Multi-disc games boot their full playlist by default, or start on a disc you pick, which the `disc_file_id` of `POST /api/streaming/sessions` sets for API clients. A disc is a cue, GDI, CCD or MDS sheet when the game has one, not its raw tracks, and a `disc_file_id` that isn't one of the game's playlist discs returns `400`. On `dc`, `saturn`, `segacd`, `turbografx-cd` and `dos` you can change discs without restarting the emulator, choosing from that game's own discs.

RomM records which disc was mounted when you saved a state and remounts the same one when you load it, so a save on disc 3 comes back on disc 3.

PS2 has no swap control, but you can change discs from inside PCSX2 itself.

## Joining a session

You can open a session up to a second player. Anyone can see which sessions are joinable and ask to join. Joining hooks into the running session rather than claiming a container of its own, so it doesn't eat a second one.

## Switching games

The host can switch to another game without ending the session, so guests stay connected. The next game comes from a collection the host picks, which can be one of their own or a public one. The running game is saved first, and the next one starts from its last in-game save.

This needs a `protocol: webstation` container with romm-broker v0.17.0 or newer. A game can't be picked when:

- the game is already running
- the container doesn't serve the game's platform
- a player in the session isn't allowed to see the game
- the game's emulator doesn't support switching

API clients list the games with `GET /api/streaming/sessions/{platform}/swap-candidates?collection_id=` and switch with `POST /api/streaming/sessions/{platform}/swap-game`. Follow the [`streaming:swap-phase`](../developers/websockets.md#emulator-streaming) event rather than waiting for the response, because a slow launch can outlast a proxy's timeout.

## Losing access

If a player loses the streaming permission, or loses access to the game, their session is saved and then ended.

## Administration

Admins get two extra things:

**Desktop sessions** give you the container's desktop with no game running. This is how you set an emulator up from the inside: BIOS paths, controllers, whatever per-emulator settings it needs. A desktop takes the same lock a game does, so it blocks players out and a running game blocks you out.

**The container fleet** shows every container you've configured, what it's running and who claimed it, and lets you force-release any session. Rows are per container, not per platform, since a container serving five platforms still only holds one session. Anything RomM can't claim (a `host` missing its scheme, a broker it can't reach) shows as unconfigured rather than idle, so a typo is visible instead of silent.

Force-release is also your way out when a platform is stuck as in-use because someone closed their browser without releasing it.

## Setup

### Run the webstation container

Start [docker-webstation](https://github.com/linuxserver/docker-webstation) with [romm-broker](https://github.com/romm-streaming/romm-broker), mounting your ROM library read-only. Two things on it matter to RomM:

- The **Selkies web UI**, which is what your browser loads the stream from.
- The **broker API**, which is where RomM sends launch, save, state and disc commands. It's served under the container's `SUBFOLDER` on the same origin.

There's a working compose file at [`docker-compose.streaming.yml`](https://github.com/rommapp/romm/blob/master/docker-compose.streaming.yml) upstream. Note the image is amd64 only.

### Set up `config.yml`

Add a `streaming` block with one entry per container (full schema in [Configuration File → `streaming`](../reference/configuration-file.md#streaming)). Whatever you set at the container level applies to every platform it serves, and a platform block only needs to name the things that differ.

```yaml
streaming:
    enabled: true
    containers:
        - protocol: webstation
          host: https://stream.example.com
          subfolder: /streaming
          label: Emulation station
          platforms:
              snes: retroarch # just the emulator name...
              gba: retroarch:gpsp # ...with a RetroArch core...
              ps2: # ...or a block overriding container keys
                  emulator: pcsx2
                  memory_card_sync: true
```

Four of those keys have consequences worth knowing before you pick their values:

- `host` is what the browser connects to, and it has to be **HTTPS**: Selkies WebRTC won't run without a secure context. Put the container's plain HTTP port behind a [reverse proxy with TLS](../install/reverse-proxy.md). A path like `/streaming` works if you've proxied the container onto RomM's own origin, but then you must set `broker_host` yourself, because a bare path gives RomM no address to call.
- `broker_host` is only ever called server to server, so plain HTTP is fine. Pooled containers are identified by it, so two serving the same platform need different ones.
- `library_path` is where the container sees your library. Don't change it casually, since your state and save history is keyed to it.
- The per-platform `emulator` names what that platform's states and memory cards are filed under, so renaming it later orphans everything stored under the old name. A container-level `emulator` is ignored whenever `platforms` is used.

### Set the shared secret

`STREAMING_BROKER_SECRET` is what authenticates RomM to the broker, and it has to match the container's `BROKER_SECRET`. One value covers every container that shares it.

If one broker needs its own secret, put `broker_secret` on that entry in `config.yml`. A container's own `broker_secret` wins over `STREAMING_BROKER_SECRET`, which only covers the containers that set none, so you can mix the two.

### Tune the timeouts

Three env vars bound how long streaming waits, listed with their defaults in [Environment Variables → Emulator Streaming](../reference/environment-variables.md#emulator-streaming).

`STREAMING_LAUNCH_TIMEOUT` covers the whole launch, including any unpacking before the emulator starts. `STREAMING_SAVE_TIMEOUT` covers save-and-exit, and needs raising if a broker's own `SAVE_WAIT` is higher. `STREAMING_STATE_HISTORY_LIMIT` caps how many states are kept per ROM, emulator and user.

## Troubleshooting

Setup, GPU, reverse proxy and session issues are covered in [Emulator Streaming Troubleshooting](../troubleshooting/emulator-streaming.md).

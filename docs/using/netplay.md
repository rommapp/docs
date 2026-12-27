---
title: Netplay
description: Play games with friends in real time
---

# Netplay

Netplay lets you play [in-browser](in-browser-play/emulatorjs.md) games online with other users on your instance, whether you share one console or connect two Game Boys with a link cable. It's currently a **beta feature**, so some games may run slowly or drift apart.

## Prerequisites

- Netplay enabled in `config.yml` by the server owner (see [Configuration File → `emulatorjs.netplay`](../reference/configuration-file.md#emulatorjsnetplay)).
- The full image, because the netplay emulators aren't part of the slim one (see [Image Variants](../install/image-variants.md)).
- An account for every player, with access to the game. Everyone loads the game from the server, so a room password doesn't replace an account.
- A reverse proxy that forwards WebSocket upgrades, since netplay has no long-polling fallback (see [Reverse Proxy](../install/reverse-proxy.md)).

## Supported platforms

| Platform                 | Players          | Emulator         |
| ------------------------ | ---------------- | ---------------- |
| NES/Famicom              | 4                | FCEUmm           |
| SNES/Super Famicom       | 2                | Snes9x           |
| Sega Genesis/Mega Drive  | 2                | Genesis Plus GX  |
| Sega Master System       | 2                | Genesis Plus GX  |
| TurboGrafx-16/PC Engine  | 4                | Mednafen PCE     |
| Nintendo 64              | 4                | Mupen64Plus-Next |
| Game Boy, Game Boy Color | 2, by link cable | Gambatte         |

These are the most players a room can hold. How many can take part also depends on the game. SNES and Sega multitaps aren't supported, and some Nintendo 64 games don't run on this emulator.

Games can be unpacked or in a `.zip`. Netplay can't open `.7z` and `.rar` archives.

## Hosting and joining

The host opens a room for a game, with an optional password, and becomes Player 1. Players who open the same game on the same instance can find the room and join it. The host starts the match once everyone is ready.

Opening or joining a room needs the `roms.read` scope, permission to play in the browser, and access to the game. A game that's hidden from you, or above your [age limit](../administration/parental-controls.md), can't be hosted or joined, even with the room's password. All players need the same version of the game, except over a link cable.

Anyone in the room can pause and resume the match for everyone. A player who loses their connection has 30 seconds to come back to their seat. If someone leaves, the others can wait for a new player to take the seat or play on without them. A link cable match can't continue without both players.

<!-- prettier-ignore -->
!!! warning "Only play with people you trust"
    The browsers in a room exchange emulator data directly, so a player with a modified client could crash your tab or, over a link cable, alter your save.

## Link cable

Game Boy and Game Boy Color rooms connect two consoles, so you can trade and battle. Each player brings their own game and save. The two games can differ, such as Pokémon Red and Pokémon Blue, but both players need access to both.

## Saves

- **Shared console**: the match starts from the save the host picked, and progress is stored to the host's account. The other players' saves aren't touched. If the host leaves, the others can play on, but their progress isn't stored.
- **Link cable**: each player starts from their own save and keeps their own progress. It's stored only once both browsers agree on the result, so a trade isn't saved for one player alone. If you're warned that the other player didn't confirm your progress, compare both saves before trading again.

The Game Boy's real-time clock isn't saved after a link session. Netplay starts from a save, never from a [save state](saves-and-states.md).

## Controls and delay

Every player's browser runs the game, and only button presses travel between them. Your own buttons respond as fast as when you play alone, whatever the connection. Other players' presses arrive a little later, so on a slow connection their characters can appear to jump as the game corrects itself.

Netplay uses the controls you set for the game in the regular player, on keyboard, gamepad or touch.

## ICE servers (the NAT stuff)

Browsers connect to each other directly over WebRTC when they can, which gives the lowest delay. ICE servers help them find each other across home routers:

- **STUN**: tells each browser its public address. It's enough for most home connections.
- **TURN**: relays traffic for connections STUN can't get through, such as symmetric NAT.

Neither is required. Without a direct path, button presses go through your RomM server, which works but adds the round trip to the server. A TURN server is worth adding only when it's closer to the players than RomM is.

## Troubleshooting

See [Netplay Troubleshooting](../troubleshooting/netplay.md).

---
title: Netplay Troubleshooting
description: Fix netplay rooms, connections and desyncs
---

# Netplay Troubleshooting

Every player's browser runs the game and sends its button presses to the others (see [Netplay](../using/netplay.md) for how it works).

## Netplay isn't offered for a game

- **It's turned off.** Set `emulatorjs.netplay.enabled: true` in `config.yml` (see [Configuration File → `emulatorjs.netplay`](../reference/configuration-file.md#emulatorjsnetplay)).
- **The platform isn't supported.** Check the list of [supported platforms](../using/netplay.md#supported-platforms).
- **You're on the slim image.** It doesn't include the netplay emulators, so switch to the full image (see [Image Variants](../install/image-variants.md)).

## Can't see the room

- **The other player opened a different game.** Rooms are listed under the game they were opened for, except link cable rooms, which show for every game that can connect to them.
- **They can't see the game.** Rooms are only listed to players with `roms.read`, permission to play in the browser and access to the ROM. A game that's hidden from them or above their [age limit](../administration/parental-controls.md) shows no rooms. In a link cable room, this applies to both games.
- **The room is full.** Full rooms aren't listed.
- **The WebSocket connection is broken.** Your proxy may not be forwarding it (see ["The server didn't answer"](#the-server-didnt-answer)).

## "You can't join this room"

The server's reply is `Not authorized to join this room`, or `Not authorized to open a room for this game` for a host. The account can't see the game, lacks the `roms.read` scope or lacks an `emulation` permission (`read` to join, `read` and `write` to host). Check the user's permission group, [hidden entities](../administration/users-and-roles.md#hidden-entities) and age limit.

A room password doesn't get around this, because every player loads the game from the server.

## "The server didn't answer"

Netplay connects over WebSockets only, so the WebSocket upgrade must reach RomM. Check that your proxy forwards it (see [Authentication Troubleshooting → WebSockets](authentication.md#400-bad-request-on-the-websocket-endpoint)).

## "This room uses a different build of the emulator"

Players only stay in step on identical emulators. Reload the page in both browsers to pick up the version the server has, which matters most after an update.

## "Has a different version of this game than you"

The players loaded different files, such as two revisions or a patched and an unpatched copy. Pick the same file on both sides.

## "Online play can't open this kind of archive"

Netplay reads unpacked games and `.zip` archives. Extract `.7z` and `.rar` files, or repack them as `.zip`, then rescan.

## Other players' characters jump around

Your browser guesses what the others are pressing and corrects itself when their presses arrive, so a slow connection shows as small jumps. The room shows the ping to each player and whether you're connected directly or through the server.

- **You're connected through the server.** Add a STUN server so the browsers can find a direct path (see [ICE servers](../using/netplay.md#ice-servers-the-nat-stuff)).
- **Someone is on weak Wi-Fi.** Lost packets cause more corrections than a steady delay does, so try a wired connection.

## The game runs slowly

Corrections replay several frames at once, which takes more processing power than playing alone, and the match runs at the pace of its slowest player. Nintendo 64 is the most demanding platform, so try it on a more powerful computer.

## The games drift apart

The browsers regularly compare their games and bring them back in step when they differ. If that keeps failing, the match ends with a message, so reload both pages and open a new room. If the same game does it again, [report it](https://github.com/rommapp/romm/issues) with the game's name and platform.

## Someone lost their connection

The match waits, and they have 30 seconds to come back to their seat. After that the seat is free, and the others can wait for someone to take it or play on without them. A link cable match can't continue without both players, so open a new room.

If the host leaves for good, the others can play on, but progress isn't stored from then on (see [Saves](../using/netplay.md#saves)).

## Still stuck?

- Browser devtools Console: client-side log
- `chrome://webrtc-internals`: live connection stats on Chrome
- [Discord](https://discord.gg/romm) `#romm-support` with both sides' error text

## See also

- [Using → Netplay](../using/netplay.md): how netplay works and what it supports

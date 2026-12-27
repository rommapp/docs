---
title: HTML5
description: Play HTML5 games in the browser
---

# HTML5

HTML5 games are web pages, so your browser runs them directly, without an emulator. They're played from the `browser` platform.

<!-- prettier-ignore -->
!!! important "Games must be extracted"
    Extract each game into its own folder. A `.zip`, `.7z` or other archive can't be played in the browser.

## Enabling it

Set `ENABLE_HTML5=true` to turn HTML5 play on for everyone. Without it, the games stay in your library and can still be downloaded, but they can't be played in the browser.

A game runs with the account of whoever is playing it, so it can do anything in RomM that they can.

<!-- prettier-ignore -->
!!! warning "Only add games you trust"

## Supported layouts

```text
roms/browser/
├─ 2048/
│  ├─ index.html
│  ├─ js/
│  └─ style/
├─ Snake.html
├─ Flash Game/
│  ├─ index.html
│  └─ game.swf      ← played in Ruffle
└─ another game.zip   ← not playable in the browser
```

A game can be a single `.html` or `.htm` file, or a folder with one at its top. A folder starts from `index.html`, then `index.htm`, and if it has neither, from the first page in alphabetical order. If the only pages are in a subfolder, the game doesn't offer browser play.

A page with a `.swf` file beside it counts as a Flash game and opens in [Ruffle](ruffle.md) instead. Every ROM in the API has an `is_html5_game` field, which is `false` for these Flash games.

## Saves

Whatever a game keeps in `localStorage` syncs with the server as one save through [device sync](../saves-and-states.md), so your progress is there when you launch the game in another browser. Games that save to IndexedDB or cookies keep their progress in that browser only, where every RomM account using it shares that progress. There are no save states.

Play one HTML5 game at a time in each browser. Two games open in different tabs share the same storage, so one game's data can end up in the other's save.

## Compatibility

Most games run as they would on their own website, but some features don't work:

- **Online content**: scripts, fonts and other files on another server, such as a CDN, are blocked. Download them into the game's folder and point the game at the local copies.
- **Unity**: builds with compressed files (`.gz` or `.br`) only start if they were exported with Unity's **Decompression Fallback** option.
- **Pop-ups**: a game can't open new tabs or windows.

Controller support depends on the game. If a game won't start, see [In-Browser Play Troubleshooting](../../troubleshooting/in-browser-play.md).

## Metadata

For descriptions and covers, enable the [Flashpoint](../../getting-started/metadata-providers.md#flashpoint) metadata provider.

## API

`GET /api/roms/{id}/html5/` (`roms.read`) returns the page that starts a game, and `GET /api/roms/{id}/html5/{path}` returns any other file in its folder. The user also needs `read` access to emulation. Both answer with a 404 while HTML5 play is off, and for games on other platforms.

Games only open in the player, so following a direct link to one of these URLs returns a 403. Browsers only send the header this relies on over HTTPS or on `localhost`, so direct links still open on a plain HTTP server.

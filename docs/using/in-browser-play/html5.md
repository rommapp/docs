---
title: HTML5
description: Play HTML5 games in the browser
---

# HTML5

HTML5 games are web pages, so your browser runs them directly, with no emulator to download. They're played from the `browser` and `flash` platforms, and they work with both container images.

<!-- prettier-ignore -->
!!! important "Games must be extracted"
    The browser fetches each file of a game as it needs it, so a `.zip`, `.7z` or other archive can't be played. Extract each game into its own folder.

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

A page with a `.swf` file beside it counts as a Flash game and opens in [Ruffle](ruffle.md) instead. The API exposes the result as `is_html5_game` on every ROM.

## Saves

Whatever a game keeps in `localStorage` syncs with the server as one save through [device sync](../saves-and-states.md), so your progress is there when you launch the game in another browser. Games that save to IndexedDB or cookies start fresh each time, and there are no save states.

## Compatibility

Games run in a sandbox that keeps them away from your account and from other sites. Most games don't notice, but some can't run in it:

- **Online content**: scripts, fonts and other files on another server, such as a CDN, are blocked. Download them into the game's folder and point the game at the local copies.
- **Unity**: builds with compressed files (`.gz` or `.br`) only start if they were exported with Unity's **Decompression Fallback** option.
- **Web workers**: a game that starts a worker from one of its own files fails.
- **Pop-ups**: a game can't open new tabs or windows.

Controller support depends on the game.

## Disabling it

Set `DISABLE_HTML5=true` to turn HTML5 play off for everyone. The games stay in your library and can still be downloaded, but they can't be played in the browser.

## API

`POST /api/roms/{id}/html5` (`roms.read`) starts a game and returns the `url` of its first page. The user also needs `read` access to emulation. The URL contains a token that stands in for a sign-in, so treat it as a secret. It gives access to that game's files only and expires after a day, or sooner if the user's password changes or they lose access to the game.

For descriptions and covers, keep the games on the `browser` platform and enable the [Flashpoint](../../getting-started/metadata-providers.md#flashpoint) metadata provider, which doesn't cover `flash`. If a game won't start, see [In-Browser Play Troubleshooting](../../troubleshooting/in-browser-play.md).
